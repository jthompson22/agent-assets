# Vercel Workflow Dev Kit

Durable execution framework for TypeScript. Functions suspend/resume across deployments, crashes, and time. Automatic retry, state persistence, deterministic replay.

**Package**: `workflow` | **Docs**: https://useworkflow.dev

---

## Quick Reference

| API | Signature | Purpose |
|-----|-----------|---------|
| `"use workflow"` | directive | Mark function as durable workflow |
| `"use step"` | directive | Mark function as retriable step |
| `start()` | `start(workflowFn, args)` | Start workflow run |
| `sleep()` | `sleep("5m" \| ms \| Date)` | Pause without consuming resources |
| `createHook()` | `createHook<T>()` | Suspend for external event |
| `resumeHook()` | `resumeHook(token, payload)` | Resume suspended workflow |
| `createWebhook()` | `createWebhook()` | Generate webhook URL for resume |
| `fetch` | workflow-provided | Durable HTTP (not global fetch) |
| `getWritable()` | `getWritable()` | Stream output from steps |
| `FatalError` | `new FatalError(msg)` | Stop immediately, no retry |
| `RetryableError` | `new RetryableError(msg, opts)` | Custom retry timing |
| `getRun()` | `getRun(runId)` | Get workflow run status |

---

## Core Concepts

**Workflow**: Function with `"use workflow"` directive. Orchestrates steps. Must be deterministic.

**Step**: Function with `"use step"` directive. Atomic unit of work. Auto-retried on failure. Result cached.

**Hook**: Pauses workflow until external event resumes it with data.

**Deterministic Replay**: Workflows replay from start using cached step results on resume.

### Execution Model
1. Workflow starts, executes until step/sleep/hook
2. Step runs, result persisted to event log
3. On failure/resume: workflow replays from beginning, steps return cached results
4. Non-deterministic code breaks replay (different path = broken state)

---

## Project Structure

```
/workflows
  /lib/                       # Shared steps reused across workflows
    sendEmail.ts
    fetchWithRetry.ts
  /<workflow-name>/           # Each workflow gets its own folder
    index.ts                  # Main workflow with "use workflow"
    /steps/                   # Steps specific to this workflow
      validate.ts
      process.ts
```

### File Conventions

| File | Contains | Directive |
|------|----------|-----------|
| `index.ts` | Main workflow function | `"use workflow"` |
| `steps/*.ts` | Workflow-specific steps | `"use step"` |
| `lib/*.ts` | Shared/reusable steps | `"use step"` |

### Example: Order Processing Workflow

```
/workflows
  /lib/
    sendNotification.ts       # Reused by multiple workflows
  /order-processing/
    index.ts                  # orderProcessingWorkflow
    /steps/
      validateOrder.ts
      processPayment.ts
      fulfillOrder.ts
```

```typescript
// workflows/order-processing/index.ts
import { validateOrder } from './steps/validate';
import { processPayment } from './steps/payment';
import { sendNotification } from '../lib/sendNotification';

export async function orderProcessingWorkflow(order: Order) {
  "use workflow";
  const validated = await validateOrder(order);
  const payment = await processPayment(validated);
  await sendNotification({ type: 'order-complete', orderId: order.id });
  return payment;
}

// workflows/order-processing/steps/validate.ts
export async function validateOrder(order: Order) {
  "use step";
  // validation logic
  return { ...order, validated: true };
}

// workflows/lib/sendNotification.ts
export async function sendNotification(params: NotificationParams) {
  "use step";
  // notification logic
}
```

---

## API Reference

### Directives
```typescript
async function myWorkflow() {
  "use workflow";  // Must be first statement
  // ...
}

async function myStep() {
  "use step";  // Must be first statement
  // ...
}
```

### Workflow Control
```typescript
import { sleep, createHook, resumeHook } from 'workflow';

// Sleep - pause without resources
await sleep("30s");              // Duration string
await sleep(30000);              // Milliseconds
await sleep(new Date(...));     // Until specific time

// Hooks - external event suspension
const hook = createHook<PayloadType>();
// hook.token - send to external system
// hook.promise - await in workflow
const result = await hook.promise;

// Resume from external system
await resumeHook(token, payload);
```

### Starting Workflows
```typescript
import { start, getRun } from 'workflow/api';

const run = await start(myWorkflow, [arg1, arg2]);
// run.id - workflow run ID
// run.readable - stream output
// run.status - current status

const existingRun = await getRun(runId);
```

### Streaming
```typescript
import { getWritable } from 'workflow';

// Inside step only:
async function processItems(items: Item[]) {
  "use step";
  const writer = getWritable();
  for (const item of items) {
    await process(item);
    await writer.write({ progress: item.id });
  }
  return { done: true };
}
```

### Error Handling
```typescript
import { FatalError, RetryableError } from 'workflow';

// Stop immediately, no retry
throw new FatalError("Unrecoverable error");

// Retry with custom timing
throw new RetryableError("Rate limited", { retryAfter: "60s" });

// Standard Error: auto-retried with exponential backoff
throw new Error("Temporary failure");
```

### AI Integration
```typescript
import { fetch } from 'workflow';

// Override global fetch for AI SDK durability
globalThis.fetch = fetch;

// Then use AI SDK normally
import { generateText } from 'ai';
await generateText({ model, prompt });
```

---

## Patterns

### Basic Workflow + Step
```typescript
async function fetchData(url: string) {
  "use step";
  const res = await fetch(url);
  return res.json();
}

export async function dataWorkflow(urls: string[]) {
  "use workflow";
  const results = await Promise.all(urls.map(fetchData));
  return results;
}
```

### Human-in-the-Loop (Hook)
```typescript
export async function approvalWorkflow(request: Request) {
  "use workflow";
  const processed = await processRequest(request);

  const hook = createHook<{ approved: boolean }>();
  await notifyApprover(hook.token, processed);

  const decision = await hook.promise;
  if (!decision.approved) throw new FatalError("Rejected");

  return await finalize(processed);
}
```

### Parallel Steps
```typescript
export async function batchWorkflow(items: Item[]) {
  "use workflow";
  // All steps run in parallel, each individually retriable
  return await Promise.all(items.map(processItem));
}
```

### Sequential Pipeline
```typescript
export async function pipelineWorkflow(input: Data) {
  "use workflow";
  const validated = await validate(input);
  if (!validated.ok) return { error: validated.reason };

  const transformed = await transform(validated.data);
  return await save(transformed);
}
```

### Streaming Progress
```typescript
async function longTask(items: Item[]) {
  "use step";
  const writer = getWritable();
  for (let i = 0; i < items.length; i++) {
    await processItem(items[i]);
    await writer.write({ progress: (i + 1) / items.length });
  }
  return { completed: items.length };
}

export async function streamingWorkflow(items: Item[]) {
  "use workflow";
  return await longTask(items);
}
```

---

## Anti-Patterns

### Non-deterministic workflow body
```typescript
// BAD - breaks replay
export async function badWorkflow() {
  "use workflow";
  if (Math.random() > 0.5) { /* ... */ }  // Different path on replay!
  const now = Date.now();                   // Different value on replay!
}
```

### Async work outside steps
```typescript
// BAD - not persisted, retried, or tracked
export async function badWorkflow() {
  "use workflow";
  const data = await fetch(url);  // Not durable!
}

// GOOD
async function fetchStep(url: string) {
  "use step";
  return await fetch(url).then(r => r.json());
}
```

### Using global fetch with AI SDK
```typescript
// BAD - not durable
await generateText({ model, prompt });

// GOOD - override first
import { fetch } from 'workflow';
globalThis.fetch = fetch;
await generateText({ model, prompt });
```

### getWritable() in workflow body
```typescript
// BAD - only allowed in steps
export async function badWorkflow() {
  "use workflow";
  const writer = getWritable();  // Error!
}
```

### setTimeout/setInterval
```typescript
// BAD - breaks determinism
await new Promise(r => setTimeout(r, 1000));

// GOOD
await sleep("1s");
```

### Node.js APIs in workflow body
```typescript
// BAD - workflow body does not run as Node.js process
import fs from 'fs';
import path from 'path';

export async function badWorkflow() {
  "use workflow";
  const data = fs.readFileSync('file.txt');  // No Node.js APIs!
  const dir = path.join(__dirname, 'data');  // Won't work!
}

// GOOD - use Node.js APIs inside steps only
async function readFile(filePath: string) {
  "use step";
  const fs = await import('fs/promises');
  return fs.readFile(filePath, 'utf-8');
}
```

---

## Constraints

### Workflow Functions
- Must be deterministic (same inputs + cached results = same path)
- Use only workflow-provided APIs (fetch, sleep)
- All async operations must be in steps
- Steps can be imported from `/steps/` or `/lib/` folders (see Project Structure)

### Data Requirements
- All arguments: JSON-serializable
- All return values: JSON-serializable
- No functions, class instances, circular references

### Runtime Restrictions
- Workflow body does NOT run as Node.js process (no `fs`, `path`, etc.)
- Node.js APIs are available inside steps only
- No `setTimeout`, `setInterval` (use `sleep()`)
- No `Math.random()`, `Date.now()` in workflow body

### Directive Gotchas
- Typos like `"use workfow"` silently fail
- Arrow functions don't support directives
- Directive must be first statement in function body

---

## Framework Integration (Next.js)

```typescript
// app/api/workflow/route.ts
import { serve } from 'workflow/next';
import { myWorkflow } from '@/workflows/my-workflow';

export const { POST } = serve({ myWorkflow });
```

See setup: https://useworkflow.dev/docs/getting-started

---

## Resources

| Resource | URL |
|----------|-----|
| Official Docs | https://useworkflow.dev |
| API Reference | https://vercel.com/docs/workflow |
| Examples Repo | https://github.com/vercel/workflow-examples |
| GitHub | https://github.com/vercel/workflow |
| AI Integration | https://useworkflow.dev/docs/foundations/ai |
| Streaming Guide | https://useworkflow.dev/docs/foundations/streaming |

---

*Last updated: January 2025 | Workflow Dev Kit (Public Beta)*

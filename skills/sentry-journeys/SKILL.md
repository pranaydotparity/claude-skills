# Sentry UX Journey Instrumentation

Analyze the target repository's frontend codebase and instrument user journeys using the JourneyTracker pattern. This skill maps user-facing flows, creates journey definitions, and adds instrumentation calls at the correct component boundaries.

## Prerequisites — Framework-Aware Sentry Setup

Before instrumenting journeys, Sentry must be properly initialized using the **official SDK for the detected framework**. Do NOT use a generic `Sentry.init()` call in a custom component — use the framework's prescribed config files.

### Detect the framework

Read `package.json` and project structure to determine:
- **Next.js** → use `@sentry/nextjs`
- **React (Vite/CRA)** → use `@sentry/react`
- **Vue** → use `@sentry/vue`
- **Plain JS/TS** → use `@sentry/browser`

Also check:
- **Build mode**: Is it SSR, static export (`output: 'export'`), or SPA? This affects which config files are needed.
- **Node version**: Confirm `node --version` meets the framework SDK's requirements before installing.
- **Existing Sentry setup**: Search for `@sentry` imports and `Sentry.init` calls. Don't duplicate initialization.

### Next.js setup (recommended pattern)

Always follow the [official Sentry Next.js SDK guide](https://github.com/getsentry/sentry-for-ai/blob/main/skills/sentry-nextjs-sdk/SKILL.md). The key files are:

```bash
npm install @sentry/nextjs --save
```

**1. `instrumentation-client.ts`** (project root — browser-side init):
```typescript
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: "<DSN>",
  tracesSampleRate: 1.0,
  integrations: [
    Sentry.browserTracingIntegration(),
    Sentry.replayIntegration(),
  ],
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,
});

// Required for Next.js navigation instrumentation
export const onRouterTransitionStart = Sentry.captureRouterTransitionStart;
```

**2. `sentry.server.config.ts`** (project root — Node.js server):
```typescript
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: "<DSN>",
  tracesSampleRate: 1.0,
});
```

**3. `sentry.edge.config.ts`** (project root — Edge runtime):
```typescript
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: "<DSN>",
  tracesSampleRate: 1.0,
});
```

**4. `instrumentation.ts`** (project root — server-side registration):
```typescript
import * as Sentry from "@sentry/nextjs";

export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    await import("./sentry.server.config");
  }
  if (process.env.NEXT_RUNTIME === "edge") {
    await import("./sentry.edge.config");
  }
}

export const onRequestError = Sentry.captureRequestError;
```

**5. `next.config.ts`** — wrap with `withSentryConfig()`:
```typescript
import { withSentryConfig } from "@sentry/nextjs";

const nextConfig = { /* existing config */ };

export default withSentryConfig(nextConfig, {
  org: process.env.SENTRY_ORG,
  project: process.env.SENTRY_PROJECT,
  silent: !process.env.CI,
  widenClientFileUpload: true,
});
```

**6. `app/global-error.tsx`** — error boundary:
```typescript
"use client";

import * as Sentry from "@sentry/nextjs";
import { useEffect } from "react";

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    Sentry.captureException(error);
  }, [error]);

  return (
    <html>
      <body>
        <h2>Something went wrong</h2>
        <button onClick={() => reset()}>Try again</button>
      </body>
    </html>
  );
}
```

**7. `.gitignore`** — add `.env.sentry-build-plugin`

### Important: Do NOT use custom init components

Never create a `<SentryInit />` React component that calls `Sentry.init()` in a `useEffect`. The official `instrumentation-client.ts` file is loaded by Next.js automatically before any app code runs, which ensures Sentry captures errors from the very first render. A component-based init misses early errors and race-conditions with other hooks.

### Important: Check for deprecated options

Sentry SDK versions evolve. After setup, run the dev server and check for deprecation warnings in the terminal output. Common ones:
- `disableLogger` → use `webpack.treeshake.removeDebugLogging` instead
- `automaticVercelMonitors` → use `webpack.automaticVercelMonitors` instead
- Missing `onRouterTransitionStart` export in `instrumentation-client.ts`

Fix all warnings before proceeding to journey instrumentation.

## Step 1 — Discover User Journeys

Analyze the target repo to identify user-facing flows that cross component boundaries. A "journey" is any flow a user would describe as a single action that spans multiple components or async steps.

Search for:
- **Page/route components** — entry points where user flows begin (look for router definitions, page components, `getServerSideProps`, etc.)
- **Auth/wallet flows** — login, registration, session restore, OAuth callbacks, wallet connections
- **Data loading flows** — app boot → data fetch → UI interactive
- **CRUD operations** — create/save/delete that involve async steps (API calls, optimistic updates, confirmations)
- **Multi-step wizards** — onboarding, checkout, form submissions
- **Real-time features** — WebSocket connections, P2P setup, collaboration joins, payment listeners
- **Share/invite flows** — generating links, sending invitations, permission changes
- **Device/hardware flows** — camera access, QR scanning, biometric auth

For each discovered flow, document:
- **Journey name**: kebab-case identifier (e.g., `wallet-connect`, `terminal-payment`, `qr-scan`)
- **Start trigger**: what user action or system event begins this flow
- **Milestones**: intermediate steps worth measuring (e.g., `payment-detected`, `receipt-generated`)
- **End trigger**: what marks the flow as "done" from the user's perspective (usually: UI is interactive/responsive)
- **Failure modes**: what can go wrong and where `fail()` should be called
- **Abandon triggers**: user cancellation, navigation away, modal close
- **Components involved**: which files contain the start, milestones, and completion points

Present the journey map to the user for approval before proceeding.

## Step 2 — Create Telemetry Module

Create a `lib/telemetry/` directory (not scattered across the codebase) with a barrel export:

```
lib/telemetry/
  index.ts            # barrel exports
  journey-tracker.ts  # JourneyTracker class + app-specific types
  sentry-helpers.ts   # withSpan helper
```

### journey-tracker.ts

All Sentry imports in the telemetry module must use the **same package** as the framework init (e.g., `@sentry/nextjs` for Next.js, not `@sentry/browser`). Mixing packages can cause duplicate Sentry clients.

```typescript
"use client";

import * as Sentry from "@sentry/nextjs"; // match the framework SDK

// Define app-specific journey types
export type AppJourneyType =
  | "wallet-connect"
  | "terminal-payment"
  | "customer-pay"
  // ... add discovered journeys

// Map journey types to Sentry span operation names
export const APP_JOURNEY_OPS: Record<AppJourneyType, string> = {
  "wallet-connect": "journey.wallet-connect",
  "terminal-payment": "journey.terminal-payment",
  "customer-pay": "journey.customer-pay",
};

interface ActiveJourney {
  type: string;
  startedAt: number;
  milestones: Map<string, number>;
  attributes: Record<string, string | number | boolean>;
}

class JourneyTracker<T extends string = AppJourneyType> {
  private active = new Map<T, ActiveJourney>();
  private spanOps: Record<T, string>;

  constructor(spanOps: Record<T, string>) {
    this.spanOps = spanOps;
  }

  start(type: T, attributes: Record<string, string | number | boolean> = {}, startedAt?: number): void {
    this.active.set(type, {
      type,
      startedAt: startedAt ?? performance.now(),
      milestones: new Map(),
      attributes,
    });
    console.info(`[Journey:${type}] started`);
  }

  reclassify(from: T, to: T): void {
    const journey = this.active.get(from);
    if (!journey || from === to) return;
    this.active.delete(from);
    journey.type = to;
    this.active.set(to, journey);
    console.info(`[Journey] reclassified ${from} -> ${to}`);
  }

  milestone(type: T, name: string): void {
    const journey = this.active.get(type);
    if (!journey) return;
    if (journey.milestones.has(name)) return;
    const elapsed = performance.now() - journey.startedAt;
    journey.milestones.set(name, elapsed);
    console.info(`[Journey:${type}] ${name} +${elapsed.toFixed(0)}ms`);
  }

  addAttributes(type: T, attrs: Record<string, string | number | boolean>): void {
    const journey = this.active.get(type);
    if (!journey) return;
    Object.assign(journey.attributes, attrs);
  }

  complete(type: T): void {
    const journey = this.active.get(type);
    if (!journey) return;
    this.active.delete(type);

    const totalMs = performance.now() - journey.startedAt;
    const attributes: Record<string, string | number | boolean> = {
      "journey.type": type,
      "journey.duration_ms": Math.round(totalMs),
      ...journey.attributes,
    };
    for (const [name, elapsed] of journey.milestones) {
      attributes[`journey.milestone.${name}_ms`] = Math.round(elapsed);
    }

    const op = this.spanOps[type];
    const startTimeSec = (performance.timeOrigin + journey.startedAt) / 1000;
    const endTimeSec = (performance.timeOrigin + performance.now()) / 1000;

    const span = Sentry.startSpanManual(
      { name: `journey:${type}`, op, attributes, startTime: startTimeSec },
      (s) => s
    );
    span.setStatus({ code: 1, message: "ok" });
    span.end(endTimeSec);

    const phaseOp = `${op}.phase`;
    const milestoneEntries = [...journey.milestones.entries()].sort((a, b) => a[1] - b[1]);
    for (const [name, elapsed] of milestoneEntries) {
      const phaseSpan = Sentry.startSpanManual(
        { name, op: phaseOp, attributes: { "journey.type": type }, startTime: startTimeSec },
        (s) => s
      );
      phaseSpan.setStatus({ code: 1, message: "ok" });
      phaseSpan.end((performance.timeOrigin + journey.startedAt + elapsed) / 1000);
    }

    console.info(`[Journey:${type}] completed in ${totalMs.toFixed(0)}ms`);
  }

  fail(type: T, reason?: string): void {
    const journey = this.active.get(type);
    if (!journey) return;
    this.active.delete(type);

    const totalMs = performance.now() - journey.startedAt;
    const attributes: Record<string, string | number | boolean> = {
      "journey.type": type,
      "journey.duration_ms": Math.round(totalMs),
      "journey.failure_reason": reason ?? "unknown",
      ...journey.attributes,
    };
    for (const [name, elapsed] of journey.milestones) {
      attributes[`journey.milestone.${name}_ms`] = Math.round(elapsed);
    }

    const op = this.spanOps[type];
    const startTimeSec = (performance.timeOrigin + journey.startedAt) / 1000;
    const endTimeSec = (performance.timeOrigin + performance.now()) / 1000;

    const span = Sentry.startSpanManual(
      { name: `journey:${type}`, op, attributes, startTime: startTimeSec },
      (s) => s
    );
    span.setStatus({ code: 2, message: reason ?? "unknown_error" });
    span.end(endTimeSec);

    console.info(`[Journey:${type}] failed after ${totalMs.toFixed(0)}ms: ${reason}`);
  }

  abandon(type: T): void {
    if (this.active.has(type)) {
      console.info(`[Journey:${type}] abandoned`);
      this.active.delete(type);
    }
  }

  isActive(type: T): boolean {
    return this.active.has(type);
  }
}

export const journeyTracker = new JourneyTracker<AppJourneyType>(APP_JOURNEY_OPS);
```

### sentry-helpers.ts

```typescript
"use client";

import * as Sentry from "@sentry/nextjs"; // match the framework SDK

export function withSpan<T>(
  name: string,
  op: string,
  fn: (span: Sentry.Span) => T,
  attributes?: Record<string, string | number | boolean>
): T {
  return Sentry.startSpan({ name, op, attributes }, (span) => {
    let result: T;
    try {
      result = fn(span);
    } catch (error) {
      span.setStatus({ code: 2, message: error instanceof Error ? error.message : "unknown_error" });
      throw error;
    }
    if (result instanceof Promise) {
      return result.then(
        (value) => { span.setStatus({ code: 1, message: "ok" }); return value },
        (error) => { span.setStatus({ code: 2, message: error instanceof Error ? error.message : "unknown_error" }); throw error }
      ) as T;
    }
    span.setStatus({ code: 1, message: "ok" });
    return result;
  });
}
```

### index.ts (barrel export)

```typescript
export { journeyTracker } from "./journey-tracker";
export type { AppJourneyType } from "./journey-tracker";
export { withSpan } from "./sentry-helpers";
```

All consuming code imports from `@/lib/telemetry` — never directly from the tracker or helpers files.

## Step 3 — Instrument the Journeys

For each identified journey, add instrumentation calls at the correct locations. Import from the barrel:

```typescript
import { journeyTracker } from "@/lib/telemetry";
```

### Where to place `start()`
- At the **earliest point** the user action begins or the system event fires
- For user-initiated actions: in the click/submit handler, **before** any async work or state changes
- For listener-based flows: when the triggering event fires (e.g., payment detected), not when the listener starts
- Pass relevant attributes: `{ "journey.amount": amount, "journey.asset": asset }`
- Guard against duplicates: `if (!journeyTracker.isActive("page-load")) journeyTracker.start("page-load")`

### Where to place `milestone()`
- At **observable intermediate steps** — data fetched, transfer submitted, receipt generated
- Place right after the successful operation, not before
- In async callbacks: after `await` resolves, not before the call
- Milestones are **idempotent** — calling with the same name twice is safe (second call is ignored)
- Name milestones descriptively: `"payment-detected"`, `"sale-saved"`, `"receipt-generated"`

### Where to place `complete()`
- When the **user-perceived action is done** — the UI shows the success state
- Place it right before or at the state transition to the success UI (e.g., `setTerminalState("completed")`)
- For multi-step flows: after the final confirmation/success state

### Where to place `fail()`
- In error handlers: catch blocks, error boundaries, failed API responses
- Always include a descriptive reason: `journeyTracker.fail("customer-pay", "insufficient-funds")`
- In conditional error branches: `if (!result.success) journeyTracker.fail(...)`
- When a fail path has an early return, call `fail()` before the return

### Where to place `abandon()`
- In cancel button handlers (e.g., modal cancel, transaction cancel)
- In close/back handlers that discard in-progress work
- In modal `onClose` handlers — `abandon()` is safe to call if no journey is active (it's a no-op)
- Do NOT place in `useEffect` cleanup — cleanup runs on re-renders too, which would abandon active journeys prematurely

### Pattern: Distributed journeys across components

When a journey spans multiple components (e.g., start in a modal, complete in a hook), the singleton `journeyTracker` naturally bridges them — both import from `@/lib/telemetry`. Example:

```typescript
// In modal component — start the journey
journeyTracker.start("wallet-connect", { "journey.wallet_type": type });

// In hook used by modal — fail on error
journeyTracker.fail("wallet-connect", errorMessage);

// Back in modal — complete on success
journeyTracker.milestone("wallet-connect", "account-resolved");
journeyTracker.complete("wallet-connect");
```

### Pattern: Reclassify
Use `reclassify()` when you start a generic journey and later learn the specific variant:
```typescript
journeyTracker.start("page-load");
// ... later, when you know which type of page load it is:
journeyTracker.reclassify("page-load", "page-load-deep-link");
```

## Step 4 — Add `withSpan` for Individual Operations

For important async operations within journeys, wrap them with `withSpan`:

```typescript
import { withSpan } from "@/lib/telemetry";

const data = await withSpan("fetch-user-profile", "app.fetch.profile", async () => {
  return api.getUserProfile(userId);
});
```

Use `withSpan` for:
- API calls and blockchain transactions
- Database/storage operations
- File operations (PDF generation, etc.)
- Any operation taking >100ms

## Step 5 — Create a Test Page

After instrumentation, create a test page that triggers simulated journeys so the user can verify Sentry receives spans without needing to perform real app flows.

```typescript
// app/test-sentry/page.tsx (Next.js) or src/pages/test-sentry.tsx (React)
"use client";

import { useState } from "react";
import * as Sentry from "@sentry/nextjs";
import { journeyTracker } from "@/lib/telemetry";

export default function TestSentryPage() {
  const [log, setLog] = useState<string[]>([]);
  const addLog = (msg: string) => setLog((prev) => [...prev, `[${new Date().toLocaleTimeString()}] ${msg}`]);

  const triggerTestError = () => {
    addLog("Sending test error...");
    Sentry.captureException(new Error("Test error from app"));
    addLog("Sent. Check Sentry Issues.");
  };

  const triggerTestJourney = () => {
    addLog("Starting simulated journey...");
    // Use the first journey type from the app's type union
    journeyTracker.start("wallet-connect", { "journey.test": true });
    setTimeout(() => { journeyTracker.milestone("wallet-connect", "wallet-selected"); addLog("Milestone: wallet-selected"); }, 200);
    setTimeout(() => { journeyTracker.milestone("wallet-connect", "account-resolved"); journeyTracker.complete("wallet-connect"); addLog("Journey completed. Check Sentry Performance."); }, 600);
  };

  const triggerFailedJourney = () => {
    addLog("Starting journey that will fail...");
    journeyTracker.start("customer-pay", { "journey.test": true });
    setTimeout(() => { journeyTracker.milestone("customer-pay", "transfer-submitted"); }, 300);
    setTimeout(() => { journeyTracker.fail("customer-pay", "insufficient-funds"); addLog("Journey failed. Check Sentry Performance."); }, 600);
  };

  const flush = async () => { await Sentry.flush(5000); addLog("Flushed."); };

  return (
    <div style={{ padding: "2rem", fontFamily: "monospace" }}>
      <h1>Sentry Test</h1>
      <div style={{ display: "flex", gap: "0.5rem", flexWrap: "wrap", marginBottom: "1rem" }}>
        <button onClick={triggerTestError}>Test Error</button>
        <button onClick={triggerTestJourney}>Test Journey (success)</button>
        <button onClick={triggerFailedJourney}>Test Journey (fail)</button>
        <button onClick={flush}>Flush Queue</button>
      </div>
      <pre>{log.join("\n")}</pre>
    </div>
  );
}
```

This page should simulate at least one success journey and one failed journey. Adapt the journey types and milestones to match the app's actual `AppJourneyType`.

After triggering test events and flushing:
1. Check **Sentry Issues** for the test error
2. Check **Sentry Performance > Traces** and filter by operation `journey.*` for journey spans
3. Verify milestone attributes appear on spans

## Step 6 — Verify Build

After all instrumentation:
1. Run `npx tsc --noEmit` (or the project's type-check command) and confirm **no new errors** from telemetry files
2. Check for pre-existing errors (e.g., code generation that needs a build step) — note these but don't fix them
3. Start the dev server and check terminal output for Sentry deprecation warnings — fix any that appear
4. Open the test page and verify console shows `[Journey:*]` logs
5. Verify Sentry dashboard receives both errors and journey spans

## Rules

- **Use the official Sentry SDK setup for the framework** — never hand-roll initialization in components
- **Match Sentry import package everywhere** — if using `@sentry/nextjs`, ALL files must import from `@sentry/nextjs`, not `@sentry/browser`
- **Add `"use client"` directive** to all telemetry files in Next.js App Router projects
- **Never instrument every function** — focus on user-perceived boundaries (action → visual feedback)
- **Don't create duplicate journeys** — check `isActive()` before calling `start()` if the same trigger can fire multiple times
- **Don't block UI on instrumentation** — all tracking calls are synchronous and non-blocking
- **Milestones must be unique per journey** — duplicate names are silently ignored
- **Keep journey types to 5-15** — too many dilutes the signal; too few misses important flows
- **Name milestones from the user's perspective** — `"payment-detected"` not `"setState-called"`
- **Always create a test page** — don't rely on triggering real flows to verify the integration
- **Centralize in `lib/telemetry/`** — don't scatter tracker files across the codebase
- **Clean up test page before production** — or gate it behind a dev-only route/env check

## Example: Crypto Payment App

```
Journey: wallet-connect
  Start: user selects a wallet from the connect modal
  Milestones:
    - wallet-selected (wallet type chosen)
    - wallet-enabled (wallet.enable() succeeded)
    - account-resolved (user picked an account)
  Complete: account set in app state, modal closed
  Fail: wallet not installed, user rejected permission
  Abandon: user closes modal without connecting

Journey: terminal-payment
  Start: merchant clicks "Generate QR Code"
  Milestones:
    - qr-generated (QR code rendered)
    - payment-detected (blockchain listener caught incoming tx)
    - sale-saved (persisted to local storage)
    - receipt-generated (SVG receipt created)
  Complete: success screen shown
  Fail: listener error, save failure
  Abandon: merchant cancels transaction

Journey: customer-pay
  Start: customer clicks "Confirm & Pay"
  Milestones:
    - transfer-submitted (blockchain tx dispatched)
    - transfer-finalized (tx confirmed on-chain)
    - receipt-generated (SVG receipt created)
  Complete: success screen with receipt shown
  Fail: insufficient funds, network error, tx rejected
  Abandon: customer cancels via modal

Journey: qr-scan
  Start: scanner page mounts, camera init begins
  Milestones:
    - scanner-ready (camera access granted, scanner running)
    - qr-decoded (valid QR content parsed)
  Complete: navigation to payment page
  Fail: camera permission denied, invalid QR format
  Abandon: user closes scanner

Journey: daily-report-finalize
  Start: merchant initiates day finalization
  Milestones:
    - data-aggregated (report generated from local data)
    - ipfs-uploaded (report uploaded to IPFS/bulletin chain)
  Complete: report saved with CID, confirmation shown
  Fail: no transactions, upload error, indexing error
```

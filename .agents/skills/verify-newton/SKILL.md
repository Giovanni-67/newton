---
name: verify-newton
description: "Explicit request only. Verify Newton journeys with the repository's isolated Playwright checks."
---

# Verify Newton

Use only on explicit invocation. Read [the journey index](features/README.md) and record the checkout, HEAD and local changes. Use synthetic data only. No live accounts, external writes or publication.

## Doctor
Use .nvmrc, locked dependencies and Chromium. Require a free port 3100, CI=1, no credentials and no NEWTON_TEST_URL or NEWTON_TEST_SERVER_MODE override. Confirm tests/workspace/browser/account-session.spec.ts intercepts session and token requests.

## Launch
From the repository root, run `npm run test:e2e -- account-session.spec.ts --grep 'signed-in workspace|anonymous and failed|authenticated local voice' --workers=1 --trace on`. Playwright waits for the local development server on 127.0.0.1:3100. Run `npm run verify` separately for CI.

## Drive
Follow each mapped action and check its observable result against the named fixture. Report unavailable cases as blocked. Keep the full CI gate intact.

## Evidence
Keep the command, revision, exit status and individual results in a new run directory outside the checkout. Retain relevant screenshots or redacted test output there before another run. Record retries and skipped tests separately.

## Cleanup
Playwright owns the local server and fresh contexts. Check the port is free afterward. Stop only your own remaining process. Confirm the proof remains readable.

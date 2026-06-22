# node-pnpm-lock ⚠️

Minimal **Express** server with a committed **`pnpm-lock.yaml`** — an
**unsupported** lockfile for this platform.

- `server.js` calls `app.listen(process.env.PORT || 3000)`.
- `start` script: `node server.js`.
- Lockfile: `pnpm-lock.yaml` (pnpm). **Not honored by the platform.**

## Expected on deploy
**`pnpm-lock.yaml` → UNSUPPORTED → falls back to `npm install` (non-deterministic)
→ `DZNODE002` WARNING.** The platform does not understand the pnpm lockfile, so it
ignores it and runs a plain `npm install`, resolving dependency ranges fresh. The
resulting tree is non-deterministic; for React/SSR apps this can hoist a
**duplicate React** copy, which breaks prerender (`null` crash). Expected outcome
is a **DZNODE002 WARNING**, not a hard failure. The app still installs/runs via
npm — the warning flags the lost determinism.

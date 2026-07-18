# TrustGraph Tasks

Date: 2026-07-18

## Current Task: Re-integrate Intuition MCP connector into main (DONE, pending manual git)

Re-applied the Intuition Trust Engine MCP connector by hand onto the refactored
`main` (plain revert-the-revert nets to nothing because the architecture moved
under it).

### Completed this session
- Restored `server/intuition-mcp.ts` verbatim from commit `7aa7940` (self-contained,
  native fetch, no db/type coupling — no changes needed).
- Wired connector into current `server.ts` command processor:
  - `/trust <entity>`: EVM-address branch calls `getGlobalScore` (compute_composite_score).
  - `/sync`: now calls `getSyncHealth` (get_sync_health) for live graph health.
  - `/score <addr...>`: new case, `batchScore` (batch_compute_trust), ranked output.
  - Added import block for `getGlobalScore, getSyncHealth, batchScore, isEvmAddress`.
- `.env.example`: documented `INTUITION_MCP_URL=https://mcp-trust.intuition.box/mcp`.
- Verified: `npm run build` (vite + esbuild) passes, `tsc --noEmit` clean,
  production server boots and connector module loads without throwing.

### Notes / decisions
- `syncWithIntuitionMainnet` import kept: still used by `POST /api/sync-intuition`.
- All other commands preserved (`/attest`, `/graph`, `/entities`, `/wallet`,
  `/activate`, `/tx`, `/testnet`).
- Blocking-call caveat (20s+) left as inline comments, matching original.

### Next / pending (Ludarep does this manually)
- Review diff, then `git add`/`commit`/`push` to `oluyemi30/TrustGraph` main.
- Deploy on Coolify (branch main, port 3000, Nixpacks) with env vars
  TELEGRAM_BOT_TOKEN, GEMINI_API_KEY, INTUITION_MCP_URL, NODE_ENV=production;
  disable zero-downtime restarts (avoids Telegram 409 double-poller).

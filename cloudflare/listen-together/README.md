# Swarr Listen Together — Cloudflare backend

This directory contains the Cloudflare Worker backend for **Swarr Listen Together**. The backend implementation is merged into `main`, and an isolated staging Worker is deployed. The Android app's existing production/default endpoint has **not** been changed.

## Current status

| Area | Status |
| --- | --- |
| Worker implementation merged into `main` | Complete |
| TypeScript type-check | Passed |
| Worker integration suite (7 tests) | Passed |
| Staging Worker deployment | Deployed |
| Staging `/health` endpoint | Responding with `{"ok":true,"service":"swarr-listen-together"}` |
| Real two-device Android test | Still required |
| Production endpoint migration | Not performed |

**Staging base URL:** `https://swarr-listen-together-staging.meinkxun.workers.dev`  
**Health:** `https://swarr-listen-together-staging.meinkxun.workers.dev/health`  
**WebSocket:** `wss://swarr-listen-together-staging.meinkxun.workers.dev/ws`

The staging endpoint is for testing. Do not treat a successful health check as proof that a complete Android-to-Android listening session works.

## Compatibility

The current Android client connects using a JSON WebSocket envelope:

```json
{"type":"create_room","payload":{"username":"..."}}
```

The client starts in JSON mode and only upgrades after receiving a Protobuf frame. This backend therefore speaks JSON and retains the message names and snake_case payload fields used by the current Android `Protocol.kt` and `MessageCodec.kt`.

**Protobuf frames are not supported by this Worker version.** JSON is the compatibility path for this increment.

## Current implementation

- `src/index.ts` — Worker entry point, `/health` endpoint, WebSocket routing, connection Durable Object, and room Durable Object.
- `ClientSession` — accepts hibernatable WebSockets and forwards authenticated room messages.
- `ListenTogetherRoom` — one Durable Object per room; persists the room snapshot in SQLite-backed Durable Object storage.
- Supports room creation, join requests, host approval/rejection, reconnect tokens, leave/kick/host transfer, room settings, playback actions, queue and volume sync, sync-state requests, buffering notifications, chat, and track suggestions.
- Session secrets are random; only a SHA-256 digest is persisted. Reconnect tokens carry the room/user routing data needed by the existing one-field reconnect message.
- Server-side role checks are applied to host-only actions and participant playback control.
- Per-IP Durable Object throttling limits WebSocket connections (60/minute), room creation (5/10 minutes), and join attempts (20/minute). Per-room throttles also cover chat, suggestions, playback, and moderation.

## Cloudflare bindings

The Worker expects these Durable Object namespace bindings:

| Binding | Class |
| --- | --- |
| `CLIENT_SESSIONS` | `ClientSession` |
| `ROOMS` | `ListenTogetherRoom` |
| `RATE_LIMITERS` | `RateLimiter` |

All three classes are configured as SQLite-backed Durable Objects in `wrangler.jsonc`. Keep staging and production resources isolated. Do not point the Android default endpoint at a new Worker until the staged compatibility and multi-device checks have passed and a production rollout is explicitly planned.

## Local validation

From this directory, run:

```sh
npm install --legacy-peer-deps
npm run typecheck
npm test
npm run dev
```

The integration suite covers multiple WebSocket clients, room creation/join approval, host failover, playback, buffering, queue synchronization, room settings, participant-control permissions, chat, track suggestions, reconnect, kick-token revocation, malformed/oversized frames, per-IP rate limits, room-state recovery after Durable Object eviction, and hibernatable ClientSession sockets across eviction.

GitHub Actions workflows:

- `.github/workflows/listen-together-worker.yml` — type-checks and tests changes to this backend.
- `.github/workflows/deploy-listen-together-staging.yml` — deploys the isolated staging Worker from relevant pushes to `main` and supports manual runs.

## Staging test procedure

1. Install a Swarr build that includes the Listen Together server chooser on two Android devices.
2. On **both** devices, open **Settings → Listen Together → Choose Server** and select or enter the staging WebSocket URL:
   `wss://swarr-listen-together-staging.meinkxun.workers.dev/ws`
3. On device A, create a room and share the generated room code.
4. On device B, enter the room code and request to join.
5. On device A, approve the request.
6. Verify playback actions, queue/volume sync, chat, reconnect, and host/guest behaviour on both devices.

Both devices must use the same staging server. A successful `/health` response only confirms that the health route is responding; it does not validate WebSocket room behaviour.

## Known limitations and rollout requirements

- Protobuf frames are not supported; JSON is the compatibility path for this increment.
- Rate limits are application-level per-IP and per-room buckets. Add Cloudflare edge/WAF protection and review thresholds before public rollout.
- The current Android protocol has no host-side pending-request-cancelled event. The backend frees disconnected/expired pending requests and tells the guest, but the host UI may retain a stale pending item until refreshed or manually cleared. Add a backwards-compatible client event before public rollout.
- The current app protocol has no account-authentication handshake; room membership is protected by random session tokens.
- Buffer readiness and playback timing still need real multi-device testing, especially around track changes and late joins.
- Keep the current external Listen Together server available during development.
- Verify reconnect after network loss, app backgrounding, and Durable Object hibernation.
- Verify host-only authorization, kicked-token revocation, room expiry, and message-size limits.
- Do not change the Android production/default endpoint until the staged test is complete and the migration is separately reviewed.

## Validation checklist

- [x] Worker type-check passed in GitHub Actions.
- [x] Worker integration tests passed in GitHub Actions.
- [x] Staging Worker deployed and `/health` endpoint responded successfully.
- [ ] Two Android clients can create/join a room and the host receives the join request.
- [ ] Host approval/rejection and participant removal work end to end.
- [ ] A guest cannot perform host-only actions by forging payload fields.
- [ ] Playback, queue, and volume changes reach other connected participants.
- [ ] Reconnect restores the same user and room state; revoked/expired tokens fail.
- [ ] A hibernated ClientSession resumes its socket attachment correctly.
- [ ] Buffer wait/complete, chat, and track suggestions work with multiple devices.
- [ ] Existing Android JSON client remains compatible in a real session.
- [ ] Production endpoint migration is separately approved and staged.

## Architecture rationale

A Worker routes incoming WebSocket upgrades to a per-connection Durable Object. A separate Durable Object per room provides strongly coordinated room state and participant fan-out. Hibernatable WebSockets keep idle connections alive without pinning the Durable Object in memory, and SQLite-backed Durable Object storage retains room state across eviction.

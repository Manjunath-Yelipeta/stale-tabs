# Smart Chrome Tab Manager — System Architecture

Status: proposed design, ready for review before implementation.

Source of requirements: [plan.md](plan.md). This document selects the Go companion and browser dashboard option. Defaults below resolve open design questions provisionally; they do not expand the agreed MVP feature scope.

## 1. Technology decisions

| Area | Decision | Reason |
|---|---|---|
| Extension | TypeScript, Chrome Manifest V3, Vite | Typed protocol and small event-driven extension |
| Companion | Go, standard-library HTTP server and concurrency primitives | Independent background process with a small deployment surface |
| Dashboard | React, TypeScript, Vite; static assets embedded in the Go binary | Unified UI without another desktop browser runtime |
| Database | SQLite via `database/sql` and `modernc.org/sqlite` | Local transactions without requiring a separately installed database |
| Local extension transport | Chrome native messaging bridges forwarding to a Unix-domain socket | No HTTP connection required from each extension |
| Dashboard transport | Authenticated loopback HTTP, JSON API, server-sent events (SSE) | Simple commands plus live status updates |
| macOS integration | Small native adapter/helper for memory-pressure events and notifications | Access platform capabilities without moving business logic out of Go |
| Background startup | Per-user LaunchAgent | One coordinator per signed-in macOS user |
| Distribution | Signed and notarized macOS package, arm64 and amd64 builds | Installs companion, bridge, and Chrome host registration |
| Verification | Go tests, Vitest, Playwright, and real Chrome/macOS integration checks | Covers policies, UI, transport, and platform behavior |

Pin exact dependency and toolchain versions when implementation begins. Confirm the SQLite driver's supported Go and macOS versions before adopting a release. Proposed minimum macOS version: 13, subject to installer and platform-adapter validation.

## 2. Process architecture

```mermaid
flowchart TD
    E1[Profile A extension] <-->|Native messaging| B1[Bridge A]
    E2[Profile B extension] <-->|Native messaging| B2[Bridge B]
    B1 <-->|Authenticated Unix socket| G[Shared Go coordinator]
    B2 <-->|Authenticated Unix socket| G
    G <--> DB[(SQLite)]
    G <-->|Loopback HTTP and SSE| UI[Dashboard in Chrome]
    M[macOS memory and notification adapter] <--> G
    L[Per-user LaunchAgent] --> G
```

Chrome launches a native host for each connection. Each host is a lightweight bridge, never an independent scheduler. The same Go executable can expose separate `serve` and `bridge` modes. A single-instance lock prevents two coordinators from owning the database and socket.

The coordinator continues operating when the dashboard closes. Bridges exit when Chrome disconnects. A bridge that cannot reach the coordinator reports unavailable and retries with capped exponential backoff; it does not start an independent cleanup loop.

The extension owns observation and Chrome API execution. The coordinator owns policy, deadlines, settings, global ranking, recovery records, notifications, and action authorization. The dashboard displays state and submits user intentions; it cannot call Chrome directly.

## 3. Component responsibilities

### Extension

- Observe tab creation, navigation, activation, updates, removal, replacement, window focus, and window removal.
- Take a full tab snapshot on connection and reconnect; send ordered incremental updates afterward.
- Track access when a tab becomes active in the focused Chrome window, including a window gaining focus. Also report active status separately for every window.
- Conservatively protect every tab whose Chrome `active` flag is true, including windows that are not focused, plus pinned tabs.
- Persist the profile UUID, pairing credential, and small execution ledger in `chrome.storage.local`.
- Re-fetch a tab and validate its session, generation, revision, active/pinned flags, and current eligibility immediately before acting.
- Expose setup, connection status, and an authenticated dashboard launch action.
- Perform no automatic discard or close when disconnected.

### Coordinator

Maintain the authoritative profile inventory, policy state, timer evaluation, memory-pressure controller, serialized per-tab commands, SQLite transactions, notification batches, retention, and restore routing. Run bounded queues so slow clients cannot grow memory without limit.

### Native macOS adapter

Provide memory-pressure events and notification submission/action callbacks. Keep the integration narrow, using a small C/Objective-C adapter or bundled helper; choose the binding mechanism during a platform feasibility spike. Do not poll shell commands or spawn a process for every memory sample. Validate notification behavior for the signed application identity before relying on delivery acknowledgments.

## 4. Identity, registration, and reconciliation

- Installation ID: identifies the local companion installation.
- Profile ID: random UUID generated by each extension instance; never infer Chrome profile directories or use tab IDs as profile identity.
- Profile label: user-editable, initially requested during pairing. Chrome does not supply a dependable user-friendly profile name through this design.
- Browser-session ID: extension-generated session identity shared across worker restarts using `chrome.storage.session`, renewed after browser restart.
- Tab identity: profile ID + browser-session ID + Chrome tab ID + tab generation. Allocate a generation when first observing a tab or a replacement.
- Connection ID: new for every transport connection; never use it as durable profile identity.
- Stale-period ID: changes after access, Keep, navigation reset, or another lifecycle reset; warnings and commands reference it.

Pair a new profile using a short-lived, single-use code shown by the local dashboard and entered in extension setup. Issue a random per-profile credential over the paired native channel; store only its verifier centrally. Unknown profiles may only pair, never submit inventory or execute commands.

On reconnect, authenticate, negotiate protocol version, submit a complete paginated snapshot, and establish a fresh sequence baseline. Mark a profile ready only after snapshot completion. Cancel commands from previous connections and reconcile pending outcomes before resuming. Out-of-order events or sequence gaps trigger another snapshot.

Browser restart resets inactivity for tabs that cannot be confidently matched. Do not match by URL or title: duplicate tabs are valid. This conservative reset delays cleanup rather than risking premature closure. Conflicting simultaneous connections using the same profile identity are quarantined for re-pairing.

## 5. Protocol and action execution

Use versioned JSON envelopes containing message ID, type, protocol version, profile ID, connection ID, sequence number, and payload. Commands additionally carry command ID, session ID, tab generation, expected revision, stale-period ID, settings version, and expiry.

| Direction | Messages |
|---|---|
| Extension → coordinator | Pair, hello, snapshot chunks, snapshot complete, tab events, heartbeat, prepared result, action result |
| Coordinator → extension | Pair result, welcome, snapshot request, prepare action, execute action, cancel, restore request |
| Either | Protocol error, resync required, disconnect reason |

Use Chrome's length-prefixed native messaging framing on stdin/stdout; logs go to stderr. Keep each frame below 256 KiB and paginate snapshots to remain below Chrome's native-host message limit. Apply frame limits to socket traffic as well.

For an automatic close:

1. Coordinator selects an eligible tab and sends a short-lived prepare request.
2. Extension reads current metadata and returns eligibility, revision, title, and URL without closing.
3. Coordinator transactionally commits a pending recovery record and command containing that exact prepared metadata.
4. Only after durable commit, coordinator sends execute with a short expiry, initially 10 seconds.
5. Extension rechecks identity, revision, protection, and eligibility. Any intervening activation, navigation, pin, or lifecycle change rejects the action.
6. Extension records execution intent locally, calls `chrome.tabs.remove()`, records the outcome, and acknowledges.
7. Coordinator marks the recovery record closed, rejected, or uncertain. Rejected preparations do not appear as completed closures.

Apply the same identity and eligibility checks to discards. Serialize activation events and actions as far as possible, but Chrome does not offer an atomic check-and-remove operation: a narrow race remains between the final check and the API call. Document and test this limitation.

Delivery is at least once; execution is deduplicated by command ID and bounded by session and expiry. Never promise exactly-once behavior across a crash between a Chrome side effect and its acknowledgment. Never blindly retry an uncertain close or restore. Retain prepared recovery metadata and display uncertain outcomes separately, so users can recover without silently duplicating tabs.

## 6. Lifecycle policy

Evaluate policy every 30 seconds and after relevant events. Deadlines are lower bounds, not exact execution times. Use coordinator timestamps; track monotonic elapsed time while running, persist UTC timestamps, and conservatively resynchronize after clock jumps or sleep.

| Setting | Proposed default |
|---|---:|
| Normal discard inactivity | 30 minutes |
| Warning inactivity | 2 hours |
| Close inactivity | 6 hours |
| Minimum warning grace | 30 minutes |
| Snooze | 1 hour, selectable |
| Evaluation interval | 30 seconds |
| Heartbeat / disconnect timeout | 15 / 45 seconds |

The close deadline is the later of last access + close threshold and successful warning submission + grace. Thus a normal warning at two hours permits closure at six hours; a delayed warning at six hours cannot cause immediate closure.

- **Keep:** reset inactivity to now and begin a new stale period. It does not pin or permanently protect the tab.
- **Snooze:** suppress automatic actions until the selected deadline. On expiry, begin a fresh stale period with inactivity starting then, avoiding immediate closure.
- **Revisit:** reset inactivity and clear stale-period warnings and pending commands.
- **Navigation:** reset the stale period conservatively; recovery metadata must describe the current page.
- **Manual Close:** explicit dashboard action, revalidated for identity and recorded for recovery. Active/pinned tabs remain protected in the MVP UI; Keep and Snooze remain available.
- **Discard failure:** record why and retry with backoff. Do not automatically close a tab unless discard succeeded or Chrome reports it already discarded, followed by a valid warning.
- **Settings change:** increment settings version and invalidate pending commands. Re-evaluate thresholds; never shorten an already-promised warning deadline for the same stale period.

Discarded, warning, and snoozed are separate attributes rather than one exclusive status. A tab can be discarded and warned simultaneously. Derive a display status from these attributes.

### Notifications and offline behavior

Create one batch notification per evaluation window, initially coalescing for 60 seconds. Record which stale periods it covers. Include the dashboard as the detailed action surface for Close, Keep, and Snooze.

A successful notification means the OS accepted the submission, not proof that the user saw it. Check authorization where available. If submission fails or notifications are denied, show a dashboard warning and block automatic closure for affected tabs; retry with backoff. Dashboard visibility alone does not satisfy the warning requirement. Ignoring an accepted notification does not block closure after the deadline.

On disconnect, suspend automatic actions immediately when detected; commands also expire and must have a live authenticated port at execution. On reconnect or wake, reconcile a full snapshot and issue a fresh warning with a full grace period before closing previously warned tabs. Do not perform catch-up closures in a burst.

Incognito is unsupported for the MVP: do not request incognito participation or collect incognito metadata.

## 7. Memory-pressure coordination

Use macOS normal/warning/critical pressure events as the primary signal. Display available system memory telemetry as context; do not interpret a simple used-RAM percentage as pressure or attribute it to Chrome.

Proposed initial policy, to be validated on real hardware:

- On warning/critical pressure, consider otherwise eligible tabs inactive for at least 5 minutes.
- Rank globally by descending inactivity, with stable profile/tab tie-breakers. Leave per-tab memory estimates absent unless a reliable non-invasive source is validated.
- Discard at most 3 tabs per batch; permit one batch in flight globally.
- Reassess after 5 seconds before another batch. Stop if pressure clears, no candidates remain, or the adapter is unavailable.
- Require 30 seconds of normal pressure before leaving pressure mode; rate-limit failed candidates.
- Pressure may accelerate discard only. Warning and closure grace remain unchanged.

If the pressure adapter fails, show degraded status and continue ordinary time-based behavior. Do not substitute guessed per-tab memory figures.

## 8. Persistence model

The coordinator is the only database writer. Use migrations, foreign keys, WAL, a busy timeout, and `synchronous=FULL` for durable pre-close commits. The database and its WAL/SHM files stay in the same private application directory. SQLite documents that FULL syncs WAL transactions at commit, whereas NORMAL can lose committed transactions after power loss.

| Table | Important fields |
|---|---|
| profiles | ID, label, credential verifier, last seen, registration state |
| settings | schema/version, lifecycle thresholds, grace, pressure parameters |
| tab_state | composite identity, revision, URL/title, access time, flags, stale-period ID, discard state, snooze deadline |
| warning_batches | ID, submission state/time, native notification identifier |
| warning_items | batch ID, tab identity, stale-period ID, promised close deadline |
| commands | ID, action, target identity, expected revision, expiry, prepared metadata, result state |
| recovery_records | ID, command ID, profile ID, URL/title, reason, prepared/closed times, outcome, expiry |
| restore_operations | ID, recovery ID, destination profile, request/result state, created tab identity when known |
| schema_migrations | applied migration version |

Recovery records expire 30 days after confirmed closure. Prune on startup and hourly, including related expired command metadata. Resolve or surface uncertain records, then expire their retained URLs 30 days after preparation. Bound execution-ledger retention and clear obsolete tab state after reconciliation.

Record automatic and explicit dashboard closures with different reasons. A successful restore marks a record restored but does not delete it before retention expiry; the UI requires an explicit action to restore it again. Reject unsupported URL schemes; allow only validated HTTP/HTTPS URLs for MVP recovery. Such unsupported tabs are excluded from automatic closure so the app does not promise unusable recovery.

## 9. Dashboard and local security

Serve embedded assets and APIs on `127.0.0.1` using an OS-assigned port. Do not listen on LAN interfaces. Keep the chosen endpoint in a private discovery file for bridges and launch tooling.

The authenticated extension can request a single-use dashboard launch ticket. Exchange a fragment-carried ticket for an HttpOnly, SameSite=Strict session cookie through a same-origin request, then clear the fragment. Tickets expire after 60 seconds; never put credentials in query strings or logs. Keep authentication responses and metadata uncached.

Enforce exact Host and Origin validation on mutations and ticket exchange, CSRF tokens, no permissive CORS, bounded request bodies, a restrictive CSP, and frame blocking. Require authenticated SSE and read endpoints. Render titles and URLs as text; never inject page-provided HTML. Bundle all assets locally; no CDN, analytics, or telemetry.

Protect the Unix socket directory with mode 0700 and socket/database credentials with 0600; verify peer user identity where supported. Native host manifests allowlist only the release extension ID. Pairing and per-profile credentials supplement the allowlist: native messaging alone is not a complete authentication boundary.

Security boundary: prevent network access, arbitrary web pages, other OS users, and unpaired extension clients from controlling tabs. Fully compromised software running as the same macOS user is outside the MVP threat model. Do not claim protection from it.

Dashboard views:

- Overview: pressure status, service health, connected/disconnected profile groups, tab inactivity and lifecycle status.
- Tab actions: Close, Keep, Snooze; explicit results and stale-selection errors.
- Recovery: individual/bulk restoration and per-profile availability.
- Settings: thresholds, labels, pairing, notification status, startup status.

Restoration routes only to the recorded profile. Disconnected destinations produce unavailable results without silent rerouting or delayed automatic restores. Bulk restore returns a result per record, with bounded concurrency. The dashboard's own exact local origin is excluded from automatic actions as an operational safeguard; this is not a user-configurable website whitelist.

## 10. macOS installation and operations

Install the signed application bundle and bundled bridge/native adapter. A setup flow registers a per-user LaunchAgent and writes the Chrome native messaging manifest in the documented per-user location, referencing the installed absolute bridge path and release extension ID. Installing the extension in each desired Chrome profile remains a separate user step.

LaunchAgent supervises one coordinator per user login. Run without root privileges. Place persistent data under `~/Library/Application Support/StaleTabs/` and logs under `~/Library/Logs/StaleTabs/`; choose a short private runtime socket path within macOS Unix-socket path limits. Startup registration failure is visible and does not silently degrade into independent bridge services.

Sign all nested executables, notarize the distributable, and verify both Apple Silicon and Intel packages. A manual signed upgrade is sufficient for MVP; automatic updates are out of scope. Upgrades stop action dispatch, finish or mark pending work uncertain, migrate safely, and require profile resynchronization. Back up the database before schema migrations; fail closed if migration fails.

Uninstall stops the service and removes startup/native-host registration. Offer an explicit separate choice to delete history and credentials. Logs rotate and omit URLs, titles, credentials, and launch tickets by default.

## 11. Proposed repository structure

```text
_docs/
  plan.md
  archetecture.md
extension/
  src/background/
  src/setup/
  src/protocol/
dashboard/
  src/views/
  src/components/
  src/api/
cmd/staletabs/
internal/
  coordinator/
  policy/
  profiles/
  protocol/
  transport/
  storage/migrations/
  recovery/
  notifications/
  platform/darwin/
  httpapi/
  assets/
protocol/
  schemas/
platform/macos/
  adapter/
  packaging/
tests/
  integration/
  fixtures/
```

JSON schemas are the protocol source of truth; validate both Go and TypeScript implementations against shared fixtures. Keep policy independent of Chrome, transport, clock, and OS bindings so lifecycle decisions can be tested deterministically.

## 12. Validation and implementation sequence

1. **Feasibility:** two real Chrome profiles connect to one coordinator; test framing, stable identities, restart behavior, native notifications, pressure signals, and installer registration.
2. **Observation:** pairing, snapshots, event reconciliation, dashboard, settings, SQLite migrations. No automatic actions yet.
3. **Discard:** protection checks, central ranking, pressure batching, failure handling, and measured idle overhead.
4. **Warning and closure:** notification acknowledgments, grace, durable prepare/execute, command expiry, recovery, and crash reconciliation.
5. **Restoration and release:** bulk/profile-aware restore, retention, packaging, signing, notarization, and acceptance tests against plan.md.

Required fault tests include activation/pin/navigation between prepare and execute; disconnect mid-command; coordinator/extension crash after close but before acknowledgment; tab-ID reuse; duplicate events/commands; worker suspension; clock changes and sleep; denied notifications; disk full or database commit failure; unavailable original profile; and partial bulk restores.

Measure idle CPU/RSS for coordinator and all bridges, wakeups, dashboard cost, and behavior with large tab inventories across profiles. Establish budgets from the first working spike rather than claiming unmeasured memory savings. No code is authorized by this design document alone.

## 13. External references

- [Chrome native messaging: framing, host lifecycle, registration, and limits](https://developer.chrome.com/docs/extensions/develop/concepts/native-messaging)
- [Chrome extension service worker lifecycle](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle)
- [Chromium security FAQ: native messaging trust limitations](https://github.com/chromium/chromium/blob/main/extensions/docs/security_faq.md)
- [Apple memory-pressure dispatch source](https://developer.apple.com/documentation/dispatch/dispatchsourcememorypressure)
- [SQLite write-ahead logging and commit durability](https://www.sqlite.org/wal.html)

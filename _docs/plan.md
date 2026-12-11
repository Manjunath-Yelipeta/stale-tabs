# Smart Chrome Tab Manager — MVP Project Plan

## 1. Objective

Build a macOS application consisting of a Chrome extension installed in each participating profile and a shared local companion service that reduces memory consumption and tab clutter by monitoring tabs, identifying stale tabs, unloading them, notifying the user, and automatically closing them after a grace period. Provide a recovery mechanism for closed tabs.

## 2. Agreed scope

| Feature | Decision |
|---|---|
| Primary objective | Memory optimization and tab management |
| Monitoring | Tabs across all windows of connected Chrome profiles |
| Browser | Google Chrome only |
| Operating system | macOS only |
| Architecture | Per-profile extension + shared local companion service |
| Dashboard and settings | Unified across connected profiles |
| Stale detection | Context-aware, within MVP protection rules |
| Lifecycle | Unload → Notify → Auto-close |
| Thresholds | User-configurable |
| Protected tabs | Active and pinned tabs |
| Notifications | Batch notifications and dashboard |
| Manual actions | Close, Keep, Snooze |
| Automatic closure | Enabled, even if notification is ignored, after the grace period |
| Recovery | 30-day history with individual and bulk restoration |
| Unloading strategy | Time-based and memory-pressure-based |
| Prioritization | Inactivity and memory consumption where available; inactivity fallback |
| Storage | Local companion database; no cloud or external backend |

## 3. Functional requirements

| ID | Feature | Requirement |
|---|---|---|
| FR01 | Tab monitoring | Monitor tabs across all windows of each connected Chrome profile. |
| FR02 | Activity tracking | Track when each tab was last accessed. |
| FR03 | Stale detection | Identify inactive tabs using configurable thresholds and protection rules. |
| FR04 | Memory monitoring | Monitor system memory centrally through the companion service. |
| FR05 | Prioritization | Rank eligible tabs across connected profiles by inactivity and memory consumption where reliable measurements are available; otherwise rank by inactivity. |
| FR06 | Automatic unloading | Discard stale tabs without closing them. |
| FR07 | Notifications | Send batch notifications before automatic closure; avoid repeated notifications for the same stale period. |
| FR08 | Automatic closure | Close eligible tabs after the configured grace period, even if the warning is ignored. |
| FR09 | Tab protection | Exclude active and pinned tabs from automatic actions. |
| FR10 | Dashboard | Display tabs grouped by profile, inactivity duration, and lifecycle status. |
| FR11 | Manual controls | Allow users to close, keep, and snooze tabs. |
| FR12 | Recovery | Maintain a 30-day history of automatically closed tabs, recording profile identifier, title, URL, closure time, and reason. |
| FR13 | Restoration | Restore individual or multiple closed tabs into their original profiles. |
| FR14 | Settings | Allow users to configure centralized lifecycle thresholds. |
| FR15 | Profile registration | Register each participating extension instance with a stable profile identifier and user-friendly label. |
| FR16 | Coordination | Companion service coordinates global ranking and issues profile-specific actions in bounded batches. |
| FR17 | Offline safety | Suspend automatic actions when the companion is unavailable; reconcile state on reconnect. |
| FR18 | Connection status | Show connected and disconnected profiles in the unified dashboard. |

## 4. Tab lifecycle

```mermaid
flowchart TD
    A[Track tab activity] --> B{Eligible and stale?}
    B -->|No| A
    B -->|Yes| C[Discard tab without closing]
    C --> D[Send batch notification]
    D --> E{Grace period elapsed and still eligible?}
    E -->|No| A
    E -->|Yes| F[Save recovery record and close tab]
    F --> G[30-day recovery history]
    G --> H[Individual or bulk restoration]
```

### Proposed default thresholds

All lifecycle thresholds are measured from the last tab access, subject to the notification grace period and protection rules.

| Action | Default inactivity duration |
|---|---:|
| Unload | 30 minutes |
| Notify | 2 hours |
| Auto-close | 6 hours |

- Revisiting a tab resets its inactivity timer.
- High memory pressure may trigger earlier unloading of eligible inactive tabs, but does not bypass the closure warning or grace period.
- Recheck protection and eligibility immediately before each automatic action.
- Snoozed tabs are temporarily excluded from automatic actions.

## 5. Multi-profile architecture

```mermaid
flowchart TD
    A[Chrome personal profile extension] <--> S[macOS local companion service]
    B[Chrome work profile extension] <--> S
    C[Chrome learning profile extension] <--> S
    S <--> D[Local database]
    S <--> U[Unified dashboard]
    M[System memory metrics] --> S
```

- Install the extension separately in each profile to be managed. Unregistered profiles are not controllable.
- Each extension observes and acts only on tabs belonging to its own profile. Use a stable profile identifier plus a session-scoped tab identifier to route commands correctly.
- The companion is the central decision maker, with authoritative settings, recovery history, and memory-pressure coordination. Extensions report state and recheck eligibility before executing commands.
- During high memory pressure, select candidates across connected profiles, discard in bounded batches and reassess pressure before issuing more actions.
- If the companion disconnects, suspend automatic unloading and closure. On reconnect, refresh tab state before resuming; never replay stale destructive commands blindly.
- Restore URLs only into the original profile. If it is disconnected, report that restoration is unavailable until it reconnects; do not silently open another profile.
- A local companion installer and authenticated local communication are required. Exact transport (e.g. native messaging with a shared coordinator), database and dashboard implementation are system-design decisions.

## 6. Non-functional requirements

- **Privacy:** Store settings, tab metadata, and recovery history locally. No external server or cloud storage. Authenticate local extension connections and restrict access to the local dashboard and service; do not expose them to the network.
- **Performance:** Minimize CPU and memory overhead introduced by the extension.
- **Reliability:** Preserve settings and recovery history across browser restarts.
- **Usability:** Provide a simple dashboard and sensible configurable defaults.
- **Compatibility:** Chrome Manifest V3 on macOS.
- **Safety:** Recheck whether a tab is protected immediately before unloading or closing it. Preserve recovery metadata before automatic closure.

## 7. Proposed technical capabilities

| Capability | Chrome API |
|---|---|
| Monitor tabs | `chrome.tabs` |
| Unload tabs | `chrome.tabs.discard()` |
| Close tabs | `chrome.tabs.remove()` |
| System memory monitoring | `chrome.system.memory` |
| Periodic monitoring | `chrome.alarms` |
| Notifications | `chrome.notifications` |
| Profile-local persistence | `chrome.storage.local` |
| Central persistence | Local database (technology TBD) |
| Extension-companion communication | Native messaging or authenticated local transport (TBD) |
| Restore tabs | `chrome.tabs.create()` |

### Technical limitations and risks

- System memory is measurable, but reliable individual tab memory consumption is not generally available through standard Chrome extension APIs. Use inactivity-based ranking when reliable per-tab measurements are unavailable.
- System memory utilization includes applications other than Chrome; it is not a direct measurement of Chrome memory usage.
- Discarding a tab can cause its page to reload when revisited. Restoring a closed tab reopens its URL but does not guarantee recovery of unsaved work or page state.
- Only active and pinned tabs are explicitly protected in the agreed MVP. Background meetings, media, downloads, and unsaved work may be disrupted. Chrome itself may decline to discard certain tabs.
- Periodic alarms are not exact timers; automatic actions may occur after their configured thresholds.
- API feasibility and permissions should be verified during system design and implementation.

## 8. Out of scope for MVP

- AI/LLM-based tab classification.
- Cloud synchronization.
- Cross-browser support.
- User accounts and cloud authentication (local connection authentication remains required).
- Windows and Linux support.
- Website whitelisting.
- Dedicated media, download, and unsaved-work protection rules.
- Guaranteed unsaved-work detection or recovery.
- Advanced usage analytics.

## 9. Acceptance criteria

| Scenario | Expected behavior |
|---|---|
| Eligible tab inactive for 30 minutes | Discard it without closing it. |
| Eligible tab inactive for 2 hours | Include it in a batch notification. |
| Eligible tab inactive for 6 hours | Automatically close it after the warning and grace period. |
| User ignores a notification | Close the eligible tab after the grace period. |
| Tab is active or pinned | No automatic unloading or closure. |
| User revisits a tab | Reset its inactivity timer. |
| High system memory utilization | Prioritize and discard eligible inactive tabs using reliable memory measurements where available, or inactivity otherwise. |
| User snoozes a tab | Temporarily exclude it from automatic actions. |
| User restores a closed tab | Reopen its recorded URL in its original profile. |
| User selects multiple recovery records | Restore their URLs in bulk, each in its original profile. |
| Recovery record exceeds 30 days | Automatically delete the record. |
| Chrome restarts | Preserve settings and recovery history. |
| User changes thresholds | Apply the updated thresholds to subsequent lifecycle evaluations. |
| Multiple connected profiles | Dashboard displays all their tabs grouped by profile. |
| High memory pressure across profiles | Companion ranks globally and coordinates batches without independent competing cleanup loops. |
| Companion unavailable | Extensions suspend automatic actions. |
| Companion reconnects | Refresh state and revalidate eligibility before resuming. |
| Original profile disconnected during restore | Report unavailability; never restore into another profile automatically. |
| Companion restarts | Central settings and recovery history persist. |
| Active or pinned tab in any profile | Excluded from automatic actions. |

## 10. Details to settle during system design

These are implementation details, not additional agreed features:

- Memory-pressure threshold, minimum inactivity for early unloading, batch size, and monitoring frequency.
- Exact ranking formula if reliable per-tab memory measurements become available.
- Snooze duration and precise semantics of the Keep action.
- Grace-period handling when Chrome is offline, notifications fail, or thresholds change.
- Tab tracking persistence across browser restarts and handling of incognito windows.
- Dashboard layout, data models, permissions, and testing strategy.
- macOS installer, companion lifecycle, local transport authentication, profile registration and reconnection.
- Durable recovery records and command acknowledgments; prevent duplicate or misrouted destructive actions.
- macOS memory-pressure metric and hysteresis; validate whether reliable per-tab measurements can be obtained without invasive permissions.

## 11. Next step

Design the per-profile Manifest V3 extension, macOS companion service, secure communication protocol, centralized memory-pressure coordinator, notification manager, unified dashboard, local database, profile-aware recovery, data models, installer and project folder structure. Then implement and test the MVP against the acceptance criteria above.

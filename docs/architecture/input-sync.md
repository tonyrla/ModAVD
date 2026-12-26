# One-way input sync for ModAVD on Windows

**Status** • Proposed design for Fishtank 0.60.0. No implementation or performance measurements yet.

When the operator presses and holds the mouse in the main window, every selected character should start moving on that press. Steering must track changes in direction throughout the hold. A release must stop movement everywhere. The main is the only source of group input and an equal recipient of every group event.

## Operator contract

Use one main and up to seven selected followers for the initial test. Start with sync off. Show the main, the selected followers and each connection's readiness before enabling. Use one explicit control to stop sync. Never promote a window just because it gained focus.

| Action | Required behavior |
| --- | --- |
| Press in the main with sync on | Snapshot ready participants, including the main. Submit one down event to each in the same dispatch pass. |
| Hold still, then steer | Keep the contact down without repeat taps. Send the first movement immediately and subsequent position changes as they arrive. |
| Release, including outside the display | End the gesture on every destination that accepted the press. Capture the pointer during the drag. |
| Operate a follower or an unselected window | Only that instance receives the direct input. No event travels back or sideways. |
| Remove a follower during a hold | Release its group contact. Continue the gesture on remaining members. |
| Add or reconnect a follower | Join at the next press. Never inject a partial gesture. |
| Change main, lose main focus or capture, stop sync or close main | Cancel the group gesture, release owned contacts and invalidate queued moves. Require a fresh press. |
| Sync off or no followers | Preserve stock local input, including shortcuts and key mappings. |

Start with left-button holds, taps and drags on equally sized Android displays with the same orientation. Window scale may differ. Reject an incompatible guest layout before joining it. Defer text, macros, keyboard replication, multi-touch and cross-resolution mapping. Show a clear warning when a selected instance drops out. A synchronized gesture cannot keep different game screens aligned.

## 1. Prove the transport with two instances

**Reference revisions** • [ModAVD packaging repository](https://github.com/ModAVD/ModAVD/tree/0d67d386e8cc95f82a5f21dec84e19d805132e77) and [Fishtank input agent](https://github.com/ModAVD/ModAVDQemu/blob/f8066786cc3cba1207144af07eea7ac14f465fb1/android/android-ui/apps/fishtank/agents/user_event_agent.cpp). On an update, resolve the ModAVDQemu revision from [window.xml](../../manifests/window.xml) again. The engine's QEMU branch and the window's source pin can differ.

1. Follow the [Windows window-only build guide](../../tools/build/README.en.md). Build the unchanged window first and record its input latency using a disposable Android touch visualizer. Match resolution, refresh rate and workload for later comparisons.
2. Trace the Qt pointer source through coordinate conversion to `grpc_sendMouseEvent` and `flushBufferedTouches` in `android/android-ui/apps/fishtank/agents/user_event_agent.cpp`. Observe which path handles a normal left drag. Tag the physical origin before mapped inputs converge. Pick one dispatch point per logical event and prove that a down is never emitted twice.
3. Inspect `initializeGrpcUserEventAgent`, `getWriter()` and `asyncInputEventWriter()` in the pinned checkout. Verify stream lifetime, thread ownership, buffering, write completion and how each local endpoint authenticates. The current agent holds a single client.
4. Open two authorized, long-lived streams before enabling sync. Keep the follower's own window open. Confirm it still accepts direct local input and that a slow second stream cannot block the first. Verify whether a held contact expires and how a broken stream clears a press.
5. If concurrent clients conflict, test forwarding to each window's existing writer over a user-restricted local channel. Keep the main on the same scheduling path. Never expose a new network listener or disable authentication. Document the result before expanding scope.

**Exit test** • Script a press, two seconds stationary, three changes of direction and a release. Both instances must see the start before the release, exactly one down and up, and the same turns in order. A subsequent follower gesture must leave the main untouched. Repeat with the follower stalled. Record failures before proceeding.

## 2. Implement the shared dispatcher

- Keep group state in the window layer. Publish an immutable membership snapshot with a generation number. Identify a participant by instance and live session, independent of title, window position and focus. Keep endpoint discovery, connection setup and configuration outside input callbacks.
- Convert a physical event once to guest coordinates. Give it a sequence number, monotonic timestamp and gesture ID in host memory. Use the existing wire format. Replace the normal local write with group dispatch for this gesture.
- Enqueue the same immutable event to all ready recipients, main included, in one pass. Each destination drains independently through an ordered asynchronous writer. No main-first write, acknowledgement barrier, polling loop, frame timer or thread creation per event. Verify that the underlying writer cannot silently accumulate stale moves.
- Keep the down, initial steering move and release. Replace only superseded pending moves from the same gesture, keeping the latest position before up. Reserve capacity for cancellation. If a target cannot accept a required transition, mark it unhealthy and attempt a local release without blocking other clients.
- Track accepted presses per destination and reject stale generations. Stop old writes before a new session starts. For a direct follower press during a mirrored hold, end that follower's mirrored contact before allowing local control. Suppress further mirrored moves for it until the next group press.
- On transport failure, treat delivery as uncertain. Never retry a stale press. Verify release or reset the affected session before readmission. If the main fails, disarm the group. Test abrupt process loss separately because cleanup callbacks may never run.

## 3. Add controls and verify correctness

Build the first selector in Fishtank if supported by the two-instance experiment. Offer a main selector, follower checkboxes, live status and an obvious stop action. Keep selection stable across focus changes. Avoid global hooks. Only add manager integration if discovery or configuration requires it, in the separate ModAVDManager project.

| Test layer | Cases and evidence |
| --- | --- |
| Native unit tests with fake writers and a fake clock | Assert identical sequence IDs for required transitions, one local write, no echo, no group event from a follower and unchanged sync-off behavior. |
| Pressure and fault tests | Flood moves, stall one writer, disconnect during down, lose focus and remove or add members mid-drag. Assert bounded backlog, prompt release on healthy targets and no stale events after reconnect. |
| Windows integration | Test pointer exit, mixed host DPI, resize, mismatched guest rotation, foreground switching, minimized followers and simultaneous local control. Check a blank test surface for stuck touches. |
| Scale and endurance | Repeat with 1, 2, 4 and 8 instances. Include a sustained hold, rapid reversals, repeated taps and a 30-minute session. Log CPU, memory, frame rates and queue high-water marks. |

## 4. Measure latency before deciding whether to ship

Use a single host monotonic clock. For each event, record callback entry, each writer's enqueue time, transport submission when observable, and completion separately. Record only timing, sequence, event kind and temporary target indices. Keep instrumentation off by default.

| Measure | Definition | Provisional target |
| --- | --- | --- |
| Dispatch skew | Last minus first enqueue for the same event, including the main | p99 below 1 ms |
| Host dispatch latency | Last enqueue minus input callback entry | p99 below 2 ms |
| Added main overhead | Difference between matched sync-on and stock median main submission latency | Below 0.5 ms |
| Gesture integrity | Lost or duplicate down/up events on healthy targets, stuck contacts after recovery | Zero in the test run |

Alternate stock and synchronized runs at least three times per configuration. Start with 720 × 1280 at 60 Hz across all participants. Compare with 30 Hz under load. Use at least 1,000 moves per run and report p50, p95, p99, maximum, coalesced moves, skipped targets and sample counts. Include failed and disconnected targets separately so dropping a slow participant cannot improve the reported outcome unnoticed.

For visible response, film all windows together with a high-speed camera or use a shared-clock test harness. Compare the first visible motion, each reversal and the stop. Record the spread in frames and milliseconds, plus the main's delay against stock. At 60 Hz one refresh takes 16.7 ms. A fast enqueue alone cannot establish equal guest delivery or visible movement. Investigate repeatable gaps over one frame before accepting the design. These are engineering goals, not measured guarantees.

## 5. Deliver a maintainable window patch

1. Build on Windows with the pinned slim source tree. With PowerShell variables for the ModAVD checkout, source root, build output and a disposable copy of the emulator directory, run the following commands from the ModAVD repository.

   ```powershell
   python "$modavd/tools/build/fishtank.py" build --aosp $src --objs $objs
   python "$modavd/tools/build/fishtank.py" install --objs $objs --engine $engineCopy --require-same-dlls
   ```

2. Follow the [incoming patch guide](../../incoming/README.md). Export native commits with `git format-patch` to `incoming/window/windows-input-sync/`. Put external test scripts in its `tests/` directory. Replay with `git am --keep-cr` on a clean checkout of the exact window pin and rebuild. Verify the copied SDK actually runs the patched window.
3. Add a bilingual feature note when the user-facing feature lands. Run `python scripts/checks.py metadata`, `python scripts/privacy.py .` and `git diff --check`. Attach the revisions, test matrix, latency results, failures and remaining limits to the fork's change record.
4. Verify rollback by disabling sync and by restoring the stock window in the disposable SDK. Keep the upstream release files untouched. Recheck the window pin and repeat the two-instance test after each upstream refresh.

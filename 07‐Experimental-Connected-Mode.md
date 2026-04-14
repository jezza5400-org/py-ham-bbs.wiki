# Experimental Connected Mode (AGW)

This page documents the experimental AX.25 connected-mode workflow
used in this project.

Scope:

- Use Dire Wolf AGW interface for connected mode.
- Keep KISS available for existing UI and framing workflows.
- Provide repeatable no-radio testing for the data-link state machine.

## Why AGW for connected mode

Dire Wolf exposes connected-mode controls via AGW messages
rather than standard KISS commands.

KISS remains useful for raw frame transport, but this project uses
AGW when the goal is AX.25 link-layer behavior (connect setup,
retry timers, connected data path, and disconnect status).

### AGW vs KISS in this project

| Interface | Best use here | Limitation for connected mode |
| --- | --- | --- |
| KISS | Raw AX.25 frame transport and framing experiments | Does not provide a full host-side connect/disconnect control surface in Dire Wolf |
| AGW | AX.25 connected session control and status | Not a replacement for existing KISS framing workflows |

## AGW operations used by the wrapper

Connected-mode operations used by the wrapper:

| Kind | Purpose |
| --- | --- |
| `X` | Register local callsign for AGW connected-mode operations |
| `C` | Request AX.25 connect to remote callsign |
| `D` | Send connected-mode payload bytes |
| `d` | Disconnect request and disconnect indication |
| `x` | Unregister local callsign during cleanup |

Note:

- Message kind values are AGW frame-type bytes.
- Link-layer outcomes still depend on over-air behavior (or simulated no-peer timeout behavior in no-radio tests).

## Connected-mode lifecycle in this repo

The practical flow for this project is:

1. Open AGW TCP connection to Dire Wolf (`AGWPORT`).
2. Register the local callsign with `X`.
3. Send connect request with `C` to target callsign.
4. Dire Wolf enters AX.25 connected-mode state machine and sends SABM/SABME attempts.
5. If peer responds with UA, session is established and `D` payload transfer can proceed.
6. Session ends by local request (`d`), remote disconnect, or retry timeout.
7. Cleanup unregisters callsign (`x`) and closes socket.

In no-radio mode there is no peer UA, so the expected end state is retry exhaustion and disconnect indication.

## Files in this repo

- src/lib/agw.py: AGW frame encode/decode client helper.
- src/direwolf_agw.py: interactive connected-mode console client.
- direwolf.conf: test profile can run with null audio and AGW enabled.

## Dire Wolf test profile (no radio)

This mode is meant to validate state transitions and retry/timeout handling without RF hardware.

Use this profile in `direwolf.conf`:

```conf
ADEVICE null null
#PTT RIG 2 127.0.0.1:4532
AGWPORT 8000
KISSPORT 8001
```

Optional tuning for faster lab feedback (only if you want shorter retry windows):

```conf
#FRACK 3
#RETRY 5
```

## Quick test (no radio)

This validates that connected-mode state transitions are happening
even without RF hardware.

1. Start Dire Wolf with connected-mode and AGW debug:

```bash
direwolf -c direwolf.conf -d acp
```

2. In another shell run the AGW console:

```bash
PYTHONPATH=src uv run python src/direwolf_agw.py
```

3. Enter two callsigns that do not have a reachable RF peer
   (example):

```text
N0CLI1-1 N0CLI2-2
```

4. Observe both terminals until retry exhaustion occurs.

Expected result:

- Dire Wolf logs show connect handling, SABM/SABME retries, and retry timer progression.
- Python console eventually prints a disconnected retryout indication.

Example console indication:

```text
[DISCONNECTED] *** DISCONNECTED RETRYOUT With N0CLI2-2
```

## What confirms connected mode is active

Treat this as a checklist while running the no-radio test.

### In Dire Wolf logs

- Connect request accepted from AGW client.
- State transitions (for example an initial connect state, retry states, and fallback/disconnect states).
- Repeated SABME/SABM command frames.
- Retry progression and final failure message after retry limit.
- Disconnect indication generated back to AGW client.

### In Python AGW console

- Prompt accepts local/remote callsign pair.
- Optional intermediate status updates may appear while retries run.
- Final disconnect reason appears, typically retryout in no-radio mode.

If you see this pattern, the connected-mode state machine is being exercised correctly even without RF.

## Troubleshooting

| Symptom | Likely cause | Checks |
| --- | --- | --- |
| AGW client cannot connect to Dire Wolf | AGW port mismatch or Dire Wolf not running | Confirm `AGWPORT` value and listen state on port 8000 |
| Connect request returns immediate failure | Callsign registration/setup issue | Verify local callsign registration (`X`) before `C` |
| No retry progression visible | Insufficient debug level or wrong runtime profile | Start Dire Wolf with `-d acp` and correct config file |
| KISS client works but connected mode does not | Using KISS path only | Ensure AGW client path is used for connected-mode tests |
| Expected no-radio timeout never appears | Test not actually in no-radio mode | Confirm `ADEVICE null null` is active in running config |

## Moving from no-radio to over-air testing

When transitioning to real RF validation:

1. Replace `ADEVICE null null` with your real audio/radio path.
2. Keep `AGWPORT` enabled for connected-mode control.
3. Keep `KISSPORT` enabled if UI/framing workflows still need KISS.
4. Use a known reachable station that is prepared to respond to AX.25 connect attempts.
5. Verify both connect establishment and bidirectional `D` payload transfer before field use.

No-radio tests validate state machine and retries; over-air tests validate full end-to-end connected operation.

## Current limitations

- No-radio testing cannot produce a successful established session
  because no remote station returns UA.
- This mode verifies state machine behavior, retry handling,
  and timeout/disconnect signaling only.
- Successful bidirectional connected data requires an actual RF path
  (or another valid over-air equivalent).

## Suggested validation matrix

Use both rows before considering connected mode stable:

| Scenario | Expected result |
| --- | --- |
| No-radio connect to unreachable peer | Retry progression and deterministic disconnect reason |
| Real RF connect to reachable peer | Established session, `D` data exchange, clean disconnect |

## Notes for future work

- Add an automated smoke test wrapper for AGW
  connect-retry-timeout checks.
- Add a field-test checklist for successful connected sessions
  with real peer stations.
- Add structured parsing of retry/disconnect reason codes for
  richer client status output.

Potential additional improvements:

- Emit machine-readable connection state transitions for easier CI assertions.
- Persist retry/disconnect telemetry for long-run reliability tracking.
- Add scripted dual-instance lab harness (local loop-style) for repeatable connected-session bring-up tests.

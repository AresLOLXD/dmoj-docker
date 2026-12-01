# Proposal

## Why

`./scripts/doctor` checks the three `wsevent` ports only from the `site` container. `site` is on both of `wsevent`'s networks, but `bridged`, which posts the live grading events, is only on one of them. While `wsevent` listened on a single network (fixed in `ec78a28`), `bridged` got "Connection refused" on port 15101 and submission pages never updated, yet the checks run from `site` could not see that. Seen live on 2026-11-30 on the production host.

## What Changes

- `dmoj/scripts/doctor` gains one check in its `== wsevent ==` section: port 15101 of `wsevent` is connected to from inside the `bridged` container, labelled `wsevent post port (15101) from bridged`.
- If the connection fails, the check prints `✗` with the error, `doctor` exits non-zero and carries on with the remaining checks, as every other check does.
- `dmoj/tests/doctor.sh` gets cases for the passing and the failing result.

## Non-goals (what we would not build)

- No change to the three existing `wsevent` checks run from `site`, including their labels.
- No check from `celery` or from any other container: this failure was in `bridged`, the one that posts grading events.
- No check of ports 15100 and 15102 from `nginx`.
- No end-to-end check that posts an event and reads it back: a TCP connection is enough to catch this failure.
- No change to compose networks, `config.js` or `wsevent`.

## Capabilities

### New Capabilities

### Modified Capabilities
- `stack-health-check`: adds that the `wsevent` post port is also checked from `bridged`.

## Impact

- `dmoj/scripts/doctor`: one more check, so one more output line and one more way to exit non-zero.
- `dmoj/tests/doctor.sh`: stub updated, two new cases.
- Behavior for operators: an install whose `repo/websocket/config.js` still binds `wsevent` by hostname fails this check whenever the daemon picked the network `bridged` is not on. That is intended. `./scripts/update` does not rewrite that file, so it has to be edited by hand.
- No images, compose or dependency changes. `README.md` describes `doctor` only in general terms, so it does not change.

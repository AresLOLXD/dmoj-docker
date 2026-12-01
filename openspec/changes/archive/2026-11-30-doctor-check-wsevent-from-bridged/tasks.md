# Tasks

## 1. The bridged check in doctor

- [x] 1.1 Extend `dmoj/tests/doctor.sh` with the two cases of the delta spec; the fake `docker` fails the `bridged` connection to `wsevent:15101` when a case asks for it. Verify: `bash dmoj/tests/doctor.sh` prints `FAIL` for both new cases against the current `doctor`, and `PASS` for the eight existing ones.
- [x] 1.2 In `dmoj/scripts/doctor`, add the check `wsevent post port (15101) from bridged` to the `== wsevent ==` section, using the same `check` helper and `/dev/tcp` probe as its neighbours. Verify: `bash dmoj/tests/doctor.sh` passes all cases, and `bash -n` and `shellcheck` on `dmoj/scripts/doctor` report no new findings.
- [x] 1.3 Produce the Scenario-to-check report. Verify: each Scenario of this change maps to a check that ran, and any live check that did not run is named as such.

## Workflow follow-up

- On the production host the maintainer updates the checkout, runs `./scripts/doctor` with `sudo` from `/opt/dmoj-docker/dmoj`, and expects `✓ wsevent post port (15101) from bridged`.
- Archive with `/opsx:archive` only after verify is clean, in the same push as the code.

# Spec Delta

## ADDED Requirements

### Requirement: The wsevent post port is checked from bridged
The health check SHALL verify that a TCP connection to port 15101 of `wsevent` can be opened from inside the `bridged` container, and SHALL report it as `wsevent post port (15101) from bridged`. A successful connection from any other container SHALL NOT make this check pass.

#### Scenario: bridged reaches the post port
- **WHEN** `bridged` can connect to `wsevent:15101`, and `./scripts/doctor` runs
- **THEN** the output contains `✓ wsevent post port (15101) from bridged`
- **CHECK** `bash dmoj/tests/doctor.sh` prints `PASS` for `wsevent post port reachable from bridged passes`
- **CHECK** with the stack up, `cd dmoj && ./scripts/doctor | grep -F '✓ wsevent post port (15101) from bridged'` exits 0

#### Scenario: bridged cannot reach the post port although site can
- **WHEN** `site` can connect to `wsevent:15101` but `bridged` cannot, and `./scripts/doctor` runs
- **THEN** the output contains `✓ wsevent post port (15101)` for the check from `site` and `✗ wsevent post port (15101) from bridged`, the sections after `== wsevent ==` are still printed, and `doctor` exits non-zero
- **CHECK** `bash dmoj/tests/doctor.sh` prints `PASS` for `post port unreachable from bridged fails although site reaches it`

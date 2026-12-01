# The bridged check in doctor — Implementation Plan

**Spec:** `openspec/changes/doctor-check-wsevent-from-bridged/specs/stack-health-check/spec.md`
**Covers:** `tasks.md` tasks 1.1 and 1.2 (checkboxes live only in `tasks.md`).

## Global Constraints

- The output label is exactly `wsevent post port (15101) from bridged`.
- The three existing `wsevent` checks from `site`, and every other check, stay unchanged.
- No new option, environment variable in `doctor`, or helper.
- Code, comments and commits in English; Conventional Commits.

### Task 1: Check the wsevent post port from bridged

**Files:**
- Modify: `dmoj/tests/doctor.sh`
- Modify: `dmoj/scripts/doctor` (`== wsevent ==` section)

**Step 1: write the failing tests.** In `dmoj/tests/doctor.sh`:

Add this branch to the `case "$*"` of the fake `docker` (the `STUB` heredoc), after the `printenv HOST` branch:

```bash
    "compose exec -T bridged bash -c echo > /dev/tcp/wsevent/15101")
        [ -z "$FAIL_BRIDGED_WS" ] || { echo "Connection refused" >&2; exit 1; }
        ;;
```

Add these two cases before the final `exit $RESULT`:

```bash
NAME="wsevent post port reachable from bridged passes"
PORT_OUT="127.0.0.1:$PORT" run_doctor
if [ "$STATUS" -eq 0 ] && has_out "✓ wsevent post port (15101) from bridged"; then pass "$NAME"; else fail "$NAME"; fi

NAME="post port unreachable from bridged fails although site reaches it"
FAIL_BRIDGED_WS=1 PORT_OUT="127.0.0.1:$PORT" run_doctor
if [ "$STATUS" -eq 1 ] && grep -qxF -- "✓ wsevent post port (15101)" "$TMP/out" \
    && has_out "✗ wsevent post port (15101) from bridged" \
    && has_out "✓ texoid responds"; then pass "$NAME"; else fail "$NAME"; fi
```

The header comment says the script exercises "the nginx check" without the stack; update it to also name the check from `bridged`.

Also add `FAIL_BRIDGED_WS` to the comment above `run_doctor`, which documents the variables the fake reads: `FAIL_BRIDGED_WS` makes the connection from `bridged` to `wsevent:15101` fail.

**Step 2:** run `bash dmoj/tests/doctor.sh`. Expected: the 8 existing cases `PASS`, the 2 new ones `FAIL`, exit 1.

**Step 3: implement.** In `dmoj/scripts/doctor`, after the line `check "wsevent http port (15102)" ...`, add:

```bash
# site is on both of wsevent's networks, bridged is not: only this one proves bridged can post events.
check "wsevent post port (15101) from bridged" docker compose exec -T $COMPOSE_EXEC_FLAGS bridged bash -c "echo > /dev/tcp/wsevent/15101"
```

**Step 4:** run `bash dmoj/tests/doctor.sh` (expected: 10 `PASS`, exit 0), `bash -n dmoj/scripts/doctor dmoj/tests/doctor.sh`, and compare `shellcheck dmoj/scripts/doctor dmoj/tests/doctor.sh` before and after: the only acceptable new findings are the same unquoted `$COMPOSE_EXEC_FLAGS` notice every neighbouring check has.

**Step 5:** commit only these two files:

```bash
git add dmoj/scripts/doctor dmoj/tests/doctor.sh
git commit -m "feat(doctor): check the wsevent post port from bridged"
```

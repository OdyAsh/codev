# Plan: Protocols: e2e_tests check can never fail

**Specification**: [codev/specs/1488-protocols-e2e-tests-check-can-.md](../specs/1488-protocols-e2e-tests-check-can-.md)

## Executive Summary

The spec selects **Approach 2** (probe for the script, then branch): check whether a
`test:e2e` script exists via a `node -e` one-liner against the root `package.json`; if it
does, run `npm run test:e2e` and let its exit code propagate; if it does not, print an
explicit skip message (`e2e tests skipped (no test:e2e script)`) and exit 0. This is the
only option that delivers the auditable skip the issue requires while still propagating real
failures, and it stays entirely within the protocol-data layer — no porch check-runner code
changes.

The implementation is a single coordinated edit across six protocol files plus a regression
test that proves the three states (present+pass, present+fail, absent) against a fixture
repo. The work splits into two phases: (1) fix the protocol data in both trees and prove the
exact command string works under the target shells, (2) add a porch test that locks the
corrected behavior in so a future edit cannot silently reintroduce the swallow.

## Phases (Machine Readable)

<!-- REQUIRED: porch parses this JSON to track phase progress. Keep it in sync when you add or remove phases; at least two phases. -->

```json
{
  "phases": [
    {"id": "phase_1", "title": "Fix e2e_tests check command in all six protocol files"},
    {"id": "phase_2", "title": "Add porch regression test for e2e_tests three-state behavior"}
  ]
}
```

## Phase Breakdown

### Phase 1: Fix e2e_tests check command in all six protocol files

**Dependencies**: None

#### Objective

Replace the counterfeit-pass `|| echo 'e2e tests skipped (not configured)'` command with
the Approach 2 probe-and-branch command, remove the vestigial `"optional": true` field, and
apply the corrected command byte-identically to AIR/SPIR/ASPIR in both `codev/` and
`codev-skeleton/` trees. Prove the exact string runs correctly under Git Bash (the shell
porch uses on this Windows repo) for the three states before committing.

#### Files to Create / Modify

- `codev/protocols/air/protocol.json`
- `codev/protocols/spir/protocol.json`
- `codev/protocols/aspir/protocol.json`
- `codev-skeleton/protocols/air/protocol.json`
- `codev-skeleton/protocols/spir/protocol.json`
- `codev-skeleton/protocols/aspir/protocol.json`

#### Deliverables

- [ ] The `e2e_tests` check `command` in all six files is replaced with the Approach 2
      probe-and-branch string (see Test Plan for the exact string).
- [ ] The vestigial `"optional": true` field is removed from all six `e2e_tests` check
      objects (spec Open Questions resolution).
- [ ] The corrected command string is byte-identical across all six files.
- [ ] No `|| echo` swallow pattern remains in any `e2e_tests` check command.
- [ ] The exact command string is verified by running it in a throwaway fixture repo on
      this machine's Git Bash for each of the three states (present+pass, present+fail,
      absent), with observed exit codes recorded in the thread log.

#### Acceptance Criteria

- [ ] All six protocol files carry the identical corrected command string.
- [ ] `"optional": true` is gone from all six `e2e_tests` blocks.
- [ ] `grep -rn "e2e tests skipped (not configured)" codev/protocols codev-skeleton/protocols`
      returns nothing.
- [ ] Manual fixture-repo runs confirm: present+pass → exit 0 with suite output;
      present+fail → non-zero exit with failure output; absent → exit 0 with
      `e2e tests skipped (no test:e2e script)`.
- [ ] Existing porch check tests still pass (`pnpm --filter @cluesmith/codev test`).

#### Test Plan

The corrected command string (Approach 2, from the spec):

```
if node -e "process.exit(require('./package.json').scripts?.['test:e2e'] ? 0 : 1)" 2>/dev/null; then npm run test:e2e 2>&1; else echo 'e2e tests skipped (no test:e2e script)'; fi
```

Manual verification (run from a temp fixture dir under Git Bash, the shell porch uses on
Windows):

1. **Present + passing**: write a `package.json` with `"scripts": { "test:e2e": "echo e2e-ok" }`,
   run the command → expect exit 0 and `e2e-ok` in output.
2. **Present + failing**: `"test:e2e": "exit 3"`, run the command → expect exit 3 (non-zero
   propagated).
3. **Absent**: `package.json` with no `test:e2e` script → expect exit 0 and the explicit
   skip line.
4. **No package.json**: empty dir → probe fails → expect exit 0 and the explicit skip line.

Record the observed exit codes in `codev/state/spir-1488_thread.md`.

### Phase 2: Add porch regression test for e2e_tests three-state behavior

**Dependencies**: Phase 1

#### Objective

Lock the corrected behavior in with an automated test so a future protocol edit that
reintroduces `|| echo` (or otherwise breaks exit-code propagation) fails CI. The test
exercises the corrected command string from Phase 1 against a fixture repo for the three
states and asserts pass/fail/skip semantics via `runCheck`.

#### Files to Create / Modify

- `packages/codev/src/commands/porch/__tests__/bugfix-1488-e2e-check-exit-code.test.ts`
  (new; follows the `bugfix-<id>-<slug>.test.ts` naming convention already in the dir)

#### Deliverables

- [ ] New test file that imports `runCheck` from `../checks.js` and a fixture-repo helper
      (create temp dirs with `node:fs`/`node:os` like `checks.test.ts` does).
- [ ] Three cases: present+pass → `result.passed === true`; present+fail →
      `result.passed === false` with non-zero exit; absent → `result.passed === true` and
      output contains `e2e tests skipped (no test:e2e script)`.
- [ ] The test uses the **exact** command string from Phase 1 (single source: read it from
      one of the protocol.json files at test time, or inline a constant with a comment
      pointing at the protocol files, so the test fails if the protocol and test drift).
- [ ] Test passes on this Windows/Git Bash environment.

#### Acceptance Criteria

- [ ] New test file exists and passes: `pnpm --filter @cluesmith/codev test -- bugfix-1488`.
- [ ] Full porch test suite still green: `pnpm --filter @cluesmith/codev test`.
- [ ] Lint/typecheck pass for the package (`pnpm --filter @cluesmith/codev lint` /
      `typecheck` if defined).
- [ ] The test asserts the skip **message**, not just exit 0, so a silent-pass regression
      (Approach 1) would also be caught.

#### Test Plan

Run the new test file directly and then the full package suite. The test itself is the
deliverable; manual fixture runs from Phase 1 are the cross-check that the test's command
string matches real shell behavior.

## Risks and Mitigation

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Shell-quoting the `node -e` one-liner breaks under Git Bash or POSIX sh | Medium | Medium | Phase 1 manually runs the exact string in a fixture repo on Git Bash before committing; fall back to Approach 1 (silent `--if-present`) only if unresolvable, and flag to architect |
| Test command string drifts from protocol files over time | Low | Medium | Test reads the command from a protocol.json at runtime (or references the file path in a comment) so drift fails the test |
| `node` unavailable in test CI environment | Low | Low | Phase 1 manual runs cover the real shells; the test skips gracefully if `node` is absent (probe fails → skip path) |
| Removing `"optional": true` breaks a consumer | Low | Low | Spec confirms grep shows nothing reads it; if a consumer surfaces, leave the field in place (harmless) |

## Documentation Updates

None. The change is protocol data + a test. No README/arch/lessons updates required — the
spec is the record. The thread log (`codev/state/spir-1488_thread.md`) captures the manual
fixture-run evidence.
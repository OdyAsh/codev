# Specification: Protocols: e2e_tests check can never fail

<!--
SPEC vs PLAN BOUNDARY:
This spec defines WHAT and WHY. The plan defines HOW and WHEN.
Keep implementation phases, file paths, code, and "first we will… then we will…"
out of the spec — those belong in codev/plans/<id>-*.md.
-->

## Problem Statement

The `e2e_tests` check in three protocol definitions (AIR, SPIR, ASPIR) is a no-op that
**cannot fail**. Its command is:

```
npm run test:e2e 2>&1 || echo 'e2e tests skipped (not configured)'
```

The `|| echo` was added to tolerate repositories that have no `test:e2e` script, but it
swallows **every** non-zero exit — including a real, red e2e suite in a repository that
*does* have one. The check therefore reports green in ~0.1s having either run nothing (no
root `test:e2e` script exists in this repo) or having ignored genuine failures elsewhere.

A check that cannot fail is worse than no check: it stamps a green `e2e_tests` line into
every porch run, which reads as verified e2e coverage. This erodes trust in the entire
porch check surface — a builder or architect who sees `✓ e2e_tests` reasonably assumes e2e
passed. Discovered during AIR #1478, where the builder noticed the check passed instantly
without executing anything and ran the relevant suite manually instead.

Affected: every project on the AIR, SPIR, or ASPIR protocol — i.e. essentially all
Codev-managed work. The defect is silent, so it has been masking real e2e status since the
check was introduced.

## Current State

- The `e2e_tests` check command is identical in six files (three protocols × two trees):
  - `codev/protocols/air/protocol.json` (and `codev-skeleton/` twin)
  - `codev/protocols/spir/protocol.json` (and `codev-skeleton/` twin)
  - `codev/protocols/aspir/protocol.json` (and `codev-skeleton/` twin)
- The command unconditionally ends in `|| echo 'e2e tests skipped (not configured)'`, so the
  shell's exit code is always 0.
- This repo's root `package.json` has no `test:e2e` script (the real suite lives in
  `packages/codev` and is run via `pnpm --filter @cluesmith/codev test:e2e`). So in this
  repo the check is doubly inert: nothing runs, and even if something ran and failed, the
  `|| echo` would mask it.
- The check carries `"optional": true`, but that field is **not read anywhere** in porch's
  check runner (`packages/codev/src/commands/porch/checks.ts`) — it is vestigial and has no
  effect on pass/fail.
- Spec 550 already shipped the sanctioned mechanism for repos without e2e: a
  `porch.checks` override in `.codev/config.json` (`"e2e_tests": { "skip": true }`), which
  porch logs as an explicit skip (`? Check "e2e_tests" skipped (.codev/config.json)`) rather
  than a counterfeit pass.

## Desired State

- When a repository **has** a `test:e2e` script, the `e2e_tests` check runs it and
  **propagates its exit code** — a red suite fails the check.
- When a repository **lacks** a `test:e2e` script, the check emits an **explicit skip
  message** and exits 0 — never a counterfeit pass that looks like coverage.
- The fix is applied uniformly to all three protocol definitions **and their
  `codev-skeleton/` twins**, so adopters inherit the corrected behavior.
- A green `✓ e2e_tests` line means e2e actually ran and passed; an absent/skip line means it
  was deliberately not run. The two states are visually and semantically distinct.

## Success Criteria

- [ ] In a repo with a passing `test:e2e` script, the `e2e_tests` check runs the suite and passes.
- [ ] In a repo with a **failing** `test:e2e` script, the `e2e_tests` check **fails** (non-zero exit propagates).
- [ ] In a repo with **no** `test:e2e` script, the check prints an explicit skip message and exits 0.
- [ ] The corrected command is present and identical in all six files: AIR/SPIR/ASPIR `protocol.json` in both `codev/` and `codev-skeleton/`.
- [ ] The `|| echo` swallow pattern no longer appears in any `e2e_tests` check command.
- [ ] Existing porch check tests still pass; new tests cover the three cases above.
- [ ] The behavior is verified by actually running the check command in a fixture repo for each of the three cases (not by inspection alone).

## Constraints

- The check command is a **single shell string** executed by porch via
  `commandLaunch().spawnShellString` — Git Bash on Windows, `sh`/`bash` on POSIX. Any
  solution must be valid POSIX shell that also runs under Git Bash on Windows.
- The command runs from the **repository root** (no `cwd` override on the e2e check).
- Porch executes the command and keys pass/fail solely on the **exit code**
  (`checks.ts` `runCheck`); there is no per-check "skip" result channel other than the
  config override. The fix must therefore express "skip" as *exit 0 + explicit message* and
  "fail" as *non-zero exit*.
- Framework files resolve at runtime via the four-tier chain; the skeleton twins must be
  edited in lockstep with the `codev/` copies (dual-tree rule).
- No change to porch's check-runner code is required or desired for this fix — the defect is
  in the protocol data, and the fix should stay in the protocol data.

## Assumptions

- Repos using these protocols are Node/npm-based (the command is `npm run test:e2e`); a repo
  with no `package.json` or no `node` simply has no `test:e2e` script and should take the
  explicit-skip path.
- `node` is available wherever `npm` is (npm ships with node), so a `node`-based script
  probe is safe; if `node` is somehow absent, the probe fails and the check takes the
  explicit-skip path — acceptable.
- The vestigial `"optional": true` field can be left in place (harmless) or removed; it does
  not affect behavior either way.
- Spec 550's `porch.checks` skip override remains the mechanism for a repo that *has* an e2e
  script but wants to opt out; this fix does not remove or alter that path.

## Solution Approaches

### Approach 1: `npm run --if-present test:e2e`

Replace the command with `npm run --if-present test:e2e 2>&1`.

- **Pros**: Minimal, one-token change; uses npm's own semantics — `--if-present` exits 0
  silently when the script is absent and propagates the real exit code when it is present and
  fails. No manual JSON probing.
- **Cons**: When the script is absent, npm prints nothing and exits 0 — a *silent* pass, not
  the **explicit skip message** the issue calls for. It removes the counterfeit "skipped"
  text but does not add an auditable skip line; a reader still cannot distinguish "ran and
  passed" from "absent" except by the absence of output.
- **Risk/complexity**: Very low.

### Approach 2: Probe for the script, then branch (recommended)

Check whether a `test:e2e` script exists; if so run it and propagate its exit code, else
print an explicit skip and exit 0. A `node` one-liner reads `package.json` and sets the
branch, e.g.:

```
if node -e "process.exit(require('./package.json').scripts?.['test:e2e'] ? 0 : 1)" 2>/dev/null; then npm run test:e2e 2>&1; else echo 'e2e tests skipped (no test:e2e script)'; fi
```

- **Pros**: Satisfies the issue's "emit an explicit skip only when the script is absent."
  Distinguishes all three states cleanly: present+pass → green, present+fail → red
  (npm's exit propagates as the `if`-body's exit), absent → explicit skip line + exit 0.
  Pure protocol-data change; no porch code touched. Works under Git Bash and POSIX sh.
- **Cons**: Slightly longer command string; relies on `node` for the probe (safe per
  assumptions) and on `package.json` being at the repo root (true for npm projects; absence
  falls through to the skip branch).
- **Risk/complexity**: Low. Main risk is shell-quoting the one-liner correctly inside JSON
  and across shells — mitigated by testing the exact string in a fixture repo on the target
  shells.

### Approach 3: First-class "skip-if-absent" check type in porch (rejected for this scope)

Add a porch check-runner feature (e.g. `skip_if_missing_script`) so the protocol expresses
intent declaratively.

- **Pros**: Cleanest long-term; moves the missing-script policy into porch where it can be
  logged uniformly.
- **Cons**: Touches porch core (`checks.ts`, types, tests) — large blast radius for a defect
  that lives entirely in protocol data. Over-engineered for this fix.
- **Risk/complexity**: High relative to the problem. Rejected.

**Recommendation: Approach 2.** It is the only option that delivers the explicit,
auditable skip the issue requires while still propagating real failures, and it stays within
the protocol-data layer (no porch code change). Approach 1 is the fallback if the explicit
skip message proves impractical to express portably.

## Open Questions

**Critical** (blocks progress)

- None.

**Important** (shapes design)

- None outstanding. (Resolved during specify review: the vestigial `"optional": true`
  will be removed from all three checks — it is dead and misleading; and the skip message
  wording is standardized to `e2e tests skipped (no test:e2e script)` across all three
  protocols.)

**Nice-to-know** (optimization)

- Whether to factor the probe into a shared shell snippet rather than repeating the literal
  command in six files. (Leaning: keep the literal identical string in all six — the
  protocol files are consumed independently and a shared include would couple them.)

## Test Scenarios

Functional:

1. **Present + passing**: fixture repo with `test:e2e` that exits 0 → check passes, suite output shown.
2. **Present + failing**: fixture repo with `test:e2e` that exits non-zero → check **fails**, exit code propagated, failure output surfaced.
3. **Absent**: fixture repo with no `test:e2e` script → check exits 0 and prints the explicit skip message.
4. **No package.json at all**: probe fails → explicit skip path, exit 0.
5. **All six files identical**: the corrected command string is byte-identical across AIR/SPIR/ASPIR in both trees.

Non-functional:

6. **Cross-shell**: the command runs correctly under Git Bash on Windows and `sh`/`bash` on POSIX.
7. **No regression**: existing porch check tests (`protocol-overrides.test.ts`, `checks.test.ts`) still pass.

## Risks and Mitigation

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Shell-quoting the `node -e` one-liner breaks under Git Bash or POSIX sh | Medium | Medium | Test the exact command string in a fixture repo on both shells before committing; fall back to Approach 1 if unresolvable |
| A repo has `test:e2e` but no root `package.json` (e.g. monorepo subdir) | Low | Low | Probe fails → explicit skip; same as today's behavior but honest. Document that e2e checks run from repo root |
| `node` unavailable in an npm-less environment | Low | Low | Probe fails → explicit skip (acceptable; no npm means no `test:e2e` anyway) |
| Removing `"optional": true` breaks a consumer that reads it | Low | Low | Grep confirms nothing reads it; if uncertain, leave it in place |

## References

- Issue #1488 (this work)
- Spec 550 (`codev/specs/550-language-agnostic-porch-checks.md`) — the `porch.checks` override/skip mechanism
- `packages/codev/src/commands/porch/checks.ts` — check runner (exit-code semantics)
- `codev/state/air-1478_thread.md` — where the no-op was discovered
- `codev/state/air-1474_thread.md`, `codev/state/air-1900_thread.md` — prior notes on the same inert check
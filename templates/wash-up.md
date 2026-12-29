# The wash-up record

Copy what's below the line into the project's `docs/changes/`, as
`2026-0058-wash-up-since-v0.10.2.md`: the next id, and the release it
starts from. PRACTICE.md's Wash-ups has the rule. A heading with nothing
under it says "None", so a reader knows that it was asked.

Two to five lines a finding. If it needs more, the commit message or the
test has it, and the record links to it.

---

# 2026-0058. Wash-up since v0.10.2

**Status:** in progress | unreleased | shipped in v0.11.0

**Scope:** `v0.10.2..<commit>`, and what was left out of it.

**Started:** 2026-12-29, in <commit>

**Finished:** 2026-12-29

## Findings

Worst first, numbered F1, F2 and on. Defects, gaps in the tests, and
documents that were wrong.

- **F1. What was wrong,** and what it would have done to a user. Since
  when: a commit or a release. Reproduce it with: the shortest case.
  **Got through because:** what should have caught it, and did not.
  **Fixed in** <commit>, with the test that now catches it.

## Suspected and cleared

What took real work to disprove, so that nobody has to do it again.

- **The suspicion,** and why it was plausible. **Checked by:** what was
  run, or "by reading only". **Not covered:** what the check did not
  reach.

## Tried and reverted

- **The fix or idea,** and the numbers or the failure that ended it.

## Left

- **What remains,** why, and where it's kept: a roadmap id, a gap, or a
  row in the documented differences.

## Checks

Results, not links alone, as CI's logs expire. All are green, or the
release waits.

- **CI:** the commit it ran on, and each platform's result.
- **Fuzzing:** each target, for how long.
- **Against the last release:** benchmarks, and the results and the work
  done on cases that use each exception a change makes.
- **Dogfooding:** what was rerun, and whether its output changed.
- **Design:** the design page, if there is one, reread: what still
  stands, what changed on it, and which exceptions to its rules went.
- **Reviewed by:** anyone else who looked, up to which commit, and which
  findings were theirs. The wash-up's own fixes are to be among it.

## Lessons

What the findings have in common, and any rule or test it changed.

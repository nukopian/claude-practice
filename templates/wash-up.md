# The wash-up record

Copy what's below the line into the project's `docs/changes/`, as
`2026-0058-wash-up-since-v0.10.2.md`: the next id, and the release it
starts from. PRACTICE.md's Wash-ups has the rule. A heading with nothing
under it says "None", so a reader knows that it was asked.

Write it for someone who has only this page, and doesn't know the code:
plain English, no shorthand, and every figure with the version it belongs
to. VOICE.md's Records and changelogs has the rule. Keep a finding short by
leaving out what the commit message or the test already says, and linking
to it, never by squeezing its sentences.

---

# 2026-0058. Wash-up since v0.10.2

**Status:** in progress | unreleased | shipped in v0.11.0

**Scope:** `v0.10.2..<commit>`, and what was left out of it.

**Started:** 2026-12-29, in <commit>

**Finished:** 2026-12-29

## Background

What the changes being checked do, in a few sentences, and what any name
used below means, such as a part of the code or "the draft".

## Findings

Worst first, numbered F1, F2 and on. Defects, gaps in the tests, and
documents that were wrong.

- **F1. What was wrong,** and what it would have done to a user. Since
  when: a commit or a release.
  - **Reproduce it with:** the shortest case.
  - **Cause:** why it happened.
  - **Got through because:** what should have caught it, and did not.
  - **Fixed in** <commit>: what was changed, and the test that now
    catches it.

## Suspected and cleared

What took real work to disprove, so that nobody has to do it again.

- **The suspicion,** and why it was plausible.
  - **Checked by:** what was run, or "by reading only".
  - **Not covered:** what the check did not reach.

## Tried and reverted

- **The fix or idea,** and the numbers or the failure that ended it.

## Left

- **What remains,** why, and where it's kept: a roadmap id, a gap, or a
  row in the documented differences.

## Design health

How the code's shape is changing, which no single finding shows. PRACTICE.md's
Wash-ups says when it's enough to suggest a clean-up.

- **Figures,** each for the last release and now: such as the links between
  files that depend on each other, the lines in all and in the largest files,
  and the functions of more than 80 lines.
- **Where the findings were:** each part of the code that had one, and the
  earlier wash-ups that found it at fault too.
- **Hard to work on:** anything that took longer than it should have, or that
  had to be changed in several places.
- **Suggested:** nothing yet, or a clean-up, with its roadmap id and the evidence.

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

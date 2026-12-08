# To do

Work for a later session, as PRACTICE.md's Planned work says. Each task
is removed in the commit that completes it, and the file with the last.

## Wash-ups wash the rules as well as the code

**From:** jdc-lab's session, 2026-12-08 (jdc-lab d33cca8dae9bd4fe39ceca1b689f3159bcbb2ff6)
**Waiting on:** nothing

**What:** add to PRACTICE.md's Wash-ups that each wash-up also reviews
the rules: list the rules in the practice, the project's `CLAUDE.md`
(and any files it reads on demand) and the memory notes that no commit
since the last wash-up gave occasion to apply, and those a commit should
have shown and didn't (watch-points). Iain keeps, merges or drops each
prune candidate (historical, stale, or said elsewhere), as he does
Ideas. Count process-only commits (`docs:` touching only TODO.md,
ROADMAP.md, the CHANGELOG, change records or MAINTAINING.md) against the
rest, to see whether the ceremony is growing.

**Why:** rules only grow. Each was earned by an incident, but none is
ever removed, so every session reads more of them and is likelier to
follow the letter of one and miss another. A review of the rules across
the projects found about 100 that hadn't come up since the last
wash-up, about 15 that were historical, stale or said elsewhere, and two
pairs that disagreed. jdc-lab's first such wash, on 2026-12-08, cut its
memory notes from 693 lines to 396 and found five facts that were wrong.
Ideas are pruned at each wash-up; the rules should be too.

**Files:** `PRACTICE.md` (How changes are made, Wash-ups). jdc-lab has
the rule in its git-ignored `CLAUDE.md` (Planned work, here: "Wash-ups
wash the rules too"): remove it there in the same session, per this
repository's CLAUDE.md, as that file isn't committed.

**Done when:** PRACTICE.md's Wash-ups says it, with its Why, and
jdc-lab's CLAUDE.md no longer does.

## The rule on importing by visibility, kept in one place

**From:** jdc-lab's session, 2026-12-08 (jdc-lab d33cca8dae9bd4fe39ceca1b689f3159bcbb2ff6)
**Waiting on:** nothing

**What:** Iain's global `~/.claude/CLAUDE.md` repeats Using it's rule
on which practice a project imports by its visibility, nearly word for
word. Cut the global copy to a pointer to Using it. Consider, too,
moving the two rules that apply only when a project is set up or goes
public (importing from the working copy, and importing by visibility)
into a "Setting up a project" part that a session reads when it does
that, rather than in every session.

**Why:** one copy of a rule can't drift; this is the same move that
stopped three copies of the practice drifting. Rules read in every
session cost context in every session, and these two came up in none of
the recent windows checked.

**Files:** `~/.claude/CLAUDE.md` (outside any repository: Iain's to
change, or Claude with his go-ahead), `PRACTICE.md` (Using it).

**Done when:** the visibility rule is written once, in PRACTICE.md, and
the global file points to it.

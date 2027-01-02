# The practice

These are the working rules shared by the projects Iain Campbell develops
with Claude Code. Each project's `CLAUDE.md` imports this file and adds
its own rules on top: what the project is for, its tests, its documents,
and any exception to what's here. Where the two differ, the project's
rule wins. Each rule comes with the reason for it, and the why behind
them all is Iain's essay,
[The process](thoughts/PROCESS.md).

## Using it

- **A project imports the practice from its working copy beside it,**
  with a line of its own in `CLAUDE.md`, outside any code span:

  ```
  @../claude-practice/PRACTICE.md
  ```

  A public project says beside it where the practice lives
  ([nukopian/claude-practice](https://github.com/nukopian/claude-practice)),
  for anyone who clones the project alone.
- **Which practice a project imports follows its visibility on GitHub**
  (`gh repo view --json visibility`), checked when its `CLAUDE.md` is set
  up and whenever the visibility changes:
  - **Private:** this file, then `@../claude-practice-private/PRIVATE.md`,
    whose rules are private.
  - **Public:** this file only.
  - **Public, with private context:** this file, and the private one only
    from a `CLAUDE.md` that is git-ignored, so nothing public points at it.
  - **Going public:** remove the private import from every committed file,
    and run gitleaks over the whole history first.
- **At the start of a session, `git -C ../claude-practice pull --ff-only`**
  (and the private one, where it's imported). Imports load before the
  pull, so if it brought changes, read them before working.

Why: one copy of the practice can't drift. Three copies did, within days.

## Planned work

- **`TODO.md` holds work for a later session,** at the top of the
  repository, committed (on `develop` where there is one), with enough
  to do it cold: what, why, what's known, the files involved, the steps,
  and how to check it's done. Not only in Claude's memory or the chat,
  which Iain can't review and a fresh session may not have.
- **At the start of a session, check for `TODO.md`.** If it's there,
  read it, ask Iain whether each task should still be done, and do the
  ones he confirms. Remove each task in the commit that completes it,
  and delete the file with the last one. A task he drops is removed too,
  saying why in the commit message.
- **Before each commit, `git pull --ff-only` and re-read `TODO.md`.**
  Sessions in other repositories add tasks, mid-session too, and a commit
  that completes a task must remove it.
- **Each task opens with where it came from and what it waits on,** so a
  session can see at a glance which tasks it can do now, and whom to tell
  when one is done:

  ```markdown
  ## Mark each match with scalar's Autovivify(false)

  **From:** scalar's session, 2026-10-25 (scalar 5fd3f0dd76c34de50c011d0389719abf85dcc0f2)
  **Waiting on:** a scalar release with Autovivify
  ```

  `From` names the repository whose session added it, the date, and the
  full hash of the commit that prompted it, or, if that work isn't
  committed yet, the last commit and "work uncommitted". `Waiting on` is
  "nothing" when the task can be done now.
- **A task added to another repository's `TODO.md` is committed and
  pushed there at once,** after a `git pull --ff-only`, as its own `docs:`
  commit. Left uncommitted, it blocks that repository's next pull and
  never reaches the session that would do it. A code fix made in another
  working copy to get past a bug stays uncommitted, with a task saying so.
- **`TODO.md` comes first:** its tasks take priority over the roadmap's
  items. When a session takes up an item, its next steps go into
  `TODO.md`, or are done at once.
- **`TODO.md` never reaches `main`.** A release waits until the file is
  gone: each task done, or, to outlast the release, a feature moved word
  for word into `ROADMAP.md`, or a decision awaiting Iain to the change
  record of the roadmap item it concerns, as an open numbered decision.
  No Claude Docs or GitHub issues for planned work: they sit outside the
  repository, apart from its history.
- **A release ends by looking in the other repositories' `TODO.md`** for
  tasks waiting on it, and telling Iain which can now be done. Nothing
  else tells their sessions it has landed.

Why: planned work survives between sessions in the open, where Iain
reviews it like any other change, and a release never carries an
unfinished list.

## The roadmap

- **`docs/changes/ROADMAP.md` holds what the project means to do:**
  features and outcomes, not session tasks. It sits beside the change
  records, as each item that's planned becomes one. These rules are kept
  here and nowhere else: the page itself says what it is, links here, and
  gives what its **Serves:** lines can say.
- **Items come in five groups,** each a `##` heading, always there, and
  saying "Nothing." when it's empty:
  - **Now** is what's being worked on, at most three items, so it stays a
    queue, not a fire-hose: each a paragraph and a link to its change
    record. Another starts only when one ships or goes back to its lane.
  - **High priority, Medium priority and Low priority** are lanes of what's
    meant to be done and isn't started: what, why, done when.
  - **Ideas** might be done, or never: a heading with its id, an
    **Added:** date and **Size:** line, and a line or two. One may have a
    **Priority:** line too: those that do come first, in that order, and the
    rest after them, newest last. They have no Serves line until they're
    promoted.
- **Every item has a priority,** how urgent it is, in a **Priority:** line:
  a number from 1, the most urgent, to 9, with its band, H for 1 to 3, M for
  4 to 6 and L for 7 to 9, as `**Priority:** H (1)`. The band is its lane, and
  the number its place there; two with the same number go by id, the older
  first. So an item is moved by changing its priority, and then its place to
  match, with the reason in the commit. An item in Now keeps its priority.
- **A priority says when, not whether an item is ready.** That's shown by its
  questions: an item with any still open lists them, numbered D1, D2 and on,
  each with a recommendation, until its change record is opened and takes them
  over.
- **Every item has an id, its year and a serial: `2026-0007`,** in its
  heading (`### 2026-0007. Title`, never a Markdown numbered list, which
  renumbers itself). The year is the year it was added, and the serial
  is four digits, from 0001, starting again each year. It's given when
  the item is added, kept as it moves between groups, and never used
  again. The last one given is `last-id`, in the front matter at the top of
  the roadmap: to allocate one, take this year, and add one to the last
  serial if its year is this year, or start at 0001 if not, and change
  `last-id` in the same commit.
- **The id names the item everywhere:** its heading; its record,
  `docs/changes/2026-0007-short-title.md`; its CHANGELOG line, which
  ends "(roadmap 2026-0007)"; commit messages; and a branch for it, such
  as `experiment/2026-0007-short-title`. Another repository's id goes
  with that repository's name, as "scalar 2026-0001". Older history's
  "roadmap 7" means 2026-0007: the projects numbered their items 1, 2, 3
  before ids had years.
- **Iain may name an item by its serial alone,** as "26" or "task 26":
  read it as this year's, 2026-0026 in 2026, in the project at hand.
  Where that could mean something else, ask before acting: no such item
  this year, an item from last year that fits better (early in a year),
  a serial that names an item in another repository being discussed, or
  a `TODO.md` task's record sharing the sequence.
- **Every item has a size,** a guess at how much work it is, as a
  T-shirt size and its story points: XS 1, S 2, M 3, L 5, given in a
  **Size:** line, as `**Size:** M (3)`. The points score how complex the
  item is, and are also a rough ceiling, in hours, on how long it should take
  Claude, not a person, leaving out time spent waiting for CI or a decision.
  Where the two disagree, weigh them and judge: time is a guide, and never the
  only one. An item bigger than L is split
  into items that aren't, each with an id of its own and a **Split
  from:** line; the item split is retired, its id named in the commit,
  as a dropped one's is.
- **An item that can't be done before another says so,** in a
  **Depends on:** line naming each id. What it depends on is at least as
  urgent, and comes before it on the page: moving an item forward moves
  those too, so a chain of them moves together, and they ship first or with
  it.
- **An item's questions are settled before work on it starts.** They're
  discussed in the chat, and kept in its record's Decisions once it has one:
  unchecked while open, and checked once settled, with the answer, the date
  and why. A **Decisions:** line under the record's status sums them up, each
  settled or open in a few words, so its state shows at a glance. An item
  moves to Now only once every decision is checked, or Iain agrees to move
  one still open to another item or task, which the record says. A decision
  that needs no work of its own is kept in the commit message that records
  it.
- **When Iain mentions an idea in passing,** offer in one line to add it
  ("add as idea 2026-0008?"), and add it in a `docs:` commit.
- **It's kept current:** an item leaves when it ships, in the commit that
  adds it to the CHANGELOG, and a change that ships, starts or drops a
  feature updates it in the same commit.
- **A test holds what a test can,** where the project has one, as
  `CheckRoadmap` in grammar's `internal/docref` does: that ids aren't used
  twice or past `last-id`, that a lane, a priority and an item's place agree,
  and that nothing comes before what it depends on.
- **It's public, on `main`,** in every release, with a PDF like the other
  documents. What's kept out of the README is kept out of it too.

Why: the CHANGELOG is the past, the README the present, and the roadmap
the future, so anyone following the project can see what's coming; and
an id that sorts and never changes can be searched for years later. Until
2026-12-29 the lanes were Next and Later. An item's group was then one
fact about when it would be done, and its place in the group another, and
neither said whether it could start.

## Change records

- **A planned change keeps a record** in `docs/changes/`, named for its
  id and the change: `2026-0007-short-title.md`. A roadmap item's record
  is opened when its questions are taken up, or when work on it starts. A
  `TODO.md` task with steps gets a record too, taking the next id after the
  roadmap's `last-id`, in the same sequence, though the task never appears
  there.
- **The plan is written in it when work starts, and isn't edited
  after.** Its **Started:** line gives the date.
- **What happened is added as the work goes:** the outcome against Done
  when, changes from the plan and why, measurements, what was tried and
  reverted, and what's left. Experiments go in it too, with what they
  showed, as they won't survive anywhere else.
- **It's finished in the commit that ships or drops the change.** Its
  status is open, in progress, shipped, unreleased, shipped in vX.Y.Z, or
  dropped; a dropped change keeps its record, saying why. The CHANGELOG
  line links it: "(roadmap 2026-0007; [record](docs/changes/….md))".
- Small fixes need none. `docs/changes/README.md` has the template, and
  a wash-up has [its own](templates/wash-up.md).

Why: the plan and its outcome sit side by side, with the decisions
that shaped it, so a reader can see what was predicted and what was
found.

## Branches, commits and releases

- **Work is committed and pushed to `develop`.** `main` is the latest
  release, protected, and moves only at a release, by a fast-forward to
  `develop`, with the tag on it. Releases come often, at the close of a
  run of work, after a wash-up. Ask Iain before tagging.
- **Branches are rebased, not merged.** An experiment branch that pays
  is rebased onto `develop` and fast-forwarded in, never merged with
  `--no-ff`: `main` refuses merge commits, so one on `develop` blocks
  the next release, as it did grammar's v0.5.6. At a release, push
  `main` before the tag, so a refused push leaves no tag behind.
- **Conventional commits** (`feat:`, `fix:`, `docs:`, `test:`, `ci:`),
  saying why as well as what. Name the paths to commit; never a bare
  `git add -A`, which takes in whatever lies about.
- **Claude commits and pushes once a change is done and checked,** and
  Iain reviews it. Commits are signed. Every commit ends with a
  `Co-Authored-By` trailer for the Claude model that worked on it,
  currently `Co-Authored-By: Claude Opus 5.6 <noreply@anthropic.com>`.
- **What changed for users goes into `CHANGELOG.md` under Unreleased in
  the same commit.** Unreleased is never blank: a release leaves
  `Nothing yet.` under it, and the first change after replaces that line.
- **A library's release says how to take it up.** Its CHANGELOG entry ends
  with `### Upgrading`: a line for each change that can affect a program,
  or `Nothing to do.`, so that silence never has to be interpreted. A
  change adds its line in its own commit. Each line has:
  - **its kind,** which opens it: **Won't compile**, **Behaves
    differently**, which nothing will tell the program's author, or
    **Slower**;
  - **what to look for** in the program's own code;
  - **what to write instead,** and how to keep the old behaviour, if there
    is a way. Run both on the old release and the new before saying so.
- **A name that's replaced is kept for a minor release at least,** marked
  `Deprecated:` with what to use instead, so that a program can take up the
  version first and change its code after.
- **Credit goes where the work was done:** keep the README's
  Acknowledgements accurate.
- Each project's `docs/MAINTAINING.md` has the release steps and the git
  and GitHub work done by hand.

## How changes are made

- **Measure, don't predict.** For a speculative performance change:
  branch from a clean tree, record baseline benchmarks, and profile
  first, because the profile's share sets a ceiling on the gain. Put the
  change behind a switch with a differential test. Keep what pays, revert
  what doesn't, and record reverted ideas and their numbers so they
  aren't retried blind.
- **Wash-ups.** When a run of work reaches a natural close, and always
  before a release, audit everything since the last tag for crashes,
  correctness, inconsistency, inefficiency and slop. Offer one when an
  iteration seems to be closing. Save the outputs first, reproduce each
  finding before reporting it, rank the findings, write a failing test
  before each fix, and show that nothing else moved. The most egregious
  findings go into the CHANGELOG, each with what it would have broken.
  Where a project has a design page, it's reread, as tests can show that
  the code follows a decision and not that it's still the right one: each
  decision still stands or is changed with Iain, and a finding that the
  page didn't foresee may be a rule it lacks.
  The wash-up also checks the roadmap and the README's account of where
  the project stands, and prunes Ideas. One with a priority is kept without
  asking. List the rest by id, and Iain keeps, promotes (id kept, Serves and
  Priority added) or drops each (deleted, its id named in the commit).
- **A wash-up closes work, and isn't a source of new work.** What it finds is
  fixed in it, however old the fault, and written up in its record, and it
  ends with the release. A finding isn't left on the roadmap, where it goes
  stale once its code moves. If one is too big to fix there, ask Iain what to
  do with it. Hunting for old faults is work for the roadmap.
- **A wash-up looks for design rot,** and keeps what it sees in its record's
  Design health: a few figures beside the last release's, such as how tangled
  the files are, how large the largest is and how many functions are long;
  which part of the code each finding was in; and anything that was hard to
  work on. It looks back over the earlier records too, as each one sees only
  its own findings.
  - **A clean-up is suggested on evidence:** the same part was at fault in two
    wash-ups running or in three overall, or a figure has worsened for two
    releases running. Otherwise it's only noted.
  - **There's one clean-up idea on the roadmap at most,** which gathers the
    evidence as it comes, and Iain decides whether and when it's done.
  - **Only the shape of the code can wait.** A fault is still fixed in the
    wash-up, as above.
- **The costly checks are made once for a release,** not for each item:
  the wash-up, the independent review, the long fuzzing, the race detector
  on every test, and the rehearsal. They look at the release as a whole,
  and a change made after them means doing some of them again.
  - **Each item is still checked as it's built:** tests first, the full
    suite, every benchmark against the last release, planted faults, and
    what it did to the design.
  - **An item that reaches deep gets a review of its own** as soon as
    it's built, as one that changes how grammar matches does, while the
    reasons behind it are fresh. The record's plan says if it will.
- **A wash-up's own fixes are reviewed before the tag,** by a session that
  didn't write them, as they come last and nothing else looks at them. It
  works in a copy, and reports without fixing. If its findings change the
  code again, that change alone is reviewed, and so on until a review
  changes nothing. The reviewer runs the code, and compares it with the last
  release. A review by reading alone is welcome beside that one, and doesn't
  replace it.
- **A change is compared with the last release,** not only with a switch
  turned off: what it gives, and the work it takes, on cases that use each
  thing the change makes an exception for. With a switch, an exception is
  the same on both sides, so the test can only pass.
- **A wash-up keeps a record,** in `docs/changes/` with the project's
  other records, taking the next id after the roadmap's `last-id`:
  `2026-0058-wash-up-since-v0.10.2.md`, from
  [the template](templates/wash-up.md), which a project finds at
  `../claude-practice/templates/wash-up.md`. Read it when a wash-up starts.
  - **It's written as the work goes:** a finding goes in with the commit
    that fixes it, and says why nothing caught it sooner. One gathered at
    the end loses the false starts, which are what it's for.
  - **A suspicion that took work to disprove goes in too,** with what was
    checked and what that did not cover. "It's fine" is worse than
    nothing, as the next reader will trust it.
  - **It's finished before the tag, and not edited after,** but for its
    status, or a line pointing to a later record that proves it wrong.
    What's found later goes in the next one. A check still failing or
    running holds up the release; it isn't noted and passed over.
  - **An outside reviewer sees the code first,** and the record after,
    or they check its reasoning instead of finding what it missed.
- **Dogfooding.** Use each library in real programs, and note where it
  fought you. Friction that blocks the work is fixed in the library's
  working copy, left uncommitted, with a task in its `TODO.md`; friction
  with a workaround becomes an idea in its roadmap. Check a fix by
  reworking the programs with their output unchanged, and leave the
  using project a task to take it up after the release.
- **A library's release is rehearsed on the programs that use it,** before
  the tag: each is built on the candidate in a scratch copy, its tests run,
  and its whole output compared with the version it's on. A program that's
  some releases behind is rehearsed too, though it isn't moved, so what
  would break it is found in the release that did it. Read what was
  skipped: a comparison that didn't run isn't a pass. A private program is
  never named in a public library's repository: it's "a program that uses
  this", and its notes stay with it.
- **A program takes up a version alone, and what's new in it after.** The
  first commit changes the version, and only the code that has to change,
  and says what moved in its output. Using something new is a commit of its
  own, so either can be undone without the other. Where several programs
  are to move, one goes first, and its commit says what it met.

Why: predictions here have been wrong more than once, and the wash-ups'
findings are the evidence that the process works. Until they had records,
the findings went when `TODO.md` did, and what had been checked and
cleared was written down nowhere. grammar's v0.11.0 is why their fixes
are reviewed: a wash-up fixed a regression for most grammars, and its
tests passed, but a second session, comparing with v0.10.2, found it was
still there for the rest. And a program that stays on an old version falls
behind quietly: the danger isn't what fails to compile, but what compiles and
gives another answer. The first rehearsal passed with its comparison skipped,
which is why the rule says to look. And grammar's wash-ups for v0.14.0 and
v0.15.0 each found old faults that were put on the roadmap ahead of a planned
clean-up, which kept it from starting. grammar also grew by nearly half from
v0.10.2 to v0.17.1, over ten wash-ups, and none of them remarked on it.
Repeats were at fault in three of those, which nobody saw until the records
were read together. And the costly checks wait for the release because a review of one item
can't see how it affects the others, and each item added after one means
another.

## Documents

- **A feature isn't done until its documentation is.** A change to what a
  project does, has measured or will do next updates its documents in the
  same commit.
- **Documents are written in Iain's voice,** as [VOICE.md](VOICE.md)
  describes, imported here so every session reads it. When Iain rewrites
  a sentence Claude drafted, the pair goes into its Before and after.

  @VOICE.md

- **Every link must resolve,** `#anchor`s included.
- **PDFs are for reading offline,** built by `scripts/readme-pdf.sh` and
  git-ignored. Iain builds them by hand when he wants them: Claude never
  builds one, after a change to a document or at a release, unless he
  asks. `TODO.md`, the CHANGELOG and change records have none: they're
  read as Markdown, and the script refuses them.

## Secrets

- **gitleaks scans the whole history:** in CI on every push, and by hand
  (`gitleaks git --redact .`) before a repository goes public, before a
  tag, and after any history rewrite, before it's pushed. GitHub's secret
  scanning and push protection are on. A leak stops the work like a
  failing test: once history is published, it can't be taken back.
- **gitleaks gets no new rules now; betterleaks, its successor, does.**
  Each repository's switch to it is a roadmap item of its own: where a
  repository has none, offer to add one.

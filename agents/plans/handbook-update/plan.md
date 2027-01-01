# handbook-update

**Rank:** 3

## Goal

The installed handbook is catalog 0.9.37. Before this
update it was 0.9.36. The tester sentences were carried
into the role files in this update. A behavior change
does not get a tester. This update does not make product
edits. It stays off the queue. The older notes stay below.

inkcut's installed handbook was catalog 0.9.36. Before that
update it was 0.9.33. A later agent reads
`agent-handbook changelog 0.9.33` and brings the code in line
with that range. This plan does not make those product edits.
It does not copy the changelog. Each correction is a
`handbook-<topic>` plan, and this file lists them. This plan
stays off the queue.

The previous update in this file was 0.9.25 to 0.9.28. That
range is done.

## Guide

[`handbook-updates.md`](../../handbook-updates.md). The range
is `agent-handbook changelog 0.9.28`. A newer entry replaces
an older one on the same rule.

## Checks

`catalog_version` in `agents/installed/.meta.toml` is
`0.9.37`. Root `AGENTS.md` names
`agents/installed/handbook.md`. That file is installed.
`agents/handbook.md` is absent. It had no `extends:`.
`agent-handbook update` did not pass `--all` or `--force`.
No file moved out of `agents/installed/`. This plan is absent
from [`../../priority.md`](../../priority.md).

## This tree

The handbook plans opened for 0.9.18 are finished
and archived. Later handbook plans use the `handbook-`
prefix.

`agents/architecture.md` is the guide. There is no
`agents/architecture/facts.md`. This update does not edit
that guide and does not open a plan to replace it.

`agents/roles/developer.md` and
`agents/roles/code-reviewer.md` keep the sentences this
repo added. They now follow the change kind in catalog
`testing.md`. A behavior change gets a tester. They do
not tell anyone to re-run the whole acceptance list.
`agents/roles/tester.md` is the new tester seed.
`agents/roles/regression.md` did not gain that duty.

`agents/roles/orchestrator.md`, `agents/issues.md`, and
`agents/plans/README.md` are project rewrites. They were
not replaced. The orchestrator still reads
`architecture.md` and every part file, and a disposable
pass there still leaves a miss open when the person sees
it. Catalog 0.9.29 closes the verified row when the same
check failed before the fix and passed after, and a later
sighting is a new row. Catalog 0.9.32 reads
`architecture/facts.md` and only the parts the task needs.
Catalog 0.9.33 puts `Accepted: YYYY-MM-DD` on a goal
block while that goal and the current behavior differ.
This repo's plan procedure does not. `agents/issues.md`
has no heading `A row with no mark`. None of that is a
product-code correction.

Living plans were compared to `agents/architecture.md`.
None of them tells the next agent to build a decision
that guide no longer wants. Open issues are none.

## Corrections

No new topic plan for 0.9.29 through 0.9.33.

- 0.9.29 is when a disposable pass closes a miss. It
  does not change product code. No living plan tells an
  agent to close a miss on a pass that never failed first.
- 0.9.30 is the `bash` tag on a shared shell example.
  The fenced shell examples in this repo already use
  `bash`. There is no `zsh` fence. No plan.
- 0.9.31 is which check follows the kind of change, and
  the tester role. The role files carry that. It does
  not change product code.
- 0.9.32 marks an open issue a change can affect, and
  scans living plans when a decision changes. Open
  issues are none. It does not change product code.
- 0.9.33 is the accepted date on a goal block, and
  comparing an unmarked row to a goal before a test.
  This guide has no goal block. Open issues are none.
  It does not change product code.

- [handbook-xdg](../handbook-xdg/plan.md) stays off the
  queue. It is the earlier state-home correction.
- [handbook-bugs-dir](../handbook-bugs-dir/plan.md) records
  the move from `plans/_bugs/` to `plans/bugs/`. The
  move is done.

## Catalog 0.9.36

The installed catalog was 0.9.36. Before that update it was
0.9.33. A later agent reads `agent-handbook changelog 0.9.33`.
A newer entry replaces an older one on the same rule. This
plan does not make product edits.

`0.9.36` replaces the 0.9.29 close. A nest pass does not
close a miss the person still sees. That sighting does not
become a new row.

The developer stops when the edit is named. The symbol
search stays in the repository. The review is the diff.
Those sentences were added to the role files. The files
were not replaced. A sentence the project added stays.

`0.9.34` and `0.9.35` are the facts seed. A rewritten
`architecture/facts.md` was left as it is. This update did
not create `agents/architecture.md`.

`plans/README.md` is rewritten, so the disposable-pass
seed was not copied over it. Where that file already
keeps a miss open when the person still sees it, that
sentence stays.

## Catalog 0.9.37

The installed catalog is 0.9.37. Before this update it was
0.9.36. A later agent reads `agent-handbook changelog 0.9.36`.
A newer entry replaces an older one on the same rule. This
plan does not make product edits.

`0.9.37` replaces the rule that a behavior change gets a
tester. The developer, while developing, runs tests to see
the baseline, to experiment, and to verify the behavior.
The reviewer, when the code looks like it might be wrong,
runs a test to confirm that problem. The reviewer does not
run the suite as a routine. The orchestrator does not assign
a tester for a behavior change. A tester is a suite run or
an acceptance run, outside that loop. A rename, a test-only
edit, and a tool bump still do not get a tester.

The tester sentences were carried into the role files in this
update: `agents/roles/developer.md`,
`agents/roles/code-reviewer.md`, `agents/roles/orchestrator.md`,
`agents/roles/tester.md`, and `agents/handbook-updates.md`.
The files were not replaced. A sentence the project added
stays. No duty to re-run the whole acceptance list was
added. That duty was not added to the regression role.
No product edit. No new topic plan. This plan stays off
the queue.

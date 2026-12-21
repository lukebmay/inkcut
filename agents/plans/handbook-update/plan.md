# handbook-update

**Rank:** 3

## Goal

The catalog installed here is 0.9.24. It was 0.9.23.
A later agent brings the code in line with
`agent-handbook changelog 0.9.23`. This plan does not
make those product edits. Each correction is a
`handbook-<topic>` plan, and this file lists them.
This plan stays off the queue.

`agents/agent-handbook.toml` was written from the ids
already installed. The declaration printed no note, so
no id was left out.

## Guide

[`handbook.md`](../../handbook.md), Handbook updates.
The procedure is [`handbook-updates.md`](../../handbook-updates.md).
The range is that changelog command. A newer entry
replaces an older one on the same rule. Do not copy
the changelog into this plan.

## Checks

`catalog_version` in `agents/installed/.meta.toml` is
`0.9.24`. `agent-handbook update` refreshed scripting
to 2.12.0. The other installed ids were already ok.
It left root `AGENTS.md`. It did not migrate a legacy
layout. Nothing moved out of `agents/installed/`.
`agents.py` was not restored. This plan is absent
from [`../../priority.md`](../../priority.md).
`local-agents` is not installed. This update did not
pass `--all`. [handbook-xdg](../handbook-xdg/plan.md)
stays absent from that queue.

## This tree

Catalog 0.9.24 changed no handbook seeds. This update
does not edit `agents/handbook.md`, the role files,
`plans/README.md`, or the architecture files.

`agents/architecture.md` still says "Opening a plan
does not write this file." `agents/acceptance.md`
still says "before or with the plan." Those files
are not the blank seed. This plan does not edit
them, and it does not open a handbook plan to edit
them.

The handbook plans opened for 0.9.18 are finished
and archived. Later handbook plans use the
`handbook-` prefix. Those archives were not moved.

## Plans read

- [_bugs](../_bugs/plan.md) does not disagree. It was
  not rewritten.
- [cut-selection](../cut-selection/plan.md) was not
  rewritten.
- [device-error](../device-error/plan.md) does not
  edit the guide. It was not rewritten. It is not a
  handbook plan.
- [cli-install-update-data](../cli-install-update-data/plan.md)
  was not rewritten. It does not keep a reserved-name
  list, reject a user label that equals a command
  word, or put a user label in a command slot. A
  dirty tree installs only. It does not copy an
  uncommitted tree onto another checkout.
- [handbook-xdg](../handbook-xdg/plan.md) is the
  earlier state-home correction. It stays off the
  queue. It was not rewritten. It still matches the
  XDG section: no install record only to hold a path,
  state resolves each run, and logs stay in the state
  home.

Archived plans were not reopened. No plan was
dropped. Nothing was taken off
[`../../priority.md`](../../priority.md).

## Corrections

No `handbook-<topic>` plan was opened. Nothing lags
the command-words rule. No plan tells an agent to
keep a reserved-name list, to reject a user label
because it equals a command word, or to put a user
label in a slot that takes a command.

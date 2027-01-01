---
title: Testing
order: 70
requires:
  - installed/security.md
---

# Testing

When to use: Adding tests, changing test strategy, or enabling an optional feature.

Rule vocabulary: **FIRM** / **GUIDELINE** / **MAY**. The words are in the project's `agents/glossary.md`.

## Goal

Catch real bugs without making change expensive. Tests serve the product.

## When to run tests (FIRM)

Run tests **after a change that can break that contract**. A green
result is evidence until the next such change. Re-running the same
passing suite “to be sure” wastes time and tokens.

| Do | Do not |
| --- | --- |
| After you change behavior, run the **lightest** tests whose contract that change can break | Re-run a pack that already passed this session with **no** relevant code/harness change |
| If a test **fails**, fix the product (or the design, in the same effort), then re-run **that** test and the blast radius | Weaken the test so today’s code goes green |
| Use a fail to **improve** the feature you just added | Soak the full tree after every green |

The kind of change, below, decides the spend. A behavior
change is not skipped because a cheaper test is green. A
rename is not a behavior change.

## What kind of change (FIRM)

Name the kind before you choose a test. Run the smallest
set that can fail if this change is wrong. Skip a test
this change cannot realistically affect. Call the work
complete only when that set passed. The full end-to-end
tree runs for a release candidate, not for an ordinary
slice.

An example in this section is one case of that kind.
It is not the whole kind.

A person who can see a difference, or a host that has to
perform that result, is a behavior change even when the
diff is a deleted name. A gesture is one example of what
the host performs.

The set is a judgment. Two developers can pick different
nearby checks and both be right. Change a strategy that
keeps missing a break you can name, or that keeps running
stories the change cannot affect.

### Local names

A rename of a function, a class, a variable, or a file,
with the same behavior. Search for the old name. Confirm
the new name is what callers use. If the name leaks
through a global, a parent, a string, or a dynamic
import, widen the search to that leak. Do not start a
desk, a nest, or an end-to-end story.

### Interface

A signature, a command, a file format, or a value another
program reads. Search as for a rename. Update a version
or a deprecation when the project already has that
practice. Then run one representative sample of the tests
that call that interface. If a sample fails, widen along
the failure. Do not open with the full suite.

### Behavior

A behavior is any result a person would notice, or any
result a host has to perform. A drag, a key, a focus
move, whether a window is shown, and a layout the shell
runs are examples. The list is not the set.

Where a run before the edit would show the old result,
run it. Run it again after. When the primary result
passes, run the nearby checks the edited code can
realistically affect. A small change plus those passes
is enough. A change that edits many places needs a
wider set, still chosen from what the code can touch.
Stop when you can no longer name a realistic break.

One example is deleting a painted name, a signal, or a
show path. A unit that only sees the name is gone does
not close that example, or any other result the host
performs. The check is what the person would do, on a
disposable host session. It is not the logged-in desk.
A gesture is one example of that check.

### Tests, tools, and the rest

A test-only edit runs the tests that edit changed. A
dependency or tool bump runs the tests that call the
surface the bump claims to change, or runs the tool
once. A lockfile move is not a suite. Deleting, moving,
or splitting a file follows the kind of thing that
moved: a local name is a search, an external path is an
interface sample, a behavior is the behavior check. A
config key rename with no new behavior is a search. A
migration that changes what a person gets is a behavior
change, and the specimen is the old data.

The developer, while developing, runs tests to see
the baseline, to experiment, and to verify the
behavior. A task line that says "no tests" does not
cancel that. "No full suite" means do not run every
story.

The reviewer, when the code looks like it might be
wrong, runs a test to confirm that problem. A named
check the note does not show passing is one reason
to suspect that. The reviewer does not run the suite
as a routine, and does not run the developer's
checks again when the note already shows them
passing.

The orchestrator does not assign a tester for a
behavior change. The developer and the reviewer
already test that slice. A tester is outside that
loop. Assign a tester for a suite run or an
acceptance run. The prompt for that run says what
should be true. It does not paste the diff.

A rename, a test-only edit, and a tool bump still
do not get a tester.

## Optional features in dev (FIRM)

When implementing/debugging an optional feature: **turn it on** in local/dev for that work. Record the enable command in the note on `task.md`. Prefer tests that force the optional path explicitly.

## Where a check lives (GUIDELINE)

| Check | When |
| --- | --- |
| Unit | A result with no host: a value, a tree, a parser. One check. Cheap. |
| User-level | A person can do the thing, on a disposable session. Any behavior the host performs. A gesture is one example. |

The rows above are examples of where a check lives. A
command sample, a playground, and a parser are the same
choice when they can see the result.

There is no integration layer. That word named no contract
between a unit and an end-to-end story, so a run became a
suite or a skip. One interface sample, the nearby behavior
checks, and one host check of the behavior cover that
middle. A gesture is one example of that host check.

Do not chase coverage numbers. Prefer one test that would have caught a real bug.

A test covers one check. Add it only when a wrong result would still pass the tests you already have. Stop when you cannot name such a mistake. Do not add a test only to feel safer.

## Lifecycle

| Phase | Stance |
| --- | --- |
| Shape still moving | Sparse checks. A unit on a stable helper. |
| Contract locked | The check the kind names. |
| Bug found | The same check, failed before the fix and passed after, when that run is cheap. |
| Release candidate | The full end-to-end tree, before a person offers the candidate to the test environment. Agents do not promote. |

## Do / don’t

**Do:** boundaries, invariants, critical paths once stable, focused regressions.  
**Don’t:** assert private call order, mirror implementation, freeze experimental APIs mid-design.

## Architecture is the test spec (FIRM)

Tests encode the **product contract** (`agents/architecture/facts.md`,
the parts under `agents/architecture/`,
`agents/acceptance.md`, user-visible behavior), not the current
implementation.

| Do | Do not |
| --- | --- |
| Change tests when **architecture / acceptance** or a **user-visible bug** changes | Rewrite a test so today’s code goes green |
| Treat code vs test disagreement as **code wrong** until architecture is explicitly changed in the same effort | “Adapt the test to the helper we just wrote” |
| E2E / acceptance: **black box** — user gesture in, observable state out | E2E whose only assert is call-order, private spies, or internals |

Unit tests **may** pin a stable helper. That does not license E2E that
mirrors the call graph. If an E2E was authored by reading production
functions rather than architecture and acceptance, it is invalid —
rewrite from the contract.

Regressions that would have caught a real user bug beat twenty
implementation-mirrors.

## E2E story tree (FIRM when the project has an E2E harness)

Organize E2E as a **tree of stories**, not a flat bag of scripts.

| Node | Role |
| --- | --- |
| **Trunk** | Few coarse stories for the main user journeys. Run one when the change can break that journey. |
| **Branch** | Finer stories under a trunk. Run when the trunk fails, or when the change is in that subsystem. |
| **Leaf** | Edges and named regressions. Run when the branch fails, or on an RC. |

- Ordinary slice: the story whose result this change can break. Not a trunk by default. Not the forest.
- A rename, a test-only edit, and a tool bump do not run a story.
- Trunk **fail** → investigate **down that tree**. Do not weaken the trunk.
- **Release candidate:** run the **full tree**. A green trunk is not an RC
  bill of health.

Name stories in **user sequence** language (open, split, close, apply).
Do not name them after internal helpers.

## In-progress features (GUIDELINE)

While a feature is **partially implemented**, its E2E stories **need not
pass**. Failures must be the **expected missing contract**, recorded on
the plan (which story, what still fails). Do not delete or weaken the
story to go green. Unrelated trunk failures are **not** “expected.”

## User-visible contract (FIRM for E2E)

E2E asserts what the user **can see or depend on in the current view**.
Work that is allowed to finish **off-screen** (background settle, hidden
surfaces, other spaces) is not a failure unless it later **shows**
wrong, blocks the visible path, or corrupts durable state the user will
meet. Do not fail a story because an invisible peer is still settling.

## Brittleness

Prefer observable outputs, stable fixtures, injected time/random, temp dirs. Avoid real clocks, important live data (see `security.md`).

## Logger contract

When the project has a logger, test that logger's contract. The logger's own page has the details.

## CI (GUIDELINE)

When CI exists, it runs the checks the change kind names. It does not run the full tree on an ordinary change.

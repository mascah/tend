# Changes to intake

The changes that change 261130-6mgx5 proposes to the requirements of
[intake](../../../../specs/intake/spec.md), as change 261130-2f9vb leaves
them. This is future work: nothing here describes the target branch until
the change is implemented and the maintained spec is reconciled.

A draft of a request is a run, as the attempts change spec defines one. Its
run folder under `TEND_STATE/runs/` takes the place of the intake folder
under `TEND_STATE/intake/`, and where an unchanged requirement says the
intake folder it means that run folder.

## MODIFIED Requirements

### Requirement: A request no proposal can come from

If the drafter commits nothing and writes why to `declined` in the draft's
run folder, then the system shall comment that reason on the request once,
as the account on GitHub, with a marker it finds the comment by again; take
the `tend` label off; end the run as declined in its record; and remove the
worktree with its branch; so a later pass leaves the request until a person
labels it again, when it is drafted afresh in a new run.

#### Scenario: A GitHub request declined

- GIVEN issue #1 labelled `tend`, and a drafter that writes "It names no
  outcome." and no document
- WHEN the owner runs `tend propose <repo>`, then runs it again
- THEN no pull request opens, the issue has one comment by the account with
  that reason, it no longer has the `tend` label, the worktree and branch
  `tend/issue-1` are gone, and the second pass drafts nothing; once the label
  is back, a third pass drafts it in a new run and opens a pull request

#### Scenario: The label removal fails

- GIVEN a declined request whose label removal failed, so the pass exited 5
- WHEN the owner runs `tend propose <repo>` again
- THEN it exits 0, the label is off, and the issue has one comment and was
  drafted once

#### Scenario: A Jira request declined

- GIVEN Jira issue SCRUM-1 labelled `tend`, and a drafter that declines it
- WHEN `tend propose` runs
- THEN SCRUM-1 has a comment starting "No proposal could be drafted from this
  request", with the reason and a line `[tend:declined <id>]`, its `tend`
  label is gone, and its run's record says it ended declined

### Requirement: Finish an interrupted handoff

When a draft's record names a pull request and the handoff is not finished,
which the system reads from GitHub and Jira and not from a mark of its own,
the next `tend propose` shall finish it before taking new requests, whatever
the cap, the request's label or its state: post the summary review if the
account has none on the head, and comment the pull request's URL on a Jira
issue once, found by that URL in its comments.

#### Scenario: The Jira comment failed

- GIVEN SCRUM-1's proposal pull request opened but the comment on SCRUM-1
  failed, so the pass exited 5, and SCRUM-1's `tend` label has since been
  removed
- WHEN the owner runs `tend propose <repo>` again
- THEN SCRUM-1 has one comment `tend opened <pr url> …`, no second pull
  request is opened, and a third pass comments nothing more

### Requirement: Drafting prompts are sent once

The system shall record the drafting and the follow-up asks in the draft's
record just before sending each, never sending either again while it is
recorded, but for a follow-up whose drafter is gone; a drafter still working
shall be waited for; if the follow-up was asked and the drafter neither
committed a draft nor wrote `declined` and is there and not working, the
system shall stop for a person on every pass until a person commits the
draft, writes `declined`, or answers the draft's decision to carry on; and if
the follow-up was asked, left neither, and the drafter is gone, the system
shall ask it once more, as the flows spec's "Any step recovers without being
prompted twice" says.

#### Scenario: The follow-up stalled

- GIVEN the follow-up was asked twice and left nothing, and the pass exited 3
- WHEN the owner runs `tend propose` again
- THEN it exits 3 without asking again, and the request's decision is open;
  once the owner answers it to carry on, the next pass asks once more and
  opens the pull request

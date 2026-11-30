# Changes to decisions

The changes that change 261130-6mgx5 proposes to the requirements of
`decisions`, a new capability: no maintained spec at 88f3c73. This is
future work: nothing here describes the target branch until the change is
implemented and the maintained spec is written.

A decision is one question a run waits on the owner for. The publishing
account is the one the publication spec names.

## ADDED Requirements

### Requirement: A run that needs the owner asks once

When a run of a repository whose origin is listed for publishing stops for
a person, the system shall open one issue on the repository as the
publishing account, titled `tend needs you on <item>` with the question,
saying what happened, where the work is (the branch, its commits since the
base and its pull request), and the two ways to answer; in a private
repository it shall also quote what the stuck agent said last, and in a
public one say where on the runner that is kept; it shall record the issue
in the run's record; and while that issue is open, a run that stops with
the same question shall open no second one.

#### Scenario: A step left nothing

- GIVEN a private repository, and an implementer asked twice that left no
  commit
- WHEN tend stops
- THEN the repository has one open issue by the account titled `tend needs
  you on <item>: …`, quoting the implementer's last words and naming the
  branch, and a further run opens no second issue

#### Scenario: A public repository

- GIVEN that stop in a public repository
- WHEN tend opens the issue
- THEN the issue quotes nothing the agent said and names
  `$TEND_STATE/agents/<name>/`

#### Scenario: An origin not listed

- GIVEN a repository whose origin is not listed in `TEND_STATE/publish`
- WHEN a run stops for a person
- THEN tend opens no issue, and `tend status` gives the question

### Requirement: The owner answers on GitHub or at the runner

When a decision's issue is closed as completed by anyone but the publishing
account, or a person runs `tend answer <repo> <item> go` at the runner, the
system shall carry the run on, asking once more a step that left nothing;
when the issue is closed as not planned, or a person runs `tend answer
<repo> <item> leave`, it shall leave the run as it is and run it again for
no one but a person; an issue the publishing account closed shall be no
answer; an answer given at the runner shall close the issue with a comment
saying so; and `tend answer` on an item with no open decision shall change
nothing, say so and exit 3. An answer shall decide nothing about what
GitHub may merge.

#### Scenario: Closed as completed

- GIVEN a decision open for an attempt whose implementer left nothing
- WHEN the owner closes the issue as completed and a pass of `tend watch`
  runs
- THEN the pass says the owner answered to carry on, and the implementer is
  asked once more

#### Scenario: Closed as not planned

- GIVEN that decision
- WHEN the owner closes the issue as not planned and a pass of `tend watch`
  runs
- THEN no agent is prompted, `tend status` says the owner left the attempt
  as it is, and later passes run nothing for it

#### Scenario: Answered at the runner

- GIVEN that decision
- WHEN a person runs `tend answer <repo> <item> go`
- THEN the issue is closed with a comment saying it was answered at the
  runner, and the next run asks the implementer once more

#### Scenario: Closed by the publishing account

- GIVEN that decision, whose issue the publishing account closes as
  completed
- WHEN a pass of `tend watch` runs
- THEN tend says it takes no answer from that account, and prompts no agent

#### Scenario: Nothing to answer

- WHEN a person runs `tend answer <repo> <item> go` for an item with no open
  decision
- THEN tend exits 3 saying no decision is open for it

### Requirement: A decision that no longer waits is closed

When a run carries on past a decision by other means, as when the result
the step lacked appears or the attempt's pull request is merged, the system
shall close the issue as the publishing account with a comment saying how
the run stands, and take that close as no answer.

#### Scenario: A person supplies the commit

- GIVEN a decision open because the implementer left no commit, after which
  a person commits on the attempt's branch
- WHEN the owner runs tend on the attempt
- THEN the head is reviewed, and the issue is closed with a comment saying
  tend carried on

## Observed current behavior

Evidence, not agreement, from tend at 88f3c73:

- `decision.go`, `tell`: a stop of a build attempt whose origin is listed
  opens an issue titled `tend needs you on <item>: …` as the publishing
  account, unless the same question's issue is open. Proposal drafts open
  none.
- `decision.go`, `question`: the body quotes the agent's last words only
  where `gh repo view` says the repository is private.
- `decision.go`, `answered`: closed as completed carries on and removes the
  record of the second ask; closed as not planned marks the attempt done;
  a close by the publishing account is ignored.
- `decision.go`, `settledDecision`: an attempt that carried on closes the
  issue with "tend carried on".
- There is no `tend answer`. The run folder's `decision` file holds the
  issue, the ask to make once more and the question.

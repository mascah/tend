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
record it in the run's record, and open no second one while that issue is
open for the same question.

#### Scenario: A step left nothing

- GIVEN a private repository, and an implementer asked twice that left no
  commit
- WHEN tend stops
- THEN the repository has one open issue by the account titled `tend needs
  you on <item>: …`, quoting the implementer's last words and naming the
  branch, and a further run opens no second issue

#### Scenario: An origin not listed

- GIVEN a repository whose origin is not listed in `TEND_STATE/publish`
- WHEN a run stops for a person
- THEN tend opens no issue, and `tend status` gives the question

### Requirement: What a decision's issue says

The system shall say in a decision's issue what happened, where the work is
(the branch, its commits since the base and its pull request) and the two
ways to answer; in a private repository it shall also quote what the stuck
agent said last, and in a public one say where on the runner that is kept.

#### Scenario: A public repository

- GIVEN that stop in a public repository
- WHEN tend opens the issue
- THEN the issue quotes nothing the agent said and names
  `$TEND_STATE/agents/<name>/`


### Requirement: The owner answers by closing the issue

When anyone but the publishing account closes a decision's issue as
completed, the system shall carry the run on, asking once more a step that
left nothing; when they close it as not planned, it shall leave the run as
it is and run it again for no one but a person; that account's own close
shall be no answer.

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

#### Scenario: Closed by the publishing account

- GIVEN that decision, whose issue the publishing account closes as
  completed
- WHEN a pass of `tend watch` runs
- THEN tend says it takes no answer from that account, and prompts no agent

### Requirement: The owner answers at the runner

When a person runs `tend answer <repo> <item> go`, or `leave`, the system
shall act as for the issue closed as completed, or as not planned, and
close the issue with a comment saying it was answered at the runner; with
no open decision for the item it shall change nothing, say so and exit 3.

#### Scenario: Answered at the runner

- GIVEN that decision
- WHEN a person runs `tend answer <repo> <item> go`
- THEN the issue is closed with a comment saying it was answered at the
  runner, and the next run asks the implementer once more

#### Scenario: Nothing to answer

- WHEN a person runs `tend answer <repo> <item> go` for an item with no open
  decision
- THEN tend exits 3 saying no decision is open for it


### Requirement: An answer authorizes nothing

The system shall take from an answer only whether a run carries on: an
answer shall decide nothing about what GitHub may merge.

#### Scenario: Carry on, and still not approved

- GIVEN a decision open on an attempt whose pull request lacks an approval
  the target requires
- WHEN the owner answers it to carry on
- THEN the run carries on, and nothing is merged until a person approves
  the pull request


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

### Requirement: Status gives open decisions first

When a person runs `tend status`, the system shall give each open decision
before anything else: for a repository, under the first heading, "Waiting
for you", with its item, question and issue; and for one work item, as
`needs-you:` with the question, the issue's URL and the two ways to answer.

#### Scenario: Decisions come first

- GIVEN an attempt and a proposal draft that each stopped with a decision
  open, and an attempt that reached a verdict
- WHEN a person runs `tend status <repo>`
- THEN the first heading is "Waiting for you", with two lines, each naming
  its item, its question and its issue, and the third attempt is not under
  it

#### Scenario: A decision is open

- GIVEN an attempt that stopped with a decision open
- WHEN a person runs `tend status <repo> <item>`
- THEN it prints `needs-you:` with the question, the issue's URL and the
  two ways to answer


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

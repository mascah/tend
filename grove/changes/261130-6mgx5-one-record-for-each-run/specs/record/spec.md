# Changes to record

The changes that change 261130-6mgx5 proposes to the requirements of
`record`, a new capability: no maintained spec at 88f3c73. This is future
work: nothing here describes the target branch until the change is
implemented and the maintained spec is written.

A run is one attempt at a piece, or one draft of a proposal from a request.
Its run folder is `TEND_STATE/runs/<run ID>/`.

## ADDED Requirements

### Requirement: One record for each run

The system shall keep, for each run, one record, `record.json` in its run
folder, written only by the tend that holds the run's lock and replaced
whole, so an interrupted write never leaves part of one; and it shall write
no other file of its own there but the flow and prompts the run began
under.

#### Scenario: What a finished attempt leaves

- GIVEN tend took a cycle to a passing verdict after one repair and
  published it
- WHEN the owner lists the run folder
- THEN it holds `record.json`, the folder `def/` and the files the agents
  wrote as results, and no file named `status`, `pr`, `worktree` or ending
  `-asked` or `-done`

#### Scenario: Killed while writing

- GIVEN tend is killed while it replaces the record
- WHEN the owner runs tend again
- THEN the record it reads is whole, as it was before or after that write


### Requirement: The record holds what tend did

The record shall hold what tend itself did: the run's ID, kind, repository
and subject; its claim; each ask of an agent with its step, agent, session,
head and times; each result it accepted with its file and SHA-256; each
outcome it followed; the pull request it opened; the decision it asked; and
how the run ended.

#### Scenario: An attempt repaired once

- GIVEN tend took a cycle to a passing verdict after one repair and
  published it
- WHEN the owner reads `record.json`
- THEN it holds the claim, two asks of the implementer and two of the
  reviewer, each verdict tend accepted with its hash, the outcomes followed
  and the pull request


### Requirement: The record stores nothing that can be asked again

The system shall store in the record nothing that Git, GitHub, Grove or an
agent's session can be asked again.

#### Scenario: What the record does not hold

- GIVEN that attempt, whose pull request a person then approves
- WHEN the owner runs tend again and reads `record.json`
- THEN it names the pull request, and holds no approval, no check's result
  and no review's text


### Requirement: The record can be rebuilt

When a run of a published attempt finds no record, the system shall rebuild
it from the attempt's branch on origin, its pull request with the
publishing account's reviews, and its claim in the ledger, and carry on,
prompting no agent for a head the pull request shows reviewed, opening no
second pull request and posting no second review.

#### Scenario: The run folder is lost

- GIVEN a published attempt whose head passed review, after which its run
  folder is deleted
- WHEN the owner runs tend on its piece again
- THEN standard error says the record was rebuilt, no agent is prompted,
  the pull request is the same one with its one review, and tend exits 0

#### Scenario: Lost before anything was published

- GIVEN an attempt in flight with commits on its branch and no pull
  request, whose run folder is deleted
- WHEN the owner runs tend on its piece again
- THEN tend carries on that claim, and the head is reviewed as a head with
  no verdict


### Requirement: A rebuilt record holds its limits as used

The system shall give a rebuilt record the flow and prompts the target then
holds as the run's own, and hold every step that has a limit as having used
it.

#### Scenario: A rebuilt record asks no further repair

- GIVEN a published attempt under a flow whose `fix` has the limit 1, whose
  run folder is deleted, and a check that then fails on its head
- WHEN the owner runs tend on its piece again
- THEN `fix` is not prompted, as for a step whose limit is used, and
  `tend status` says the record was rebuilt


### Requirement: A read that fails is tried again

If a read of GitHub, Git or Grove, or a write that can be repeated without
harm, fails, then the system shall try it again after a pause, six times in
all, the pause doubling from 15 seconds.

#### Scenario: One failed read

- GIVEN GitHub answers one lookup of the attempt's pull request with a
  server error and the next with the pull request
- WHEN tend runs the attempt
- THEN tend goes on with the pull request it found, and exits as it would
  have


### Requirement: A read that keeps failing ends the run

If such a read or write still fails after the last try, then the system
shall act on nothing, exit 5 saying what it could not read, change nothing
in the record but that, and ask no person.

#### Scenario: GitHub stays down

- GIVEN every call to GitHub fails
- WHEN tend runs a published attempt
- THEN tend exits 5 saying it could not read the pull request, opens no
  issue, and `tend status` says the run could not read GitHub and that
  running it again tries again


### Requirement: A refusal is not a failed read

If GitHub refuses a write with a reason, as a push it rejects, then the
system shall stop for a person with GitHub's reason and not try again; but
a push of the ledger that origin refuses because the branch moved shall be
decided again, as the ledger spec's "One claim wins" says.

#### Scenario: A refused push

- GIVEN the publishing account may not push to the branch
- WHEN tend publishes
- THEN tend exits 3 at once with GitHub's reason, without trying again


### Requirement: Watch runs again a run that could not read

While `tend watch` runs, the system shall run again, on its next pass, a
run that exited 5, and open no decision for it.

#### Scenario: GitHub was down

- GIVEN an attempt whose run exited 5 because GitHub could not be read
- WHEN GitHub answers again and a pass of `tend watch` runs
- THEN the pass runs the attempt again, and no decision was opened for it


### Requirement: A run keeps the flow it began under

When a run begins, the system shall keep the flow file and prompts it read
from the target in `def/` in the run folder, and every later run of that
attempt or draft shall use what `def/` holds.

#### Scenario: The target's flow changes during an attempt

- GIVEN an attempt that began under a flow whose `repair` has the limit 1,
  after which the target's flow file gives `repair` the limit 2
- WHEN the owner runs tend on the attempt, then starts an attempt at another
  change
- THEN the first asks one repair in all, and the second may ask two


### Requirement: Status decides as a run would

When a person runs `tend status <repo> <item>`, the system shall decide
what it prints as `next:` as a run would decide it, from the record and the
same reads, and act on nothing.

#### Scenario: The same answer as a run

- GIVEN a published attempt on whose head a collaborator requested changes
- WHEN a person runs `tend status <repo> <item>`, then runs tend on it
- THEN status said tend would ask the implementer for the requested
  changes, prompted no one and left the record as it was, and the run asks
  the implementer


### Requirement: A result counts only if written after its ask

The system shall count a step's result file only if it was written after
the step was asked, setting aside one it finds from before the ask.

#### Scenario: A verdict written before the reviewer was asked

- GIVEN an implementer that writes a passing `verdict-<head>.json` for its
  own head in the run folder before its turn ends
- WHEN tend goes on to `review`
- THEN that file is set aside, the reviewer is prompted, and the verdict
  published is the reviewer's


### Requirement: An accepted result is fixed

Once the system accepts a result file, it shall record the file's SHA-256
and, on a later run, use the file only while it still has that hash,
stopping for a person otherwise.

#### Scenario: A result changed after tend accepted it

- GIVEN a head whose failing verdict tend accepted, after which the file is
  replaced with a passing one
- WHEN the owner runs tend again
- THEN tend exits 3 saying the verdict is not the one it accepted, and
  publishes nothing from it


### Requirement: Status says when the target's flow has changed

Where the target's flow file or prompts differ from those a run keeps in
`def/`, `tend status` on that run shall say the target's flow has changed
since the run began.

#### Scenario: The flow changed after the run began

- GIVEN an attempt that began under a flow whose `repair` has the limit 1,
  after which the target gives it the limit 2
- WHEN a person runs `tend status <repo> <item>`
- THEN it says the target's flow has changed since the attempt began


### Requirement: A finished run says how it ended

When the system tidies a run's worktree, it shall record in the run's
record how the run ended, and `tend watch` shall make no call to GitHub for
a run so recorded.

#### Scenario: Watch stops looking at a finished run

- GIVEN an attempt whose record says it ended merged
- WHEN a pass of `tend watch` runs
- THEN it makes no call to GitHub for that attempt


## Observed current behavior

Evidence, not agreement, from tend at 88f3c73:

- `attempt.go` and `flow_run.go` keep a run's state as marker files in its
  run folder, among them `status`, `pr`, `worktree` and one file for each
  ask, and replay the flow from its first step on every run.
- The flow file and prompts are read from origin's target on every run, so
  a run under way follows a flow changed since it began (flows spec, "The
  flow is read from the target branch").
- A result file is taken whenever it is there and valid; nothing records
  what tend accepted (flows spec, "A step prompts once and its result is
  checked").
- `publication.go`, `retry`: a failed call to GitHub is tried again, and a
  call that keeps failing stops for a person with exit 3.

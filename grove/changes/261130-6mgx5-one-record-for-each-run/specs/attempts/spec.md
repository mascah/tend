# Changes to attempts

The changes that change 261130-6mgx5 proposes to the requirements of
[attempts](../../../../specs/attempts/spec.md), as changes 261130-2f9vb and
261130-m5r67 leave them. This is future work: nothing here describes the
target branch until the change is implemented and the maintained spec is
reconciled.

A run is one build attempt or one proposal draft of one request. Its run
folder is `TEND_STATE/runs/<run ID>/`, and its record is `record.json`
there.

## ADDED Requirements

### Requirement: One record for each run

The system shall keep, for each run, one record in its run folder, written
only by the tend that holds the run's lock and replaced whole, so an
interrupted write never leaves part of one. The record shall hold what tend
itself did and nothing else: the run's ID, kind, repository and subject; its
claim; each ask of an agent with its step, agent, session, head and when it
was sent and ended; each result tend accepted with its ask, file and
SHA-256; each outcome it followed; the pull request it opened; the decision
it asked; and how the run ended. It shall store nothing that Git, GitHub,
Grove or an agent's session can be asked again, and shall write no other
file of its own in the run folder but the flow and prompts the run began
under.

#### Scenario: What a finished attempt leaves

- GIVEN tend took a cycle to a passing verdict after one repair and
  published it
- WHEN the owner lists the run folder
- THEN it holds `record.json`, the folder `def/` and the files the agents
  wrote as results, and no file named `status`, `pr`, `worktree` or ending
  `-asked` or `-done`

#### Scenario: What the record does not hold

- GIVEN that attempt, whose pull request a person then approves
- WHEN the owner runs tend again and reads `record.json`
- THEN it names the pull request, and holds no approval, no check's result
  and no review's text

#### Scenario: Killed while writing

- GIVEN tend is killed while it replaces the record
- WHEN the owner runs tend again
- THEN the record it reads is whole, as it was before or after that write

### Requirement: The record can be rebuilt

When a run of a published attempt finds no record, the system shall rebuild
it from the attempt's branch on origin, its pull request with the reviews
the publishing account posted, and its claim in the ledger, and carry on
from there; it shall prompt no agent for a head the pull request shows
reviewed, open no second pull request and post no second review; and the
rebuilt record shall take the flow and prompts the target then holds as
the run's own and hold every step that has a limit as having used it.

#### Scenario: The run folder is lost

- GIVEN a published attempt whose head passed review, after which its run
  folder is deleted
- WHEN the owner runs tend on its piece again
- THEN standard error says the record was rebuilt, no agent is prompted,
  the pull request is the same one with its one review, and tend exits 0

#### Scenario: A rebuilt record asks no further repair

- GIVEN a published attempt under a flow whose `fix` has the limit 1, whose
  run folder is deleted, and a check that then fails on its head
- WHEN the owner runs tend on its piece again
- THEN `fix` is not prompted, as for a step whose limit is used, and
  `tend status` says the record was rebuilt

#### Scenario: Lost before anything was published

- GIVEN an attempt in flight with commits on its branch and no pull
  request, whose run folder is deleted
- WHEN the owner runs tend on its piece again
- THEN tend carries on that claim, and the head is reviewed as a head with
  no verdict

### Requirement: A read that fails is tried again

If a read of GitHub, Git or Grove, or a write that can be repeated without
harm, fails, then the system shall try it again after a pause, six times in
all, the pause doubling from 15 seconds; and if it still fails, the system
shall act on nothing, exit 5 saying what it could not read, change nothing
in the record but that, and ask no person. A write GitHub refuses with a
reason, as a push it rejects, is not such a failure and stops for a person
with GitHub's reason; but a push of the ledger that origin refuses because
the branch moved is read and decided again, as "The claim ledger" says.

#### Scenario: One failed read

- GIVEN GitHub answers one lookup of the attempt's pull request with a
  server error and the next with the pull request
- WHEN tend runs the attempt
- THEN tend goes on with the pull request it found, and exits as it would
  have

#### Scenario: GitHub stays down

- GIVEN every call to GitHub fails
- WHEN tend runs a published attempt
- THEN tend exits 5 saying it could not read the pull request, opens no
  issue, and `tend status` says the run could not read GitHub and that
  running it again tries again

#### Scenario: A refused push

- GIVEN the publishing account may not push to the branch
- WHEN tend publishes
- THEN tend exits 3 at once with GitHub's reason, without trying again

## MODIFIED Requirements

### Requirement: Exit statuses

When an attempt ends, the system shall exit 0 once the head is reviewed,
whatever the verdict's conclusion, printing the verdict JSON on standard
output and notifying that the branch or pull request is ready; exit 3 when a
person is needed, saying why on standard error, recording it in the run's
record and asking as the decisions spec says; exit 4 when another tend holds
the work item's lock; exit 5 when it could not read what it needs, as "A
read that fails is tried again" says; and exit 2 with `usage: tend <repo>
<id>` when no repository or work item is given.

#### Scenario: A cycle reaches a verdict

- GIVEN a repository with origin and cycle `261114-k0000` approved and planned
- WHEN the owner runs `tend <repo> 261114-k0000` and the reviewer passes the
  head
- THEN tend exits 0 and standard output is the verdict, whose `conclusion` is
  `success`

#### Scenario: The reviewer leaves no valid verdict

- GIVEN a reviewer that writes a verdict with no `conclusion`
- WHEN the owner runs tend on the cycle
- THEN tend exits 3, saying the reviewer settled without a valid verdict

#### Scenario: No work item named

- WHEN the owner runs `tend <repo>`
- THEN tend prints `usage: tend <repo> <id>` and exits 2

#### Scenario: An issue named

- WHEN the owner runs `tend <repo> issue-7`
- THEN tend exits 3 saying it builds Grove cycles and changes only, and to
  label the issue `tend` for a proposal

### Requirement: Run files stay out of the candidate

The system shall keep a run's own files in its run folder under TEND_STATE,
resolving a relative TEND_STATE from where tend starts, and never in the
candidate, so the candidate stays clean with no Git excludes.

#### Scenario: No excludes

- GIVEN a repository with no Git excludes
- WHEN tend takes a cycle to a verdict
- THEN `git status --porcelain` in the candidate prints nothing and the
  verdict is under `TEND_STATE/runs/`

#### Scenario: A relative TEND_STATE

- WHEN the owner runs tend with `TEND_STATE=rel`
- THEN it reaches a verdict and the candidate stays clean

### Requirement: New work starts from origin's target

When tend claims a new attempt, the system shall start its worktree from
`origin/<target>` after fetching the target from origin, or from the local
target when the repository has no origin, where the target is the branch
Grove names, and shall show the reviewer the diff from that same base; and
if the fetch fails it shall exit as "A read that fails is tried again" says.
A worktree made again for an attempt in flight starts as "Carry on the
attempt or claim the cycle" says.

#### Scenario: The local target is behind

- GIVEN someone else pushed a commit to origin's `main` that the local `main`
  lacks
- WHEN the owner runs tend on the cycle
- THEN the attempt's branch contains that commit, and tend exits 0

#### Scenario: A project targeting trunk

- GIVEN a repository without origin whose `grove.yaml` names target `trunk`
- WHEN the owner runs tend on the cycle
- THEN the worktree is created with base `trunk`, and the reviewer is told
  the change is `git diff trunk...HEAD`

## REMOVED Requirements

### Requirement: The attempt's status

The `status` file is one of the marker files the record replaces. What a
run last did and what it waits for is read from the record and from what
tend observes, as the watch-and-status change spec's "Status of one work
item" says.

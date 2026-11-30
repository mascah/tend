# Changes to attempts

The changes that change 261130-6mgx5 proposes to the requirements of
[attempts](../../../../specs/attempts/spec.md), as changes 261130-2f9vb and
261130-m5r67 leave them. This is future work: nothing here describes the
target branch until the change is implemented and the maintained spec is
reconciled.

A run is one build attempt or one proposal draft of one request. Its run
folder is `TEND_STATE/runs/<run ID>/`, and its record is `record.json`
there.

## MODIFIED Requirements

### Requirement: Exit statuses

When an attempt ends, the system shall exit 0 once the head is reviewed,
whatever the verdict's conclusion, printing the verdict JSON on standard
output and notifying that the branch or pull request is ready; exit 3 when
a person is needed, saying why on standard error and asking the owner; exit
4 when another tend holds the work item's lock; exit 5 when a read kept
failing; and exit 2 with `usage: tend <repo> <id>` when no repository or
work item is given.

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
Grove names, and shall show the reviewer the diff from that base; and if
the fetch fails it shall exit 5, as the record spec says.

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

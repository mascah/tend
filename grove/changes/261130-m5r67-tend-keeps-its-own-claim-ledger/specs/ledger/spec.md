# Changes to ledger

The changes that change 261130-m5r67 proposes to the requirements of
`ledger`, a new capability: no maintained spec at 88f3c73. This is future
work: nothing here describes the target branch until the change is
implemented and the maintained spec is written.

A piece is a Grove cycle not done, or an approved change that no cycle not
done lists. The ledger is the branch `tend/runs`. An attempt is in flight
while the ledger holds its claim and no release that names it.

## ADDED Requirements

### Requirement: The claim ledger

The system shall keep a repository's claims as records on the branch
`tend/runs` of origin, or of the repository where it has no origin: a claim
record giving the attempt's ID, the piece, its changes, the target commit
the claim read, the host and the time, and a release record giving the
attempt's ID and why it ended.

#### Scenario: Without origin
- GIVEN a repository with no remote
- WHEN tend claims a cycle
- THEN the repository's own `tend/runs` holds the claim

### Requirement: One claim wins

The system shall add a record to the ledger with a push that origin accepts
only while the branch is as tend read it, and when that push is refused it
shall read the branch again and decide again; and it shall read and write
nothing on `grove/runs`.

#### Scenario: Two runners claim the same change
- GIVEN two clones of a repository with one origin, and approved change A
  in no cycle
- WHEN `tend <repo> <A's ID>` runs in both at once
- THEN the ledger holds one claim for A, one tend builds it, and the other
  exits 3 saying A is in flight in that attempt

#### Scenario: A claim Grove made
- GIVEN a change that `grove claim` recorded on `grove/runs`, which
  `tend/runs` does not name
- WHEN the owner runs tend on the change
- THEN tend claims it, and `grove/runs` is as it was

### Requirement: A claim is recorded before anything it leads to

When it claims a piece, the system shall choose the attempt's ID and record
it with the piece in the attempt's run folder before it pushes the claim,
and make the attempt's worktree only once the ledger holds the claim, on
the branch `grove/<attempt ID>` from the claim's commit, so that a rerun
after a kill claims no second time.

#### Scenario: Killed after the claim
- GIVEN tend was killed after its claim reached the ledger and before it
  made a worktree
- WHEN the owner runs tend on the piece again
- THEN standard error says `carrying on attempt <id>`, the ledger holds one
  claim for the piece, a worktree is made on `grove/<id>`, and the piece is
  built

#### Scenario: Killed before the claim
- GIVEN tend was killed after it recorded the attempt's ID and before its
  claim reached the ledger
- WHEN the owner runs tend on the piece again
- THEN it claims with that ID, and the ledger holds one claim for the piece

#### Scenario: Killed between the claim and the worktree

- GIVEN a tend that was killed after its claim reached the ledger and
  before it made a worktree
- WHEN a pass of `tend watch <repo>` runs
- THEN it runs the attempt again, which carries on that claim

### Requirement: A piece is claimed only when Grove holds it ready

The system shall claim a piece only if, at a commit of the target it
fetched after it read the ledger, Grove gives it as approved and waiting on
nothing and, for a cycle, as planned against changes that have not moved
since.

#### Scenario: A change that waits
- GIVEN approved changes A and B that no cycle lists, B with `depends_on:
  [A]`, and A not archived
- WHEN the owner runs `tend <repo> <B's ID>`
- THEN tend exits 3 saying B waits on A, and the ledger holds no claim for
  B

#### Scenario: A member of a cycle
- GIVEN cycle K, not done, lists approved change A
- WHEN the owner runs `tend <repo> <A's ID>`
- THEN tend exits 3 saying A is in cycle K

#### Scenario: The piece landed while tend was starting
- GIVEN change A's attempt, whose pull request GitHub merges, and which
  another tend releases, after this tend last fetched the target
- WHEN this tend runs on A
- THEN it reads the ledger, fetches the target after that, finds A
  archived there, and claims nothing

### Requirement: A piece that overlaps one in flight is not claimed

The system shall claim no piece that an attempt in flight names, or one of
whose changes names a file, or holds a change spec for a capability, that a
change of an attempt in flight also does, reading each such attempt's
changes at its own claim commit.

#### Scenario: A shared file
- GIVEN change A in flight, whose task names `a.txt`, and approved change
  B, in no cycle, whose task names `a.txt`
- WHEN the owner runs `tend <repo> <B's ID>`
- THEN tend exits 3 saying B shares `a.txt` with A, in flight in its
  attempt

#### Scenario: A shared capability
- GIVEN change A in flight with a change spec for `intake`, and approved
  change B with a change spec for `intake`, naming no file A names
- WHEN the owner runs `tend <repo> <B's ID>`
- THEN tend exits 3 saying B shares the capability `intake` with A

#### Scenario: The plan of a change in flight is amended on the target
- GIVEN change A claimed while its task named `a.txt`, after which the
  target's copy of A's tasks names `b.txt` instead, and approved changes B,
  naming `a.txt`, and C, naming `b.txt`
- WHEN the owner runs tend on B, then on C
- THEN B is refused as sharing `a.txt` with A, and C is claimed

### Requirement: A refused claim says why

If a piece may not be claimed, then the system shall refuse with one
sentence giving the first reason that fails, readiness before what is in
flight, and what the piece waits on.

#### Scenario: Two reasons

- GIVEN approved change B, which waits on A, not archived, and names
  `c.txt`, as change C in flight does
- WHEN the owner runs `tend <repo> <B's ID>`
- THEN tend exits 3 saying B waits on A

### Requirement: An attempt that ends is released

When the system finds, as it tidies on any run or pass of `tend watch`, an
attempt in flight, whichever runner claimed it, whose pull request, the one
from `grove/<attempt ID>`, is merged or closed, or whose changes the target
holds archived, it shall add one release record naming the attempt and why
it ended, tidying only its own worktrees.

#### Scenario: Merged
- GIVEN an attempt whose pull request is merged
- WHEN the owner runs tend on any piece of that repository
- THEN the ledger holds a release naming that attempt as merged, once
  however many runs follow

#### Scenario: Merged while its runner was away
- GIVEN an attempt another host claimed, whose pull request is merged, and
  approved change B that shares `a.txt` with its change
- WHEN the owner runs `tend <repo> <B's ID>` on this runner
- THEN the ledger holds a release naming that attempt as merged, B is
  claimed, and this runner removed no worktree for the other's attempt

### Requirement: A person releases an attempt

When a person runs `tend release <repo> <attempt ID>`, the system shall
record the attempt as released by a person and exit 0; it shall refuse,
changing nothing and exiting 3, an ID with no claim in flight, an attempt
whose pull request is open, and one of this runner's that a tend or agent
is working on.

#### Scenario: Released by a person
- GIVEN an attempt that stopped for a person, with no pull request
- WHEN a person runs `tend release <repo> <attempt ID>`
- THEN the ledger holds a release naming it as released by a person, tend
  exits 0, and a run on its piece claims a new attempt

#### Scenario: Released with its pull request open
- GIVEN a published attempt whose pull request is open
- WHEN a person runs `tend release <repo> <attempt ID>`
- THEN tend exits 3 saying that closing the pull request releases the
  attempt, and the ledger is as it was

#### Scenario: Released under a running tend
- GIVEN an attempt whose tend is waiting for its implementer
- WHEN a person runs `tend release <repo> <attempt ID>`
- THEN tend exits 3 saying a tend is on the attempt, and the ledger is as
  it was

#### Scenario: An unknown attempt
- WHEN a person runs `tend release <repo> 261130-zzzzz`, which the ledger
  does not hold in flight
- THEN tend exits 3 saying no attempt in flight has that ID, and the ledger
  is as it was

### Requirement: A released attempt reserves nothing

The system shall hold an attempt in flight until the ledger holds its
release, an attempt that stopped for a person included; a released attempt
shall reserve nothing and never be carried on, and a later run on its piece
shall claim a new attempt.

#### Scenario: An attempt that waits for a person
- GIVEN an attempt whose `status` says `needs-you`
- WHEN a pass of `tend watch` runs
- THEN the ledger holds no release for it, and its piece is not claimed
  again

#### Scenario: An attempt released since

- GIVEN an attempt left with `status` saying `working`, which a person
  released with `tend release` and whose change was claimed again
- WHEN a pass of `tend watch <repo>` runs
- THEN it runs nothing for the earlier attempt

### Requirement: A released attempt publishes nothing more

Before it publishes a head or asks GitHub to merge, the system shall read
the ledger, and if the attempt it is running was released it shall publish
nothing, say that it was released, and stop for a person.

#### Scenario: Released from another runner

- GIVEN an attempt this runner's tend is building, with no pull request,
  which a person releases from another runner, where a new attempt at its
  piece is then claimed
- WHEN the implementer's turn ends on this runner
- THEN tend pushes no branch and opens no pull request, and exits 3 saying
  its attempt was released


### Requirement: Watch starts again nothing a person closed

While `tend watch` runs, the system shall start by itself no piece whose
newest attempt was released as closed or by a person; only a person running
tend on that piece starts it again.

#### Scenario: A pull request closed unmerged
- GIVEN a flow file that sets the count, change A's attempt published,
  whose pull request a person closes, and approved change B that shares
  `a.txt` with A
- WHEN a pass of `tend watch` runs, then another
- THEN the first releases A's attempt as closed and removes its worktree,
  and the second starts B and does not start A again; and `tend <repo> <A's
  ID>`, run by a person, claims a new attempt

### Requirement: tend names the commit Grove reads

The system shall name to Grove the commit it reads: the target's commit as
fetched from origin, to decide what may be claimed and whether a piece is
done; and an attempt's claim commit, in its own reads of that attempt's
changes and for each agent it starts in the attempt.

#### Scenario: An attempt builds what it claimed
- GIVEN change A claimed while its task named `a.txt`, after which the
  target's copy of A's tasks names `b.txt` instead
- WHEN tend carries on A's attempt and prompts its implementer
- THEN the implementer's session reads Grove at the claim's commit, where
  A's task names `a.txt`

#### Scenario: Newly approved work while the local target is behind
- GIVEN a repository whose local `main` is behind origin's and whose
  checkout has uncommitted changes, and a change approved on origin's
  `main` since
- WHEN a pass of `tend watch` runs in a repository whose flow file sets the
  count
- THEN the change is started

### Requirement: tend moves no branch it did not make

The system shall never move, fast-forward, check out or reset the
repository's local target, or any branch or worktree it did not make.

#### Scenario: The owner's uncommitted edit on the target
- GIVEN the owner's checkout on `main` with an uncommitted edit to `a.txt`,
  and a commit on origin's `main` that the checkout lacks
- WHEN tend claims a cycle from that repository
- THEN `git status --porcelain` in the owner's checkout prints what it
  printed before, and the local `main` is at the commit it was at

#### Scenario: A cycle marked unattended on GitHub

- GIVEN a cycle marked `unattended` on origin's target, which the repository's
  local target does not yet hold
- WHEN a pass of `tend watch <repo>` runs
- THEN the cycle is started, and the local target is at the commit it was at

### Requirement: A lost worktree is made again from the attempt's branch

When it carries on an attempt whose worktree is gone, the system shall make
the worktree again on the attempt's local branch as it is where the
repository still holds it, else from origin's copy of the branch, else from
the claim's commit.

#### Scenario: The worktree is gone and its branch is not

- GIVEN an attempt whose local branch holds a commit not yet pushed, and
  whose worktree's folder was deleted
- WHEN the owner runs tend on the cycle again
- THEN the worktree made again has that commit as its head

## Observed current behavior

Evidence, not agreement, from tend at 88f3c73:

- `attempt.go`: tend claims by running `grove claim <id>` in a worktree
  made on a temporary `tend-HHMMSS-<pid>` branch, and reads attempts from
  `grove changes --json`, which reads the branch `grove/runs`.
- `main.go`, `syncTarget`: before each run tend fast-forwards the
  repository's local target to origin's, because Grove reads the local
  target; it leaves it where the target is checked out with uncommitted
  changes.
- Nothing releases a claim: an attempt is in flight until the target holds
  its changes archived.

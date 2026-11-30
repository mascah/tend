# Changes to attempts

The changes that change 261130-m5r67 proposes to the requirements of
[attempts](../../../../specs/attempts/spec.md). This is future work:
nothing here describes the target branch until the change is implemented
and the maintained spec is reconciled.

A piece is a Grove cycle not done, or an approved change that no cycle not
done lists. The ledger is the branch `tend/runs`. An attempt is in flight
while the ledger holds its claim and no release that names it.

## ADDED Requirements

### Requirement: The claim ledger

The system shall keep a repository's claims as records on the branch
`tend/runs` of origin, or of the repository where it has no origin: a claim
record giving the attempt's ID, the piece, its changes, the commit of the
target the claim read, the host and the time; and a release record giving
the attempt's ID and why it ended. It shall add a record with a push that
origin accepts only while the branch is as tend read it, and when that push
is refused it shall read the branch again and decide again; and it shall
read and write nothing on `grove/runs`.

#### Scenario: Two runners claim the same change

- GIVEN two clones of a repository with one origin, and approved change A
  in no cycle
- WHEN `tend <repo> <A's ID>` runs in both at once
- THEN the ledger holds one claim for A, one tend builds it, and the other
  exits 3 saying A is in flight in that attempt

#### Scenario: Without origin

- GIVEN a repository with no remote
- WHEN tend claims a cycle
- THEN the repository's own `tend/runs` holds the claim

#### Scenario: A claim Grove made

- GIVEN a change that `grove claim` recorded on `grove/runs`, which
  `tend/runs` does not name
- WHEN the owner runs tend on the change
- THEN tend claims it, and `grove/runs` is as it was

### Requirement: A claim is recorded before anything it leads to

When it claims a piece, the system shall choose the attempt's ID and record
it with the piece in the attempt's run folder before it pushes the claim,
and shall make the attempt's worktree only once the ledger holds the claim,
on the branch `grove/<attempt ID>` started from the claim's commit; so that
a rerun after a kill at any point finds no claim or its own, and claims no
second time.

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

### Requirement: What may be claimed

The system shall claim a piece only if, at a commit of the target it
fetched after it read the ledger, Grove gives it as approved and waiting on
nothing, and for a cycle
as planned against changes that have not moved since; no attempt in flight
names the piece or one of its changes; and none of its changes names a
file, or holds a change spec for a capability, that a change of an attempt
in flight also does, reading each such attempt's changes at that attempt's
own claim commit. Otherwise it shall refuse, with one sentence giving the
first of these that fails and what it waits on.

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

#### Scenario: The piece landed while tend was starting

- GIVEN change A's attempt, whose pull request GitHub merges, and which
  another tend releases, after this tend last fetched the target
- WHEN this tend runs on A
- THEN it reads the ledger, fetches the target after that, finds A
  archived there, and claims nothing

#### Scenario: The plan of a change in flight is amended on the target

- GIVEN change A claimed while its task named `a.txt`, after which the
  target's copy of A's tasks names `b.txt` instead, and approved changes B,
  naming `a.txt`, and C, naming `b.txt`
- WHEN the owner runs tend on B, then on C
- THEN B is refused as sharing `a.txt` with A, and C is claimed

### Requirement: An attempt that ends is released

When the system finds, on any run or pass of `tend watch` as it tidies, an
attempt in flight, whichever runner claimed it, whose pull request, the one
from its branch `grove/<attempt ID>`, is merged or closed or whose changes
the target holds archived, or when a person runs `tend release <repo>
<attempt ID>`, it shall add one release record naming the attempt and why
it ended, tidying only worktrees of its own; `tend release` shall refuse,
changing nothing and exiting 3, an attempt whose pull request is open,
saying that closing it releases the attempt, and one of this runner's that
a tend holds the lock of or whose agent is working; an attempt that stopped
for a person shall stay in flight; a released attempt shall reserve nothing
and never be carried on, a later run on its piece claiming a new attempt;
`tend watch` shall start by itself no piece whose newest attempt was
released as closed or by a person, which only a person running tend on that
piece starts again; and `tend release` on an ID the ledger holds no claim
in flight for shall change nothing, say so and exit 3.

#### Scenario: A pull request closed unmerged

- GIVEN a flow file that sets the count, change A's attempt published,
  whose pull request a person closes, and approved change B that shares
  `a.txt` with A
- WHEN a pass of `tend watch` runs, then another
- THEN the first releases A's attempt as closed and removes its worktree,
  and the second starts B and does not start A again; and `tend <repo> <A's
  ID>`, run by a person, claims a new attempt

#### Scenario: Merged

- GIVEN an attempt whose pull request is merged
- WHEN the owner runs tend on any piece of that repository
- THEN the ledger holds a release naming that attempt as merged, once
  however many runs follow

#### Scenario: Released by a person

- GIVEN an attempt that stopped for a person, with no pull request
- WHEN a person runs `tend release <repo> <attempt ID>`
- THEN the ledger holds a release naming it as released by a person, tend
  exits 0, and a run on its piece claims a new attempt

#### Scenario: Merged while its runner was away

- GIVEN an attempt another host claimed, whose pull request is merged, and
  approved change B that shares `a.txt` with its change
- WHEN the owner runs `tend <repo> <B's ID>` on this runner
- THEN the ledger holds a release naming that attempt as merged, B is
  claimed, and this runner removed no worktree for the other's attempt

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

#### Scenario: An attempt that waits for a person

- GIVEN an attempt whose `status` says `needs-you`
- WHEN a pass of `tend watch` runs
- THEN the ledger holds no release for it, and its piece is not claimed
  again

#### Scenario: An unknown attempt

- WHEN a person runs `tend release <repo> 261130-zzzzz`, which the ledger
  does not hold in flight
- THEN tend exits 3 saying no attempt in flight has that ID, and the ledger
  is as it was

### Requirement: tend reads Grove at a commit and moves no branch it did not make

The system shall read what Grove holds at the commit of the target it
fetched from origin, naming that commit to Grove, to decide what may be
claimed and whether a piece is done; for an attempt in flight it shall name
the attempt's claim commit, in its own reads of the attempt's changes and
to each agent it starts in the attempt; and it shall never move,
fast-forward, check out or reset the repository's local target, or any
branch or worktree it did not make.

#### Scenario: An attempt builds what it claimed

- GIVEN change A claimed while its task named `a.txt`, after which the
  target's copy of A's tasks names `b.txt` instead
- WHEN tend carries on A's attempt and prompts its implementer
- THEN the implementer's session reads Grove at the claim's commit, where
  A's task names `a.txt`

#### Scenario: The owner's uncommitted edit on the target

- GIVEN the owner's checkout on `main` with an uncommitted edit to `a.txt`,
  and a commit on origin's `main` that the checkout lacks
- WHEN tend claims a cycle from that repository
- THEN `git status --porcelain` in the owner's checkout prints what it
  printed before, and the local `main` is at the commit it was at

#### Scenario: Newly approved work while the local target is behind

- GIVEN a repository whose local `main` is behind origin's and whose
  checkout has uncommitted changes, and a change approved on origin's
  `main` since
- WHEN a pass of `tend watch` runs in a repository whose flow file sets the
  count
- THEN the change is started

## MODIFIED Requirements

### Requirement: Attempts set up one at a time

While one tend fetches the target, tidies finished worktrees, claims and
makes its worktree, the system shall have any other tend using that
TEND_STATE wait before doing the same, so that tends started together each
end with a worktree, a branch and a claim of their own; a tend shall record
its worktree in its run folder, and an intake pass a request's worktree in
its intake folder, before it lets the next go; and a tend shall wait for one
that is setting up before it checks what "Work stays on the attempt's branch"
says.

#### Scenario: Two started together

- GIVEN approved changes A and B in no cycle that share no planned file
- WHEN the owner starts `tend <repo> <A's ID>` and `tend <repo> <B's ID>` in
  the same second
- THEN the ledger holds one claim for each, each attempt has its own
  worktree, both reach a verdict, and the repository has no `tend-*` branch

#### Scenario: A turn ends while another attempt sets up

- GIVEN a tend on cycle K whose implementer's turn ends while a tend on
  change C has claimed and is still making its worktree
- WHEN K's tend checks the repository
- THEN it waits for C's tend to finish setting up, K's head is reviewed, and
  tend does not stop for C's worktree or branch

### Requirement: A refused claim leaves nothing behind

If a piece has no attempt to carry on and "What may be claimed" refuses it,
then the system shall stop for a person with that sentence, and leave no
claim in the ledger and no worktree or branch it made for the claim.

#### Scenario: A piece that overlaps one in flight

- GIVEN change A is in flight and names `a.txt`, and approved change B, in no
  cycle, names `a.txt`
- WHEN the owner runs `tend <repo> <B's ID>`
- THEN tend exits 3, standard error says B shares `a.txt` with A, the ledger
  holds no claim for B, and the repository has the worktrees and branches it
  had before

### Requirement: Carry on the attempt or claim the cycle

When tend runs on a Grove cycle, the system shall carry on the attempt in
flight for the cycle that this runner's run folders hold, making its
worktree again if it is gone, on the attempt's local branch as it is where
the repository still holds it, else from origin's copy of the branch, else
from the claim's commit; and otherwise claim the
cycle as "A claim is recorded before anything it leads to" says, stopping
for a person if the claim is refused; with or without origin. It shall run
no `grove claim` and make no temporary branch.

#### Scenario: A rerun after a stop

- GIVEN a repository with origin where tend claimed the cycle and then stopped
  because the implementer's prompt failed
- WHEN the owner runs tend on the cycle again
- THEN standard error says `carrying on attempt <id>`, the ledger holds one
  claim for the cycle, and tend exits 0

#### Scenario: Without origin

- GIVEN a repository with no remote, where tend claimed the cycle and stopped
- WHEN the owner runs tend on the cycle again
- THEN it carries on the same attempt and exits 0

#### Scenario: The worktree is gone and its branch is not

- GIVEN an attempt whose local branch holds a commit not yet pushed, and
  whose worktree's folder was deleted
- WHEN the owner runs tend on the cycle again
- THEN the worktree made again has that commit as its head

#### Scenario: No temporary branch

- WHEN tend claims a cycle
- THEN the repository's only new branch is `grove/<attempt ID>`

#### Scenario: In flight on another runner

- GIVEN a cycle whose attempt in flight another host claimed
- WHEN the owner runs tend on the cycle
- THEN tend exits 3 saying the cycle is in flight in that attempt on that
  host, and claims nothing

### Requirement: A change in no cycle is a work item

When tend runs on the ID of an approved change that no cycle not done lists,
the system shall take it through one attempt as it takes a cycle of that one
change: carrying on its attempt in flight that this runner holds, and
otherwise claiming it in the ledger, stopping for a person with tend's own
sentence if the claim is refused; prompting the implementer with
`/grove-implement --runner <change-id>`; and holding the candidate finished
once the change is under `<root>/changes/archive/` on the branch. What the
specs say of a Grove cycle and its attempt shall hold for such a change and
its attempt, a change archived on the target counting as a cycle done.

#### Scenario: A change claimed by name

- GIVEN a repository with origin and approved change `261016-c0001`, which no
  cycle lists and which waits on nothing
- WHEN the owner runs `tend <repo> 261016-c0001` and the reviewer passes the
  head
- THEN the ledger holds one claim, naming `261016-c0001` alone and no cycle,
  the implementer was prompted `/grove-implement --runner 261016-c0001`, and
  tend exits 0 printing a verdict whose `conclusion` is `success`

#### Scenario: A rerun after a stop

- GIVEN tend claimed `261016-c0001` and then stopped because the
  implementer's prompt failed
- WHEN the owner runs `tend <repo> 261016-c0001` again
- THEN standard error says `carrying on attempt <id>`, the ledger holds one
  claim for the change, and tend exits 0

#### Scenario: Its status

- GIVEN tend took `261016-c0001` to a verdict
- WHEN a person runs `tend status <repo> 261016-c0001`
- THEN it prints `attempt <id> of 261016-c0001: <branch> in <checkout>` and
  the attempt's recorded status

#### Scenario: Its pull request

- GIVEN `TEND_STATE/publish` lists the origin
- WHEN tend publishes the reviewed head of `261016-c0001`
- THEN one pull request is opened onto the target, and its description ends
  `Grove: 261016-c0001`

#### Scenario: The change landed some other way

- GIVEN an attempt at `261016-c0001` with no pull request and no commits,
  after which the target holds the change archived
- WHEN `tend propose` runs
- THEN the attempt's worktree and local branch are removed, and the ledger
  holds a release naming the attempt

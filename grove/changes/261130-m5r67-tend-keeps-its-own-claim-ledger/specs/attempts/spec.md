# Changes to attempts

The changes that change 261130-m5r67 proposes to the requirements of
[attempts](../../../../specs/attempts/spec.md). This is future work:
nothing here describes the target branch until the change is implemented
and the maintained spec is reconciled.

A piece, the ledger and an attempt in flight are as the
[ledger change spec](../ledger/spec.md) defines them.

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
flight for the cycle that this runner's run folders hold, and otherwise
claim the cycle as the ledger spec's "A claim is recorded before anything
it leads to" says, stopping for a person if the claim is refused; with or
without origin. It shall run no `grove claim` and make no temporary branch.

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

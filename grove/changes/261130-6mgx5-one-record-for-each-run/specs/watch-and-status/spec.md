# Changes to watch-and-status

The changes that change 261130-6mgx5 proposes to the requirements of
[watch-and-status](../../../../specs/watch-and-status/spec.md), as changes
261130-2f9vb and 261130-m5r67 leave them. This is future work: nothing here
describes the target branch until the change is implemented and the
maintained spec is reconciled.

Where an unchanged requirement says an attempt's `status` says `working`,
`needs-you` or `done`, it means what `tend status` prints for the attempt.

## MODIFIED Requirements

### Requirement: Status of one work item

When a person runs `tend status <repo> <item>`, the system shall print the
newest attempt at it, as `attempt <id> of <item>: <branch> in <checkout>`;
then `tend is on it: <lock line>` when a tend holds the lock for that item
in that repository; then, reading the attempt's record and what Git, GitHub
and Grove now say, a line `<kind>: <what>`, where kind is `working`,
`needs-you` or `done`, and `next: <what tend would do if run now>`, decided
as a run would decide it and acting on nothing; and if it could not read
one of them, it shall say which and print what the record alone gives; with
no attempt it shall print `no attempt at <item>`; taking no lock, prompting
no one, writing nothing and exiting 0.

#### Scenario: While tend runs

- GIVEN a tend whose implementer is on its turn
- WHEN a person runs `tend status <repo> 261114-k0000`
- THEN it prints `tend is on it: pid <pid>, …`, a line `working:
  impl-<attempt> implements 261114-k0000`, and `next:` saying tend waits for
  the implementer

#### Scenario: After a kill

- GIVEN that tend was killed with `kill -9` mid-turn, the implementer still
  working
- WHEN a person runs `tend status <repo> 261114-k0000`
- THEN it prints no `tend is on it`, and `next:` says a run would wait for
  the implementer

#### Scenario: A published attempt

- GIVEN tend published a cycle's passing head as a pull request
- WHEN a person runs `tend status <repo> 261114-k0000`
- THEN `next:` says a person reviews `https://…` the pull request

#### Scenario: The same answer as a run

- GIVEN a published attempt on whose head a collaborator requested changes
- WHEN a person runs `tend status <repo> <item>`, then runs tend on it
- THEN status said tend would ask the implementer for the requested
  changes, prompted no one and left the record as it was, and the run asks
  the implementer

#### Scenario: A decision is open

- GIVEN an attempt that stopped with a decision open
- WHEN a person runs `tend status <repo> <item>`
- THEN it prints `needs-you:` with the question, the issue's URL and the
  two ways to answer

### Requirement: What waits for whom

When a person runs `tend status <repo>` without a work item, the system shall
print, each under its heading: decisions waiting for the owner, each with
its item, question and issue; approved changes in no cycle, each with tend's
verdict on whether it would claim it; cycles not done, with that verdict;
this runner's attempts in that repository at cycles and changes not done,
with what `tend status` gives for each; open proposal pull requests (from
`tend/issue-` or `tend/jira-`); open implementation pull requests (from
`grove/`), marked where changes are requested; and requests labelled `tend`,
on GitHub and in mapped Jira projects, with no proposal pull request in any
state; reading Grove at origin's target as fetched, saying GitHub is not
readable when `gh` fails there, and exiting 0.

#### Scenario: A repository with work at every stage

- GIVEN approved change `261016-c0001` in no cycle, cycle `261114-k0000`
  claimed and published with changes requested on its head, issue #1 drafted
  as a proposal and issue #2 labelled `tend` and not yet drafted
- WHEN a person runs `tend status <repo>`
- THEN it lists `261016-c0001 Another` with tend's verdict under "Approved
  changes in no cycle", `261114-k0000 One: 261114-k0000 is in flight in
  attempt…`, the attempt `(261114-k0000): done: success…`, the proposal
  `Propose a thing` under "Proposals to review", `Add the file` with
  "changes requested" under "Implementations to review", and `#2 Request 2`
  but not `#1` under "Requests waiting for tend propose"

#### Scenario: Decisions come first

- GIVEN an attempt and a proposal draft that each stopped with a decision
  open, and an attempt that reached a verdict
- WHEN a person runs `tend status <repo>`
- THEN the first heading is "Waiting for you", with two lines, each naming
  its item, its question and its issue, and the third attempt is not under
  it

#### Scenario: A change that waits

- GIVEN approved changes A and B in no cycle, B with `depends_on: [A]`, and A
  not archived
- WHEN a person runs `tend status <repo>`
- THEN B's line says it waits on A

#### Scenario: An attempt at a change

- GIVEN tend took `261016-c0001`, a change in no cycle, to a verdict
- WHEN a person runs `tend status <repo>`, then runs it again once the target
  holds the change archived
- THEN the first lists the attempt `(261016-c0001): done: success…`, and the
  second no longer lists it

#### Scenario: A cycle done

- GIVEN that cycle's change is archived on the target
- WHEN a person runs `tend status <repo>`
- THEN its attempt is no longer listed

#### Scenario: Jira requests

- GIVEN mapped Jira project SCRUM, whose SCRUM-1 has a proposal and SCRUM-6 is
  labelled `tend` with none
- WHEN a person runs `tend status <repo>`
- THEN "Requests waiting" lists `SCRUM-6 Request SCRUM-6
  https://jira.test/browse/SCRUM-6` and no other SCRUM key, and "Proposals to
  review" lists SCRUM-1's pull request

### Requirement: Watch acts on a person's behalf

While `tend watch [<repo>...]` runs, the system shall, every `WATCH_SECONDS`
(default 300), read the answer to each open decision of each repository
given and act on it as the decisions spec says; run `tend propose` on each
repository given, a draft that waits on a decision being left alone and
holding up no other; then start on each repository given the oldest cycle
that tend would claim and whose plan, on origin's target as fetched, marks
it `unattended`, saying so; run tend again on each attempt whose pull
request is open with a change request on its head, from a person with write
access as the publication spec's "Requested changes are acted on once" says,
that tend has not answered, unless the attempt needs a person, saying which
pull request it acts on; and run again, on its next pass, a run that exited
5. It shall move no local branch of a repository to do so.

#### Scenario: Changes requested

- GIVEN a published attempt and no change requested
- WHEN one pass of `tend watch` runs (`WATCH_ONCE` set), then a teammate who
  is a collaborator requests changes and another pass runs
- THEN the first runs nothing, and the second says changes were requested on
  the pull request and the request is asked of the implementer

#### Scenario: An attempt that needs a person

- GIVEN a new change request on an attempt with a decision open
- WHEN a pass of `tend watch` runs
- THEN the request is not asked

#### Scenario: A request already answered

- GIVEN a request the implementer answered with no change
- WHEN a pass of `tend watch` runs
- THEN it runs nothing; once a teammate requests changes again on the same
  head, the next pass runs tend and the new request is asked

#### Scenario: A stranger's request

- GIVEN a published attempt, and an account with no access to the repository
  requests changes on its head
- WHEN a pass of `tend watch` runs
- THEN it runs nothing

#### Scenario: Intake

- GIVEN issues #1 and #2 labelled `tend`
- WHEN a pass of `tend watch <repo>` runs, #1's follow-up stalls twice and
  needs a person, and a further pass runs
- THEN #1 has a decision open and is asked nothing more, and #2's proposal
  pull request opens

#### Scenario: A cycle marked unattended on GitHub

- GIVEN a cycle marked `unattended` on origin's target, which the repository's
  local target does not yet hold
- WHEN a pass of `tend watch <repo>` runs
- THEN the cycle is started, and the local target is at the commit it was at

#### Scenario: A cycle marked unattended

- GIVEN a repository whose only cycle is not marked `unattended`
- WHEN one pass of `tend watch <repo>` runs, then the plan is marked
  `unattended` on the target and another pass runs, then a third
- THEN the first starts nothing; the second says it is starting the cycle,
  which is claimed, built and reviewed; the third starts nothing, as the
  cycle is in flight

#### Scenario: GitHub was down

- GIVEN an attempt whose run exited 5 because GitHub could not be read
- WHEN GitHub answers again and a pass of `tend watch` runs
- THEN the pass runs the attempt again, and no decision was opened for it

### Requirement: Tidying leaves what a tend is on

While another tend holds a work item's lock, or another intake pass a
repository's, the system shall remove no worktree of that attempt, or of that
repository's requests, as "Finished worktrees are tidied" would have it do,
and shall say it left it because a tend is on it; a tend's own lock shall not
keep it from tidying what it would otherwise remove.

#### Scenario: A pull request closed under a tend

- GIVEN a tend on cycle K that has published its head and is still running,
  whose pull request a person closes
- WHEN the owner runs tend on change C
- THEN K's worktree and branch stay, and tend says it left the worktree as a
  tend is on it; once K's tend has exited, the next run removes them

#### Scenario: A tend tidies its own finished work

- GIVEN change C's pull request is merged
- WHEN the owner runs `tend <repo> <C's ID>`
- THEN C's worktree is removed, though that tend holds C's lock

### Requirement: Finished worktrees are tidied

When `tend <repo> <item>` or `tend propose <repo>` runs, the system shall
remove each worktree tend made for that repository whose pull request is
merged or closed, when the pull request's head holds its head, as after a
person updates the branch from the target on GitHub, and each
attempt's worktree with no pull request whose Grove cycle is done and whose
head the target holds, each with its local branch and its agents' place,
when it holds no uncommitted files, no worktree is inside it and its
implementer is not working, and otherwise leave it and say why; a declined
request's worktree shall go at once; and it shall record in each such run's
record how the run ended.

#### Scenario: A merged attempt and an open proposal

- GIVEN a published attempt whose pull request is merged and an open proposal
- WHEN `tend propose` runs
- THEN the attempt's worktree and local branch are gone, its record says it
  ended merged, and the proposal's worktree stays

#### Scenario: Uncommitted files

- GIVEN the proposal's pull request is merged and its worktree holds an
  uncommitted file
- WHEN `tend propose` runs
- THEN the worktree stays and tend says it has uncommitted files; once the
  file is gone, the next pass removes it

#### Scenario: Watch stops looking at a finished run

- GIVEN an attempt whose record says it ended merged
- WHEN a pass of `tend watch` runs
- THEN it makes no call to GitHub for that attempt

#### Scenario: The cycle landed some other way

- GIVEN an attempt with no pull request and no commits, whose cycle the
  target then shows done, with a worktree inside the attempt's
- WHEN `tend propose` runs, then runs again once that worktree is gone
  while the implementer is working, then again once it is idle
- THEN the first two leave the worktree, saying a worktree is inside it and
  that its implementer is working, and the third removes it with its local
  branch

#### Scenario: The cycle is not done

- GIVEN an attempt with no pull request whose cycle is not done
- WHEN `tend propose` runs
- THEN its worktree stays

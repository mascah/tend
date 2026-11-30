# Changes to watch-and-status

The changes that change 261130-m5r67 proposes to the requirements of
[watch-and-status](../../../../specs/watch-and-status/spec.md). This is
future work: nothing here describes the target branch until the change is
implemented and the maintained spec is reconciled.

tend's verdict on a piece is what the attempts change spec's "What may be
claimed" says of it: that tend would claim it, or the sentence that says
why not.

## MODIFIED Requirements

### Requirement: What waits for whom

When a person runs `tend status <repo>` without a work item, the system shall
print, each under its heading: approved changes in no cycle, each with
tend's verdict on whether it would claim it; cycles not done, with that
verdict; this runner's attempts in that repository at cycles and changes not
done and at issues, with their last recorded stage; open proposal pull
requests (from `tend/issue-` or `tend/jira-`); open implementation pull
requests (from `grove/` or `tend/build-`), marked where changes are
requested; and requests labelled `tend`, on GitHub and in mapped Jira
projects, with no proposal pull request in any state; reading Grove at
origin's target as fetched, saying GitHub is not readable when `gh` fails
there, and exiting 0.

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
(default 300), run `tend propose` on each repository given unless one of its
intake folders needs a person; then start on each repository given the
oldest cycle that tend would claim and whose plan, on origin's target as
fetched, marks it `unattended`, saying so; and run tend again on each attempt
whose pull request is open with a change request on its head, from a person
with write access as the publication spec's "Requested changes are acted on
once" says, that tend has not answered, unless the attempt needs a person,
saying which pull request it acts on. It shall move no local branch of a
repository to do so.

#### Scenario: Changes requested

- GIVEN a published attempt and no change requested
- WHEN one pass of `tend watch` runs (`WATCH_ONCE` set), then a teammate who
  is a collaborator requests changes and another pass runs
- THEN the first runs nothing, and the second says changes were requested on
  the pull request and the request is asked of the implementer

#### Scenario: An attempt that needs a person

- GIVEN a new change request on an attempt whose `status` says `needs-you`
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

- GIVEN issue #1 labelled `tend`
- WHEN a pass of `tend watch <repo>` runs
- THEN its proposal pull request opens; and once a request's follow-up has
  stalled and needs a person, a further pass asks nothing more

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

### Requirement: Watch keeps a count of attempts going

Where a repository's flow file sets `watch.at_once`, `tend watch` shall, in
place of what "Watch acts on a person's behalf" says of starting a cycle and
of running an attempt again, keep at most that many of the repository's
attempts on this runner being worked on: on each pass, while fewer are, it
shall first run tend again on each attempt it would run again, oldest first,
and then start each cycle not done and each change in no cycle that tend
would claim, marked `unattended` or not, oldest `created` first, saying
which it starts; it shall wait for none of them before its next pass, run
intake beside them and outside the count, and leave alone an attempt that
needs a person; and with `WATCH_ONCE` set it shall wait for what it started
and then exit.

#### Scenario: Two changes that share nothing

- GIVEN a flow file with `at_once: 2`, and approved changes A and B in no
  cycle that share no planned file, neither marked
- WHEN one pass of `tend watch <repo>` runs
- THEN it says it is starting each, and both are claimed, built and reviewed,
  each in its own worktree

#### Scenario: A count of 1

- GIVEN a flow file with `at_once: 1`, and approved changes A and B in no
  cycle that share no planned file, A's `created` the earlier
- WHEN one pass of `tend watch <repo>` runs, then another
- THEN the first starts A only, and the second, A's head reviewed, starts B

#### Scenario: Two that overlap

- GIVEN a flow file with `at_once: 2`, and approved changes A and B that
  both name `a.txt`
- WHEN one pass of `tend watch <repo>` runs, then another once A's attempt
  is released
- THEN the first builds A and makes no worktree for B, and the second starts
  B

#### Scenario: An attempt that needs a person

- GIVEN a flow file with `at_once: 1`, A's attempt stopped with `status`
  saying `needs-you`, and approved change B, which shares nothing with A
- WHEN a pass of `tend watch <repo>` runs
- THEN it starts B and does not run tend on A

#### Scenario: A run by hand counts

- GIVEN a flow file with `at_once: 1`, and a tend the owner started on A
  whose implementer is on its turn
- WHEN a pass of `tend watch <repo>` runs
- THEN it starts nothing

#### Scenario: A cycle not marked

- GIVEN a flow file with `at_once: 1`, and a cycle tend would claim whose
  plan is not marked `unattended`
- WHEN a pass of `tend watch <repo>` runs
- THEN the cycle is started

#### Scenario: Changes requested go first

- GIVEN a flow file with `at_once: 1`, a published attempt with a change
  request on its head from a collaborator, and change B, which tend would
  claim
- WHEN a pass of `tend watch <repo>` runs
- THEN it runs tend on the attempt, whose request is asked of the
  implementer, and does not start B in that pass

#### Scenario: Waiting for checks counts

- GIVEN a flow file with `at_once: 1` whose `publish` gives a step for
  `failed`, A's attempt published and its tend waiting for the checks on
  A's head, and change B, which tend would claim and which shares nothing
  with A
- WHEN a pass of `tend watch <repo>` runs, then another once A's checks
  passed and its tend exited waiting for a person's approval
- THEN the first starts nothing, and the second starts B

#### Scenario: No setting

- GIVEN a repository with no flow file, an approved change in no cycle and a
  cycle not marked `unattended`
- WHEN a pass of `tend watch <repo>` runs
- THEN it starts nothing

### Requirement: Watch runs again an attempt whose tend died

While `tend watch` runs, the system shall run tend again on each attempt of a
repository it was given whose `status` says `working`, that no tend is on
and, for a Grove cycle or change, that the ledger holds in flight, saying
which it runs again; and in a repository whose flow file sets the count, it
shall do so within the count and before starting new pieces.

#### Scenario: After a kill

- GIVEN a tend that was killed with `kill -9` while its implementer was on
  its turn, the implementer still working
- WHEN a pass of `tend watch <repo>` runs
- THEN it says it runs the attempt again, tend waits for the implementer,
  the implementer was prompted once in all, and the head is reviewed

#### Scenario: After the agents went too

- GIVEN that tend was killed and the implementer's pane is closed
- WHEN a pass of `tend watch <repo>` runs
- THEN the attempt is run again, the implementer is asked once more in a new
  session, and the head is reviewed

#### Scenario: A tend is on it

- GIVEN a tend whose implementer is on its turn
- WHEN a pass of `tend watch <repo>` runs
- THEN it runs nothing for that attempt

#### Scenario: An attempt that needs a person

- GIVEN an attempt whose `status` says `needs-you`
- WHEN a pass of `tend watch <repo>` runs
- THEN it runs nothing for that attempt

#### Scenario: An attempt released since

- GIVEN an attempt left with `status` saying `working`, which a person
  released with `tend release` and whose change was claimed again
- WHEN a pass of `tend watch <repo>` runs
- THEN it runs nothing for the earlier attempt

#### Scenario: Killed between the claim and the worktree

- GIVEN a tend that was killed after its claim reached the ledger and
  before it made a worktree
- WHEN a pass of `tend watch <repo>` runs
- THEN it runs the attempt again, which carries on that claim

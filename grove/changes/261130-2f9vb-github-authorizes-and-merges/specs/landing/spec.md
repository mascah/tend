# Changes to landing

The changes that change 261130-2f9vb proposes to the requirements of
[landing](../../../../specs/landing/spec.md). This is future work: nothing
here describes the target branch until the change is implemented and the
maintained spec is reconciled.

## ADDED Requirements

### Requirement: Land only an open pull request

When a flow reaches `land`, the system shall act only if the repository's
origin is listed for publishing and the attempt's pull request is open,
merges into the target and has the branch's head as its head; otherwise it
shall stop for a person saying which and ask GitHub for nothing; and a pull
request already merged shall give `ok`.

#### Scenario: An origin not listed

- GIVEN a flow with `land`, and a repository whose origin is not listed in
  `TEND_STATE/publish`
- WHEN tend takes a cycle to a passing verdict
- THEN tend exits 3 saying there is no pull request to land, and runs no
  `gh` command

#### Scenario: A person merged it first

- GIVEN a candidate whose pull request a person merges before tend reaches
  `land`
- WHEN tend runs the attempt again
- THEN `land` gives `ok`, tend asks GitHub to merge nothing, and tend exits 0

### Requirement: Land reads no verdict

When a flow reaches `land`, the system shall read no verdict there: the
flow's outcomes send a head to `land`, and the target's rules on GitHub
decide the merge.

#### Scenario: A head that failed review

- GIVEN a flow that sends every outcome of `review` to `publish` and
  `publish`'s `ok` to `land`, a reviewer that fails the head with
  `actionable` false, and a target whose rule requires an approving review
- WHEN tend runs the attempt
- THEN the failed head is published with its review, tend asks GitHub to
  merge the pull request once its rules are met, and nothing is merged
  while no person approves it

### Requirement: GitHub merges the pull request

When a flow reaches `land` with such a pull request, the system shall ask
GitHub once, as the publishing account, to squash-merge it at exactly its
head as soon as the target's rules are met, which merges it at once where
they already are, giving no commit subject or body of its own.

#### Scenario: Landed

- GIVEN `TEND_STATE/publish` lists the origin with account `the-bot`, a
  repository whose squash commits take the pull request's title and
  description, and a candidate titled `Add the file` that a person
  approved and whose checks pass
- WHEN tend reaches `land`
- THEN the target gains one commit, `Add the file (#1)`, whose body ends
  `Grove: 261015-c0000`, GitHub merged it on `the-bot`'s request, `status`
  says `done:` and that the pull request landed, and tend exits 0

#### Scenario: The rules are met later

- GIVEN a candidate whose checks are still running when tend reaches `land`
- WHEN the checks pass
- THEN GitHub merges the pull request with no further request from tend,
  and `land` gives `ok`

### Requirement: Land waits for GitHub to merge

Having asked GitHub to merge, the system shall wait for it to report the
pull request merged and then give `ok`, `status` saying the pull request
landed; if GitHub refuses the request, or has neither merged nor reported
an approval missing when the wait ends with every check passed, it shall
stop for a person saying so.

#### Scenario: A repository that does not allow auto-merge

- GIVEN a repository with auto-merge off, and a candidate whose checks are
  still running
- WHEN tend reaches `land`
- THEN tend exits 3 quoting GitHub's reason, and the pull request stays
  open

#### Scenario: Every check passed and nothing merged

- GIVEN an approved candidate whose checks all pass, which a rule of the
  target that reports no check still holds back
- WHEN the wait ends
- THEN tend exits 3 saying GitHub has not merged the pull request, which
  stays open with its request to merge in place

### Requirement: The target is merged in before GitHub is asked

Where the candidate's head lacks the target's tip and GitHub reports no
approval missing, the system shall merge the target in, as "The target is
merged in" says, before it asks GitHub to merge; and if the target moves
after it asked, it shall begin again from there.

#### Scenario: The target moved while the checks ran

- GIVEN a candidate tend asked GitHub to merge, and a commit that reaches
  the target before its checks pass
- WHEN GitHub holds the pull request back as behind the target
- THEN tend merges the target in again, and GitHub merges the new head once
  its checks pass, the approval kept

### Requirement: A candidate that waits for approval holds up no other

If GitHub reports that the pull request at `land` lacks an approving review
the target requires, then the system shall leave its request to merge in
place, merge the target into that candidate for no one, give up its turn to
land, and exit 0, `status` saying the pull request waits for an approval
and that GitHub merges it then.

#### Scenario: Behind the target and not approved

- GIVEN a target whose rule requires an approving review and the branch up
  to date, and a candidate with no approval whose head lacks the target's
  tip
- WHEN tend reaches `land`
- THEN tend asks GitHub to merge the pull request, merges no target into
  it, and exits 0 saying it waits for an approval

#### Scenario: An autonomous flow under a rule that requires approval

- GIVEN a flow whose `publish` sends `ok` to `land`, a target whose rule
  requires an approving review, and two candidates of which the first has
  no approval and the second is approved
- WHEN both tends reach `land`
- THEN the first exits 0 saying its pull request waits for an approval,
  and the second is merged without waiting for the first

#### Scenario: The approval arrives

- GIVEN that first candidate, which a person then approves while the
  target has moved
- WHEN tend runs the attempt again
- THEN tend merges the target in, and GitHub merges the pull request once
  the new head's checks pass

### Requirement: Watch runs again a candidate that waited for approval

While `tend watch` runs, the system shall run tend again on each attempt
that waits at `land` for an approval once GitHub's review decision gives
its pull request as approved, unless the attempt needs a person, saying
which pull request it acts on, and within the count where the flow file
sets one.

#### Scenario: A candidate that waited at land

- GIVEN a target whose rule requires an approving review, a flow whose
  `publish` sends `ok` to `land`, and an attempt that exited saying its
  pull request waits for an approval
- WHEN a teammate approves the head and a pass of `tend watch` runs
- THEN the pass runs the attempt again, and the pull request lands

### Requirement: Only the target's rules hold a merge back

The system shall hold no merge back itself: a pull request GitHub merged
while a check the target does not require failed, or had not finished,
shall give `ok`.

#### Scenario: A check the target does not require

- GIVEN an approved candidate whose head holds the target's tip, on which
  the check the target requires passes and another check then fails
- WHEN tend waits for GitHub to merge
- THEN GitHub merges the pull request, `land` gives `ok`, and no step is
  prompted for the failed check

## MODIFIED Requirements

### Requirement: The verdict carries across a clean merge

The system shall hold a head carried when it is a merge commit whose first
parent passed review or is itself carried, whose second parent is a commit of
the target, and whose tree is exactly Git's merge of the two; for a carried
head it shall post no review, set no status and prompt no reviewer; and it
shall hold any other head without a verdict as not reviewed.

#### Scenario: A carried head

- GIVEN a candidate whose head passed review, into which `land` merged the
  target
- WHEN tend goes on to its checks
- THEN the pull request has no review of the merge commit, the merge commit
  has no status from the account, and one reviewer was started in the
  attempt

#### Scenario: A rerun after a kill

- GIVEN tend was killed after pushing the merge commit and before the pull
  request merged
- WHEN the owner runs tend again
- THEN no reviewer is prompted, and the pull request is landed

#### Scenario: A merge with an edit of its own

- GIVEN an implementer that merges the target into the branch and changes a
  file in the same commit
- WHEN tend runs the attempt
- THEN that head is not carried, and a reviewer is prompted for it

### Requirement: Checks decide

While it waits for GitHub to merge, the system shall read, for at most
`TIMEOUT_MS`, every check GitHub reports on the head, check runs and commit
statuses alike; a check that finished as success, neutral or skipped passed,
and one that finished any other way, as cancelled or timed out, failed; if
one failed, it shall give `failed`, giving the step that follows the failed
checks' names and links for its prompt; and if GitHub reports no check on
the head, or one is still unfinished when the wait ends, it shall stop for
a person saying so.

#### Scenario: A check fails on the merged head

- GIVEN a candidate into which `land` merged the target, a check the
  target requires that then fails on the merge commit, and a flow that
  sends `failed` to a step continuing the implementer
- WHEN tend waits for GitHub to merge
- THEN nothing is merged, that step's prompt names the failed check, and the
  head the implementer makes is reviewed before anything lands

#### Scenario: A cancelled check

- GIVEN a candidate on whose head one check passed and another, which the
  target requires, was cancelled, and a flow that sends `failed` to a step
  continuing the implementer
- WHEN tend waits for GitHub to merge
- THEN nothing is merged, and that step's prompt names the cancelled check

#### Scenario: A skipped check

- GIVEN an approved candidate on whose head one check passed and another was
  skipped
- WHEN tend reaches `land`
- THEN the pull request is merged

#### Scenario: No CI

- GIVEN a candidate on whose head GitHub reports no check
- WHEN tend reaches `land` and the wait ends
- THEN tend exits 3 saying the head has no check, and the pull request is
  open

#### Scenario: The checks pass

- GIVEN an approved candidate whose head holds the target's tip and whose
  checks all pass
- WHEN tend reaches `land`
- THEN the pull request is merged

### Requirement: A person's approval is an outcome of publishing

Where a flow's `publish` gives a next step for `approved`, the system shall
give that outcome when GitHub's review decision for the open pull request is
approved, reading no review's author itself; and in a flow whose `publish`
names no `approved`, an approval shall change nothing.

#### Scenario: A teammate approves

- GIVEN a target whose rule requires an approving review, a flow whose
  `publish` sends `approved` to `land` and `ok` to the end, and a published
  candidate
- WHEN the owner runs tend, then a teammate who is a collaborator approves
  the head and the owner runs tend again
- THEN the first run asks GitHub to merge nothing and exits 0, and the
  second lands the pull request

#### Scenario: A stranger approves

- GIVEN that flow, and an account with no access to the repository approves
  the head, which leaves GitHub's review decision as it was
- WHEN the owner runs tend again
- THEN nothing is merged, and tend exits 0

#### Scenario: A new head after the approval

- GIVEN that flow, a rule that dismisses an approval when the head changes,
  a teammate's approval of the head, and a commit the implementer then makes
  for a requested change
- WHEN tend publishes the new head
- THEN nothing is merged until GitHub's review decision is approved again

#### Scenario: The target merged in after the approval

- GIVEN that flow, a teammate's approval of the head, and a commit that
  touches another file reaching the target
- WHEN tend merges the target in at `land`
- THEN GitHub's review decision is still approved, and the pull request is
  landed without a second approval

#### Scenario: The built-in flow

- GIVEN a repository with no flow file, and a teammate approves a published
  head
- WHEN the owner runs tend again
- THEN nothing is merged, and tend exits 0 as before

## REMOVED Requirements

### Requirement: Land only a head that passed review

tend's verdict files are written on the agents' machine, so they authorize
nothing. "Land only an open pull request" keeps the rest of this
requirement.

### Requirement: Squash-merge exactly that head

GitHub makes the merge once its rules are met, as "GitHub merges the pull
request" says, so tend makes no merge call and parses no refusal.

### Requirement: A head that touches a protected path waits for a person

A hold tend decides binds only an agent that does not use the publishing
account's token. Which paths need a person is the repository's rule on
GitHub: a required approving review now, code owners later.

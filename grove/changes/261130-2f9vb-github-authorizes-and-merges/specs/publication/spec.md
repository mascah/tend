# Changes to publication

The changes that change 261130-2f9vb proposes to the requirements of
[publication](../../../../specs/publication/spec.md). This is future work:
nothing here describes the target branch until the change is implemented
and the maintained spec is reconciled.

## ADDED Requirements

### Requirement: A review for each reviewed head

For each valid verdict of the attempt, oldest first, whose head is on the
branch and that the account has not reviewed, the system shall post a
comment review on that commit by the account giving the conclusion and
summary, the verdict's notes, when it has any, under a heading saying they
do not fail the head, whether a failure was judged repairable or needs a
person's decision, the implementer's reply to a requested change, and, on
the head of a Grove cycle, what `grove review` says merging approves; it
shall post no review twice; and it shall set no commit status for a
verdict and make no pull request a draft.

#### Scenario: A passing head

- WHEN tend publishes a cycle's head that passed review
- THEN the head has one comment review by the account saying the review
  passed and showing what merging approves, and no status named
  `tend/review`

#### Scenario: A passing head with notes

- GIVEN a head whose verdict concludes `success` with `notes` naming a minor
  finding
- WHEN tend publishes it
- THEN the head's one review says the review passed and shows the note under
  a heading saying it does not fail the head

#### Scenario: A verdict without notes

- GIVEN a head whose verdict has no `notes`
- WHEN tend publishes it
- THEN its review has no notes heading

#### Scenario: A repair within one run

- GIVEN a head failed as actionable and its repair passed in the same run
- WHEN tend publishes
- THEN the failed head has its own review, saying tend repairs once, the
  repaired head has one review saying it passed, and neither has a status
  from the account

#### Scenario: A failed head is not made a draft

- GIVEN a head that failed review with `actionable` false
- WHEN tend publishes it
- THEN its pull request is open and not a draft, so that an approval the
  target requires is all it lacks

#### Scenario: A later commit that needs a decision

- GIVEN a published attempt, then a new commit whose review fails with
  `actionable` false
- WHEN the owner runs tend again
- THEN the new head gets a review saying a finding needs a decision, the
  earlier head keeps its one review, and there is still one pull request

## MODIFIED Requirements

### Requirement: Publish only to listed origins, as their account

When an attempt's head is reviewed, the system shall publish only if a line
of `TEND_STATE/publish` reads `<origin-url> <account>` for the repository's
origin, making every GitHub write with that account's token from `gh auth
token --user <account>`; with an origin that is not listed it shall say so,
call GitHub not at all and keep the verdict local; and if `gh` holds no token
for the account it shall stop for a person.

#### Scenario: An origin not listed

- GIVEN a repository with origin and no `TEND_STATE/publish`
- WHEN tend takes a cycle to a verdict
- THEN it runs no `gh` command, origin has no `grove/` branch, standard error
  says the origin is not listed in `TEND_STATE/publish`, and tend exits 0

#### Scenario: Without origin

- GIVEN a repository with no remote
- WHEN tend takes a cycle to a verdict
- THEN it runs no `gh` command

#### Scenario: A listed origin

- GIVEN `TEND_STATE/publish` lists the origin with account `the-bot`
- WHEN tend takes a cycle to a passing verdict
- THEN the pull request and its review are each `the-bot`'s

### Requirement: Checks are waited for before a person is asked

Where a build flow's `publish` gives a next step for `failed`, the system
shall, after publishing a head and finding no change a person requested on
it, wait for every check GitHub reports on that head, as the landing spec's
"Checks decide" reads them, before it reads an approval or gives `ok`; if
one failed and the step `failed` leads to can still be asked, it shall give
`failed`, giving that step the failed checks' names and links as
`{checks}`; and if no check is reported, or one is unfinished, when the
wait ends, it shall stop for a person saying so. In a flow whose `publish`
gives nothing for `failed`, the system shall read no check at `publish`.

#### Scenario: A red pull request in a supervised flow

- GIVEN a flow whose `publish` sends `ok` to the end, `approved` to `land`
  and `failed` to `fix`, a `fix` step continuing the implementer with
  `prompts/failed.md` and limit 1, and a head that passed review on which the
  check `test` fails once the pull request opens
- WHEN tend runs the attempt
- THEN `fix` is prompted naming `test` and its link, the head it makes is
  reviewed and published, its checks are waited for, and once they pass tend
  exits 0 with the pull request open and nothing merged

#### Scenario: The checks pass

- GIVEN that flow and a head on which every check passes
- WHEN tend runs the attempt
- THEN no `fix` is prompted, and tend exits 0 with the pull request open

#### Scenario: A failed review is no failed check

- GIVEN that flow, a head that failed review with `actionable` false, and
  every check on it passes
- WHEN tend publishes it
- THEN no `fix` is prompted, and tend exits 0 with the failed verdict

#### Scenario: A change requested first

- GIVEN that flow, a published head whose checks have not finished, and a
  change a collaborator requested on it
- WHEN tend runs the attempt again
- THEN the request is asked of the implementer without waiting for the
  checks

#### Scenario: Approved but red

- GIVEN that flow, and a teammate's approval of a head on which a check
  fails
- WHEN tend runs the attempt again
- THEN `fix` is prompted, nothing is merged, and the new head needs a new
  approval

#### Scenario: No CI

- GIVEN that flow, and a head on which GitHub reports no check until the
  wait ends
- WHEN tend publishes it
- THEN tend exits 3 saying the head has no check

#### Scenario: A flow without failed

- GIVEN a repository with no flow file, and a published head on which a
  check fails
- WHEN tend runs the attempt
- THEN tend reads no check and exits 0 as before

## REMOVED Requirements

### Requirement: A review and a status for each reviewed head

The `tend/review` status can be posted by any agent on the runner, so it
proves nothing about who reviewed. "A review for each reviewed head" keeps
the comment review.

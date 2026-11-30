# Changes to publication

The changes that change 261130-6mgx5 proposes to the requirements of
[publication](../../../../specs/publication/spec.md), as change
261130-2f9vb leaves them. This is future work: nothing here describes the
target branch until the change is implemented and the maintained spec is
reconciled.

## MODIFIED Requirements

### Requirement: Requested changes are acted on once

When the newest review on the open pull request's head by a person with write
access requests changes, the system shall record the ask, with the review's
ID, in the run's record just before giving the implementer the review's body
and line comments once, then have the new head reviewed and published, the
head's review quoting the implementer's reply; and it shall not act on a
request on an older head, on a merged or closed pull request, on plain
comments, or on a review by anyone else, saying on standard error whose
request it left. A person with write access is an account whose review GitHub
gives the author association owner, member or collaborator.

#### Scenario: A teammate requests changes

- GIVEN a published attempt, and a teammate who is a collaborator requests
  changes on its head saying "Say it plainly." with the line comment
  `a.txt:1` "Plainer."
- WHEN the owner runs tend again
- THEN the implementer is asked once, with the review and `a.txt:1:
  Plainer.`, the new head is reviewed, its review quotes the implementer's
  reply, there is still one pull request, and a further run asks nothing again

#### Scenario: The pull request is merged

- GIVEN changes requested on the head of a pull request that is then merged
- WHEN the owner runs tend again
- THEN the implementer is not asked to make them

#### Scenario: A stranger requests changes

- GIVEN a published attempt, and an account with no access to the repository
  requests changes on its head
- WHEN the owner runs tend again
- THEN the implementer is not asked, the record holds no ask for that
  review, standard error names the account whose request tend left, and tend
  exits 0

#### Scenario: A stranger's review after a teammate's

- GIVEN a teammate who is a collaborator requests changes on the head, and
  an account with no access then submits a later review on the same head
- WHEN the owner runs tend again
- THEN the implementer is asked once, with the teammate's review

### Requirement: A request answered with no change

If the implementer commits nothing for a requested change but writes its
reply, then the system shall post the reply once as a comment on the pull
request by the account, saying tend will not ask again, finding on GitHub
and not from a mark of its own that it has, review nothing again and exit 0;
if it neither commits nor replies and is there and not working, the system
shall stop for a person on every run until a person commits or answers the
run's decision to carry on, which has the request asked once more; and if it
neither commits nor replies and is gone, the system shall ask the request
once more, as the flows spec's "Any step recovers without being prompted
twice" says.

#### Scenario: Out of scope

- GIVEN changes requested on the head, and an implementer that judges them out
  of scope and commits nothing
- WHEN the owner runs tend, then runs it again
- THEN both exit 0, the pull request has one comment by the account with the
  implementer's reply, the request was asked once and the head was reviewed
  once

#### Scenario: A request prompt that stalled

- GIVEN tend stopped because the request's prompt stalled, and the implementer
  committed nothing and is idle
- WHEN the owner runs tend again
- THEN it exits 3, saying the implementer committed nothing and is not working
  on them, without asking again; once a person answers the decision to carry
  on, the next run asks a second time and passes

#### Scenario: The implementer is gone

- GIVEN tend was killed after asking a requested change, the implementer
  committed nothing and wrote no reply, and it is gone
- WHEN the owner runs tend again
- THEN the request is asked once more, and the new head is reviewed and
  published

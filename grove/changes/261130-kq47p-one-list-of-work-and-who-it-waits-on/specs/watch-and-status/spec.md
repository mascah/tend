# Changes to watch-and-status

The changes that change 261130-kq47p proposes to the requirements of
[watch-and-status](../../../../specs/watch-and-status/spec.md), as changes
261130-2f9vb, 261130-m5r67 and 261130-6mgx5 leave them. This is future
work: nothing here describes the target branch until the change is
implemented and the maintained spec is reconciled.

A work item is one piece of work in a repository, made of what refers to
one another: an open request labelled `tend`; each change that names it
under `requests`, on the target or on an open proposal's head; the attempt
in flight at each such change or its cycle; their open pull requests; and
the decision open for any of them. A change no request names, and a request
no change names, is each an item alone. An item is done once the target
holds every change it has archived, whether or not GitHub closed its
request, or, having no change, once its request is closed. An item with
several changes has one line, which names each and goes under the first
heading that fits any of them.

## MODIFIED Requirements

### Requirement: What waits for whom

When a person runs `tend status <repo>...` with one or more repositories
and no work item, the system shall print one line for each work item of
those repositories that is not done, under the first of these headings
that fits it: "Waiting for you", for an open decision, a proposal's pull
request to merge, an implementation's pull request that lacks an approval
the target requires, has changes requested that tend has left, or is
approved with its checks passed where nothing will merge it, a run the
owner answered to leave, or a request whose proposal was closed unmerged;
"tend is on it", for a request to draft, a change tend would claim, or an
attempt being worked on; "Waiting for GitHub", for a pull request whose
checks run or that GitHub will merge; and "Waiting for other work", for a
change that waits on another or shares a file or capability with one in
flight. Each line shall give the repository where more than one was named,
the item's title, the request, change and attempt it has, the one thing it
waits for, and the link to act on. With `--json` it shall print the same
items as one JSON array, each with those fields and `waits_on` as `you`,
`tend`, `github` or `work`. It shall read Grove at each origin's target as
fetched, say of a repository whose GitHub is not readable that it is not,
giving what it can, store nothing, and exit 0.

#### Scenario: A repository with work at every stage

- GIVEN issue #1 drafted as a proposal whose pull request is open, issue
  #2 labelled `tend` and not yet drafted, approved change `261016-c0001`
  that names issue #3 and that tend would claim, and cycle `261114-k0000`
  published with its checks running and approved
- WHEN a person runs `tend status <repo>`
- THEN "Waiting for you" holds one line, for #1, saying to merge its
  proposal with the pull request's link; "tend is on it" holds #2, to
  draft, and `261016-c0001` with `#3`; and "Waiting for GitHub" holds
  `261114-k0000` with its pull request

#### Scenario: One item, not three

- GIVEN issue #3, the approved change that names it, that change's attempt
  and the attempt's open pull request, which lacks an approval the target
  requires
- WHEN a person runs `tend status <repo>`
- THEN there is one line for them, under "Waiting for you", naming `#3`,
  the change, the attempt and the pull request's link, and saying to
  approve it

#### Scenario: Decisions come first

- GIVEN an attempt that stopped with a decision open, and a proposal to
  merge
- WHEN a person runs `tend status <repo>`
- THEN both are under "Waiting for you", the decision's line first, with
  its question and its issue

#### Scenario: Approved, and nothing will merge it

- GIVEN a repository with no flow file, and an attempt's pull request that
  is approved with every check passed
- WHEN a person runs `tend status <repo>`
- THEN its item is under "Waiting for you", saying to merge the pull
  request

#### Scenario: A run the owner left

- GIVEN an attempt whose decision the owner answered `leave`
- WHEN a person runs `tend status <repo>`
- THEN its item is under "Waiting for you", saying the owner left it and
  that running tend on it or releasing it is theirs

#### Scenario: A proposal closed unmerged

- GIVEN issue #4, labelled `tend`, whose proposal's pull request was closed
  unmerged
- WHEN a person runs `tend status <repo>`
- THEN #4 is under "Waiting for you", with the closed pull request's link,
  and not under "tend is on it"

#### Scenario: One request, two changes

- GIVEN issue #5, named by approved changes A, which tend would claim, and
  B, which waits on A
- WHEN a person runs `tend status <repo>`
- THEN there is one line for #5, naming A and B, under "tend is on it"

#### Scenario: Merged where GitHub closes no issue

- GIVEN a change archived on a target that is not the repository's default
  branch, whose request #6 is therefore still open
- WHEN a person runs `tend status <repo>`
- THEN no line names the change or #6

#### Scenario: A change that waits

- GIVEN approved changes A and B in no cycle, B with `depends_on: [A]`, and A
  not archived
- WHEN a person runs `tend status <repo>`
- THEN B is under "Waiting for other work", saying it waits on A

#### Scenario: A change proposed by hand

- GIVEN an approved change that names no request
- WHEN a person runs `tend status <repo>`
- THEN it has a line of its own, titled by the change

#### Scenario: Done work is not listed

- GIVEN a change archived on the target, whose request GitHub closed at the
  merge
- WHEN a person runs `tend status <repo>`
- THEN no line names the change or the request

#### Scenario: Several repositories

- GIVEN two repositories, each with a proposal to merge
- WHEN a person runs `tend status <first> <second>`
- THEN "Waiting for you" holds both lines, each beginning with its
  repository

#### Scenario: JSON

- GIVEN the repository of "One item, not three"
- WHEN a person runs `tend status --json <repo>`
- THEN standard output is one JSON array with one object, whose `waits_on`
  is `you` and which gives the request, the change, the attempt and the
  pull request's URL

#### Scenario: Jira requests

- GIVEN mapped Jira project SCRUM, whose SCRUM-1 has an open proposal and
  SCRUM-6 is labelled `tend` with none
- WHEN a person runs `tend status <repo>`
- THEN "Waiting for you" holds SCRUM-1 with its pull request, and "tend is
  on it" holds `SCRUM-6 Request SCRUM-6 https://jira.test/browse/SCRUM-6`

#### Scenario: GitHub is not readable

- GIVEN `gh` fails for the repository
- WHEN a person runs `tend status <repo>`
- THEN it says GitHub is not readable there, lists the changes and attempts
  it can read from Grove, the ledger and its records, and exits 0

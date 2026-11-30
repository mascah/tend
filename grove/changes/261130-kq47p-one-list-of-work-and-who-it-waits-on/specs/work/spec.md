# Changes to work

The changes that change 261130-kq47p proposes to the requirements of
`work`, a new capability: no maintained spec at 88f3c73. This is future
work: nothing here describes the target branch until the change is
implemented and the maintained spec is written. It is written against what
changes 261130-2f9vb, 261130-m5r67 and 261130-6mgx5 leave.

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

## ADDED Requirements

### Requirement: One list of work

When a person runs `tend status <repo>...` with one or more repositories
and no work item, the system shall print one line for each work item of
those repositories that is not done, under the first of the four headings
below that fits it, reading Grove at each origin's target as fetched,
storing nothing and exiting 0.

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

#### Scenario: One request, two changes

- GIVEN issue #5, named by approved changes A, which tend would claim, and
  B, which waits on A
- WHEN a person runs `tend status <repo>`
- THEN there is one line for #5, naming A and B, under "tend is on it"

#### Scenario: A change proposed by hand

- GIVEN an approved change that names no request
- WHEN a person runs `tend status <repo>`
- THEN it has a line of its own, titled by the change

#### Scenario: Done work is not listed

- GIVEN a change archived on the target, whose request GitHub closed at the
  merge
- WHEN a person runs `tend status <repo>`
- THEN no line names the change or the request

#### Scenario: Merged where GitHub closes no issue

- GIVEN a change archived on a target that is not the repository's default
  branch, whose request #6 is therefore still open
- WHEN a person runs `tend status <repo>`
- THEN no line names the change or #6


### Requirement: Waiting for you

The system shall put under "Waiting for you" an item with an open decision;
a proposal's pull request to merge; an implementation's pull request that
lacks a required approval, has requested changes tend has left, or is
approved with checks passed where nothing will merge it; a run the owner
answered to leave; or a request whose proposal was closed.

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


### Requirement: Waiting for tend, GitHub or other work

The system shall put under "tend is on it" a request to draft, a change
tend would claim or an attempt being worked on; under "Waiting for GitHub"
a pull request whose checks run or that GitHub will merge; and under
"Waiting for other work" a change that waits on another or overlaps one in
flight.

#### Scenario: A change that waits

- GIVEN approved changes A and B in no cycle, B with `depends_on: [A]`, and A
  not archived
- WHEN a person runs `tend status <repo>`
- THEN B is under "Waiting for other work", saying it waits on A

#### Scenario: Jira requests

- GIVEN mapped Jira project SCRUM, whose SCRUM-1 has an open proposal and
  SCRUM-6 is labelled `tend` with none
- WHEN a person runs `tend status <repo>`
- THEN "Waiting for you" holds SCRUM-1 with its pull request, and "tend is
  on it" holds `SCRUM-6 Request SCRUM-6 https://jira.test/browse/SCRUM-6`


### Requirement: What a line gives

The system shall give in each line the repository where more than one was
named, the item's title, the request, changes and attempt it has, the one
thing it waits for, and the link to act on.

#### Scenario: Several repositories

- GIVEN two repositories, each with a proposal to merge
- WHEN a person runs `tend status <first> <second>`
- THEN "Waiting for you" holds both lines, each beginning with its
  repository


### Requirement: The list as JSON

When a person runs `tend status --json <repo>...`, the system shall print
the same items as one JSON array, each with the fields a line gives and
`waits_on` as `you`, `tend`, `github` or `work`.

#### Scenario: JSON

- GIVEN the repository of "One item, not three"
- WHEN a person runs `tend status --json <repo>`
- THEN standard output is one JSON array with one object, whose `waits_on`
  is `you` and which gives the request, the change, the attempt and the
  pull request's URL


### Requirement: A repository whose GitHub cannot be read

If GitHub is not readable for a repository, then the system shall say so,
list what it can read there from Grove, the ledger and its records, and
exit 0.

#### Scenario: GitHub is not readable

- GIVEN `gh` fails for the repository
- WHEN a person runs `tend status <repo>`
- THEN it says GitHub is not readable there, lists the changes and attempts
  it can read from Grove, the ledger and its records, and exits 0


### Requirement: A draft names its request

When it asks the drafter to commit, the system shall also ask it to name
the request's URL under `requests` in the change's `.grove.yaml`; and if
the draft's change does not name the request, the system shall stop for a
person.

#### Scenario: A proposal from an issue

- GIVEN issue #1 of the repository, labelled `tend`
- WHEN `tend propose` drafts it
- THEN the draft's `.grove.yaml` holds issue #1's URL under `requests`

#### Scenario: A draft that names no request

- GIVEN a drafter that commits a change whose `.grove.yaml` has no
  `requests`
- WHEN `tend propose` checks the draft
- THEN tend exits 3 saying the change does not name issue #1, and opens no
  pull request


### Requirement: The pull request closes the requests its changes name

When it has the implementer write the commit message, the system shall have
it end, after the work item's line, with a line `Closes #<n>` for each
issue of the repository that the attempt's changes name under `requests`,
or `Refs #<n>` where a change outside the attempt, not archived on the
target, names it too.

#### Scenario: A change that names its request

- GIVEN a change whose `.grove.yaml` names issue #3 of the repository and a
  Jira issue's URL under `requests`
- WHEN tend publishes its reviewed head
- THEN the pull request's description ends `Grove: <change id>` and `Closes
  #3`, with no closing line for the Jira issue; and once the pull request
  is merged into the repository's default branch, where GitHub closes
  issues from pull requests, issue #3 is closed

#### Scenario: Another change names the same request

- GIVEN approved changes A and B, in no cycle, that both name issue #5,
  neither archived
- WHEN tend publishes A's reviewed head, and later, with A archived on the
  target, B's
- THEN A's description ends `Refs #5` and B's ends `Closes #5`


### Requirement: tend closes a request once its changes are archived

When it tidies, the system shall close, as the publishing account and once,
with a comment naming the changes, each open issue of the repository that
changes archived on the target name under `requests` and that no change not
archived names.

#### Scenario: Both pull requests opened before either merged

- GIVEN changes A and B that both name issue #5, whose pull requests both
  say `Refs #5` and are both merged
- WHEN tend next runs on the repository
- THEN issue #5 is closed by the account with a comment naming A and B, and
  a later run comments nothing more

#### Scenario: A target that is not the default branch

- GIVEN a change archived on a target that is not the repository's default
  branch, whose request #6 GitHub left open
- WHEN tend next runs on the repository
- THEN issue #6 is closed by the account

#### Scenario: A change still open

- GIVEN issue #7, named by archived change A and by change B, not archived
- WHEN tend next runs on the repository
- THEN issue #7 stays open


### Requirement: Work found along the way is filed

When it publishes a head, the system shall open, as the account, one
unlabelled issue on the repository for each `Found:` line in the
`implementation.md` of the attempt's changes at that head, titled by the
line's first words and giving the line, the change and the pull request,
and never a second for a line it has filed.

#### Scenario: One line found

- GIVEN an implementer whose `implementation.md` holds `Found: \`ledger edit
  999\` prints a traceback; seen comparing it with delete`
- WHEN tend publishes the head
- THEN the repository has one new issue by the account with no label, whose
  body gives that line, the change's ID and the pull request's URL

#### Scenario: A later head

- GIVEN that attempt, after which a requested change makes a new head whose
  `implementation.md` holds the same line and one more
- WHEN tend publishes the new head
- THEN one more issue is opened, for the new line only

#### Scenario: Nothing found

- GIVEN an `implementation.md` with no `Found:` line
- WHEN tend publishes the head
- THEN no issue is opened


## Observed current behavior

Evidence, not agreement, from tend at 88f3c73:

- `tend status <repo>` prints a heading for each kind of thing: approved
  changes, cycles, attempts, proposal pull requests, implementation pull
  requests and requests (watch-and-status spec, "What waits for whom").
  A request, its change, the attempt and its pull request are four lines.
- An implementation's commit message ends with the work item's line and no
  closing keyword (publication spec, "One pull request, described by the
  commit message"), so a person closes the request after the merge.
- A change does not say which request it came from: `grove check` at Grove
  712fefd reports `requests` in a change's `.grove.yaml` as an unknown
  field.
- `/grove-implement` writes work it found outside the change as `Found:`
  lines in `implementation.md`, and tend files none of them.

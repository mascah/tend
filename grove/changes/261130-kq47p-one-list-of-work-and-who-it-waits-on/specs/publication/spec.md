# Changes to publication

The changes that change 261130-kq47p proposes to the requirements of
[publication](../../../../specs/publication/spec.md), as changes
261130-2f9vb and 261130-6mgx5 leave them. This is future work: nothing here
describes the target branch until the change is implemented and the
maintained spec is reconciled.

## ADDED Requirements

### Requirement: Work found along the way is filed

When it publishes a head, the system shall open, as the account, one issue
on the repository with no label for each `Found:` line in the
`implementation.md` of the attempt's changes as that head holds them,
titled by the line's first words and giving the whole line, the change and
the pull request; and it shall open no second issue for a line it has
filed, on that head or a later one.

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

## MODIFIED Requirements

### Requirement: One pull request, described by the commit message

When the branch has no pull request on GitHub in any state, the system shall
have the implementer write the squash commit message for the head to
`message-<head>` in the run folder, once per head, ending with the work
item's line (`Grove: <change ids>` for a cycle) and then, for each issue
of the repository that the attempt's changes name under `requests`, a line
`Closes #<n>`, or `Refs #<n>` where a change outside the attempt, not
archived on the target, names it too, and open one pull request onto the
target, titled by the
message's subject and described by its body; it shall look the pull request
up on GitHub on every run, never from memory, and never open a second.

#### Scenario: The pull request opens

- WHEN tend publishes a cycle's reviewed head
- THEN one pull request is opened onto `main` by the account, titled `Add the
  file` and described by `The project needed a file.` and `Grove:
  261015-c0000`, and the implementer was asked for the message once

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

#### Scenario: GitHub opened it but tend never heard back

- GIVEN `gh pr create` opened the pull request and then failed
- WHEN tend runs again
- THEN the rerun opens no second pull request, posts the head's review and
  asks for no second message

#### Scenario: A repeated run

- GIVEN a published attempt whose description a person has replaced
- WHEN the owner runs tend again with no new commit
- THEN no second pull request is opened, the description stays the person's,
  no second message is asked for and the head gets no second review

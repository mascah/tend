# Changes to work-items

The changes that change 261130-6mgx5 proposes to the requirements of
[work-items](../../../../specs/work-items/spec.md). This is future work:
nothing here describes the target branch until the change is implemented
and the maintained spec is reconciled.

What is left of this capability is how tend reaches Jira for requests:
"Jira projects are mapped to repositories", "Jira credentials stay off the
command line" and "A Jira description as text" stay as they are.

## REMOVED Requirements

### Requirement: Not in a repository with Grove

tend builds no issue directly in any repository, so there is nothing to
refuse only where Grove is. The attempts change spec's "Exit statuses" says
what `tend <repo> issue-<n>` now does.

### Requirement: Approved by tend-build, done when closed or merged

Direct issue builds go: they double the attempt logic for repositories
without Grove, which the owner gave up.

### Requirement: The issue is the scope

Direct issue builds go. A request reaches an agent only through `tend
propose`, as the intake spec says.

### Requirement: An issue's attempt is named by it and its repository

Direct issue builds go, and with them an attempt named by an issue.

### Requirement: The commit message names the issue

Direct issue builds go. A proposal's commit still ends `Refs #<n>` or `Refs
<KEY>`, and tend still comments a proposal's pull request on a Jira issue,
as the intake spec says.

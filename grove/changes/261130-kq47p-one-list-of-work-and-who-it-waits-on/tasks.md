# Tasks

## T-01 — A drafted change names its request

Result: `tend propose` has the drafter name the request's URL under
`requests` in the change, and opens no pull request for a draft that does
not.

Files:
- `intake.go`
- `intake_test.go`
- `flows/prompts/draft.md`
- `flows/prompts/follow.md`

Acceptance:
- Each scenario of the work change spec's "A draft names its request"
  passes as a test, and the maintained intake spec's "Draft, commit and
  open the proposal" scenarios still pass.
- The Grove release this was built against is recorded for the reviewer.

## T-02 — The pull request closes the requests its changes name

Result: an implementation's commit message ends with a `Closes #<n>` line
for each issue of the repository its changes name.

Files:
- `publication.go`
- `publication_test.go`
- `attempt.go`
- `worktree.go`
- `worktree_test.go`
- `flows/prompts/implement-grove.md`

Acceptance:
- Each scenario of the work change spec's "The pull request closes the
  requests its changes name" and "tend closes a request once its changes
  are archived" passes as a test, and the maintained
  publication spec's "One pull request, described by the commit message"
  scenarios still pass.

## T-03 — Found lines are filed

Result: publishing a head opens one unlabelled issue for each `Found:`
line not yet filed.

Files:
- `found.go`
- `found_test.go`
- `publication.go`
- `testdata/bin/gh`

Acceptance:
- Each scenario of the work change spec's "Work found along the way is
  filed" passes as a test.

## T-04 — The work view

Result: `tend status <repo>...` joins requests, changes, attempts, pull
requests and decisions into work items and prints them by who each waits
on, as text or as JSON.

Files:
- `work.go`
- `work_test.go`
- `status.go`
- `status_test.go`
- `main.go`

Interfaces: the work item type and the function that builds the items of a
repository from one observation, which `tend status` prints and `tend
watch` may later read; `tend status [--json] <repo>...`.

Constraints: the view is computed on each run and written nowhere.

Acceptance:
- Each scenario of the work change spec's "One list of work", "Waiting
  for you", "Waiting for tend, GitHub or other work", "What a line gives",
  "The list as JSON" and "A repository whose GitHub cannot be read" passes
  as a test.
- `tend status <repo> <item>` behaves as before.

## T-05 — The guides show the one list

Result: the guides and README describe work items, the four headings,
`--json`, several repositories, `requests` and `Closes`, and that found
work is filed.

Files:
- `guide/run.md`
- `guide/commands.md`
- `guide/glossary.md`
- `guide/concepts/watch.md`
- `guide/concepts/intake.md`
- `guide/concepts/publication.md`
- `README.md`

Acceptance:
- `guide/commands.md` gives `tend status [--json] <repo>...` and the JSON
  fields the spec names.
- `guide/glossary.md` defines a work item.
- `guide/concepts/publication.md` says GitHub closes a request at a merge
  into the repository's default branch, with closing issues from pull
  requests left on, and that tend closes one GitHub left open once every
  change that names it is archived.
- No guide or README sentence describes the per-kind headings this change
  removes, or says a person closes a request after its change lands
  without that condition.

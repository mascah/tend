# Tasks

## T-01 — Land by asking GitHub to merge

Result: at `land` tend asks GitHub to squash-merge the pull request once
the target's rules are met, merges the target in when the candidate is
behind, reads checks for the `failed` outcome, and gives up its turn for a
candidate that waits for an approval.

Files:
- `landing.go`
- `landing_test.go`
- `testdata/bin/gh`

Interfaces: `landStep` keeps its outcomes `ok`, `conflict` and `failed`.
`passed` is no longer read at `land`. `hold` and `carry` are removed;
`carried` and `cleanMerges` stay for "The verdict carries across a clean
merge".

Constraints: tend makes no merge call of its own. The push of a merge of
the target is never forced.

Acceptance:
- Each scenario of the landing change spec's "Land only an open pull
  request", "GitHub merges the pull request", "A candidate that waits for
  approval holds up no other", "The verdict carries across a clean merge"
  and "Checks decide" passes as a test.
- The maintained landing spec's "One landing at a time" and "The target is
  merged in" scenarios still pass.
- No test or code path sets a `tend/review` status or reads a protected
  path at `land`.

## T-02 — Publish a review and no status, and read approval from GitHub

Result: `publish` posts each verdict as a comment review with no commit
status, gives `approved` from GitHub's review decision, and `tend watch`
runs again an attempt whose pull request GitHub reports approved.

Files:
- `publication.go`
- `publication_test.go`
- `watch.go`
- `watch_test.go`
- `testdata/bin/gh`

Interfaces: `approved` reads the pull request's review decision.
`approvedOn` and `markDraft` are removed. `writer` stays, used by
`requested` only. `preflight` reads each account `gh` holds.

Acceptance:
- Each scenario of the publication change spec's "A review for each
  reviewed head", "Publish only to listed origins, as their account" and
  "Checks are waited for before a person is asked" passes as a test.
- Each scenario of the landing change spec's "A person's approval is an
  outcome of publishing" passes as a test.
- Each scenario of the watch-and-status change spec's "Watch runs an
  approved attempt again" passes as a test.
- Each scenario of the credentials change spec's "Watch refuses a runner
  that holds an administrator's token" passes as a test.
- The maintained publication spec's "Requested changes are acted on once"
  scenarios still pass.
- What GitHub's review decision reads where the target requires no
  approving review is recorded for the reviewer, with how it was checked.

## T-03 — The flow file names no protected paths

Result: the flow file has no `protect`, tend's default list is gone, and
`tend flow` prints none.

Files:
- `flow.go`
- `flow_test.go`
- `flow_load.go`
- `tend/flow.yaml`

Acceptance:
- A flow file that holds `protect` makes tend exit 3 before any agent
  starts, with one sentence naming `tend/flow.yaml` and `protect` and
  saying protected paths are the repository's rule on GitHub.
- `tend flow <repo>` prints no `protect`, with or without a flow file.
- The comment at the top of `tend/flow.yaml` says nothing that this change
  makes false.

## T-04 — Proposals get no status

Result: `tend propose` sets no `tend/review` status on a proposal pull
request, whatever its head changes.

Files:
- `intake.go`
- `intake_test.go`

Interfaces: `vouch`, `vouchOpen` and `notDocs` are removed.

Acceptance:
- A pass of `tend propose` that opens a proposal, or finds an open one
  with no status, sets no commit status.
- The maintained intake spec's other scenarios still pass.

## T-05 — The guides say what GitHub must require

Result: the setup guide gives the ruleset and repository settings tend
relies on, and no guide describes a status, a hold or a merge call that
tend no longer makes.

Files:
- `guide/setup.md`
- `guide/run.md`
- `guide/flows-reference.md`
- `guide/glossary.md`
- `guide/built-vs-planned.md`
- `guide/concepts/landing.md`
- `guide/concepts/publication.md`
- `guide/concepts/intake.md`
- `README.md`

Acceptance:
- `guide/setup.md` gives, for the target branch: a pull request required,
  one approval, stale approvals dismissed, approval of the most recent
  push, `check` required from GitHub Actions, and the branch up to date,
  with the owner the only bypass; and for the repository: auto-merge
  allowed, squash only, squash commits taking the pull request's title and
  description, and Actions not allowed to approve pull requests where
  nothing needs it.
- It says every check whose failure must hold a merge back is required
  in the ruleset, since GitHub merges once the required ones pass.
- `guide/setup.md` and the README say a machine that runs `tend watch`
  signs in to `gh` as the publishing account alone, that `tend watch`
  refuses otherwise, and that the owner's account beside it is for a
  machine a person is at; neither says to sign the bot in beside the
  owner's account without saying so.
- It says an approval survives a clean merge of the target into the head,
  where it said the opposite.
- It says the ruleset must stop requiring `tend/review` when a repository
  moves to this version.
- No guide or README sentence says tend sets `tend/review`, holds a
  protected path or merges a pull request itself.

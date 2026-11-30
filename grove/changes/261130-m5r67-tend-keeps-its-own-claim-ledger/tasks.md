# Tasks

## T-01 — The ledger on tend/runs

Result: tend can add a claim record and a release record to `tend/runs`
with a compare-and-swap push, and read which attempts are in flight.

Files:
- `ledger.go`
- `ledger_test.go`

Interfaces: a claim that takes the piece, its changes, the commit and the
caller's attempt ID, and gives one of claimed, refused with a sentence, or
failed; a release that takes an attempt ID and a reason; and a read that
gives the attempts in flight with their claim records.

Constraints: no read or write of `grove/runs`. A lost push is read again
and decided again, never forced.

Acceptance:
- Each scenario of the ledger change spec's "The claim ledger" and "One
  claim wins" passes as a test.
- A claim repeated with an attempt ID the ledger already holds adds no
  record and gives that record.

## T-02 — What may be claimed, read at a commit

Result: tend decides whether a piece may be claimed from what Grove holds
at a named commit and from the ledger, and no longer fast-forwards the
local target.

Files:
- `ledger.go`
- `ledger_test.go`
- `main.go`
- `attempt_test.go`

Interfaces: tend's verdict on a piece, as a sentence or nothing, used by
T-03 and T-05. `syncTarget` is removed.

Acceptance:
- Each scenario of the ledger change spec's "A piece is claimed only when
  Grove holds it ready", "A piece that overlaps one in flight is not
  claimed", "A refused claim says why", "tend names the commit Grove
  reads" and "tend moves no branch it did not make" passes as a test.
- The Grove release this was built against, and how tend names a commit to
  it, are recorded for the reviewer.

## T-03 — An attempt claims and carries on through the ledger

Result: `tend <repo> <piece>` records its attempt ID, claims in the
ledger, makes its worktree on `grove/<attempt ID>` from the claim's
commit, and carries on its attempt in flight on a rerun, with no `grove
claim` and no temporary branch.

Files:
- `attempt.go`
- `attempt_test.go`
- `worktree.go`
- `scenario_test.go`

Acceptance:
- Each scenario of the ledger change spec's "A claim is recorded before
  anything it leads to" and "A lost worktree is made again from the
  attempt's branch", and of the attempts change spec's four requirements,
  passes as a test.
- No test stand-in or code path runs `grove claim`.
- That `/grove-implement --runner <id>` builds on a branch Grove did not
  claim is recorded for the reviewer, with how it was checked.

## T-04 — Release an attempt that ends

Result: an attempt whose pull request is merged or closed, or whose
changes the target holds archived, is released as tend tidies, and a
person can release one with `tend release <repo> <attempt ID>`.

Files:
- `ledger.go`
- `main.go`
- `worktree.go`
- `worktree_test.go`
- `ledger_test.go`
- `watch.go`
- `watch_test.go`
- `publication.go`
- `publication_test.go`

Interfaces: the command `tend release <repo> <attempt ID>`, exiting 0 once
released and 3 when the ledger holds no such attempt in flight.

Acceptance:
- Each scenario of the ledger change spec's "An attempt that ends is
  released", "A person releases an attempt", "A released attempt reserves
  nothing", "A released attempt publishes nothing more" and "Watch starts
  again nothing a person closed" passes as a test.

## T-05 — Watch and status give tend's verdict

Result: `tend status <repo>` and `tend watch` decide what would be claimed
and what is in flight from the ledger and from Grove at origin's target.

Files:
- `watch.go`
- `watch_test.go`
- `status.go`
- `status_test.go`

Acceptance:
- Each scenario of the watch-and-status change spec's four requirements
  passes as a test.
- No pass of `tend watch` moves a local branch.

## T-06 — The guides, and the Grove that CI installs

Result: the guides and README describe tend's ledger and `tend release`,
and CI installs a Grove release that reads at a named commit.

Files:
- `guide/run.md`
- `guide/commands.md`
- `guide/glossary.md`
- `guide/setup.md`
- `guide/concepts/`
- `README.md`
- `.github/workflows/ci.yml`

Acceptance:
- `guide/commands.md` gives `tend release` with its exit statuses.
- No guide or README sentence says Grove records the claim, that tend runs
  `grove claim`, or that `grove claim --retry` frees an attempt.
- A guide says a change claimed with `grove claim` is not seen by tend.
- `.github/workflows/ci.yml` installs the Grove release T-02 names.

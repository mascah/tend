# Tasks

## T-01 — The record

Result: a run has one `record.json`, typed in Go, replaced whole by the
tend that holds the run's lock, and rebuilt from the branch, the pull
request and the ledger when it is missing after a publish.

Files:
- `record.go`
- `record_test.go`

Interfaces: the record type with its asks, accepted results, followed
outcomes, pull request, decision and ending; load, save and rebuild.

Constraints: the record holds nothing Git, GitHub, Grove or an agent's
session can be asked again.

Acceptance:
- Each scenario of the record change spec's "One record for each run",
  "The record holds what tend did", "The record stores nothing that can be
  asked again", "The record can be rebuilt" and "A rebuilt record holds its
  limits as used" passes as a test.

## T-02 — Read, decide, act

Result: a build run reads Git, GitHub, Grove and its agents into one
snapshot, decides one action from the flow, the record and the snapshot
with code that runs nothing and reads nothing, and acts on it, writing the
record before anything that cannot be repeated. The marker files, the
replay from the flow's first step and the package-level run state are
gone.

Files:
- `observe.go`
- `decide.go`
- `decide_test.go`
- `act.go`
- `main.go`
- `attempt.go`
- `flow_run.go`
- `publication.go`
- `landing.go`
- `worktree.go`
- `attempt_test.go`
- `flow_test.go`
- `publication_test.go`
- `landing_test.go`
- `scenario_test.go`

Interfaces: `observe` gives a snapshot or an error; `decide` takes the
flow, the record and the snapshot and gives one of a closed set of
actions (prompt a step, wait for an agent, wait for checks, wait for a
turn to land, publish, ask GitHub to merge, retry later, ask the owner,
end); `act` carries one out.

Constraints: the deciding code imports nothing that runs a command or
reads a file, and a test checks that. `stop()` exits from no place but
`main`.

Acceptance:
- Each scenario of the record change spec's "A read that fails is tried
  again", "A read that keeps failing ends the run" and "A refusal is not a
  failed read", and of the attempts change spec's three requirements,
  passes as a test.
- Each scenario of the review change spec's three requirements, and of
  the publication change spec's two requirements, passes as a test.
- Tests of `decide` cover each action without starting a process.
- Every scenario of the maintained attempts, flows, review, publication
  and landing specs that this change does not modify still passes, as
  changes 261130-2f9vb and 261130-m5r67 leave them.

## T-03 — A run keeps its flow, and a result is fixed once accepted

Result: a run reads the flow and prompts once, keeps them in `def/`, and
uses them on every later run; a result file counts only if written after
its ask, and tend uses an accepted one only while its hash holds.

Files:
- `flow_load.go`
- `flow.go`
- `flow_run.go`
- `flow_test.go`
- `status.go`

Acceptance:
- Each scenario of the flows change spec's three requirements, and of the
  record change spec's "A run keeps the flow it began under", "A result
  counts only if written after its ask", "An accepted result is fixed" and
  "Status says when the target's flow has changed", passes as a test.
- `tend flow <repo>` still prints the flows a new run would begin under.

## T-04 — Decisions the owner answers on GitHub or at the runner

Result: a run that stops for a person opens one issue, a build or a
draft alike, and the owner answers by closing it or with `tend answer`.

Files:
- `decision.go`
- `decision_test.go`
- `main.go`
- `watch.go`
- `testdata/bin/gh`

Interfaces: the command `tend answer <repo> <item> go|leave`, exiting 0
once answered and 3 when no decision is open for the item.

Acceptance:
- Each scenario of the decisions change spec's seven requirements passes
  as a test.

## T-05 — Proposal drafts on the same record

Result: `tend propose` drafts each request as a run with a record under
`TEND_STATE/runs/`, through the same read, decide and act as a build, and
nothing reads or writes `TEND_STATE/intake/`.

Files:
- `intake.go`
- `intake_test.go`
- `jira.go`
- `jira_test.go`
- `request.go`

Acceptance:
- Each scenario of the intake change spec's three requirements passes as
  a test.
- Every scenario of the maintained intake spec that this change does not
  modify still passes, reading the intake folder as the draft's run
  folder.

## T-06 — Status and watch read the record

Result: `tend status` prints what a run would do next without acting,
lists the decisions waiting for the owner first, and `tend watch` reads
answers, runs again a run that exited 5 and leaves a finished run alone.

Files:
- `status.go`
- `status_test.go`
- `watch.go`
- `watch_test.go`
- `worktree.go`
- `worktree_test.go`

Acceptance:
- Each scenario of the watch-and-status change spec's five requirements,
  and of the record change spec's "Status decides as a run would", "Watch
  runs again a run that could not read" and "A finished run says how it
  ended", passes as a test.

## T-07 — Headless by default, and no direct issue builds

Result: agents run headless unless `TEND_TERMINAL` names Herdr or rex, a
stop headless tells no terminal, and `tend <repo> issue-<n>`, `tend <repo>
<KEY>` and the `tend-build` label are gone.

Files:
- `terminal.go`
- `terminal_test.go`
- `headless.go`
- `headless_test.go`
- `herdr.go`
- `rex.go`
- `attempt.go`
- `request.go`
- `jira.go`
- `flows/prompts/implement-issue.md`
- `flows/build.yaml`

Acceptance:
- Each scenario of the terminals change spec's four requirements passes
  as a test, and the maintained terminals spec's "Telling a person"
  scenarios still pass.
- The attempts change spec's scenario "An issue named" passes.
- No code path reads the `tend-build` label or makes a `tend/build-`
  branch.
- The maintained work-items spec's Jira scenarios still pass.

## T-08 — The guides say what tend keeps and how to answer it

Result: the guides and README describe the record, exit status 5,
decisions and `tend answer`, headless as the default with Herdr and rex
by name, and no direct issue builds.

Files:
- `guide/run.md`
- `guide/commands.md`
- `guide/glossary.md`
- `guide/setup.md`
- `guide/flows-reference.md`
- `guide/built-vs-planned.md`
- `guide/concepts/`
- `README.md`

Acceptance:
- `guide/concepts/tend-state.md` lists what a run folder holds: the
  record, `def/` and the agents' result files.
- `guide/commands.md` gives `tend answer` and exit status 5.
- No guide or README sentence names a marker file this change removes,
  `TEND_STATE/intake/`, `tend-build`, or deleting a file to have a step
  asked again.
- A guide says attempts begun under tend 0.7 are finished or closed before
  this version runs.

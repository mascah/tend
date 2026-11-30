# One record for each run, read before tend decides and written before it acts

## Problem

tend's state is implicit. The design review counted it
(docs/work/261126-design-review/evidence.md at 88f3c73, section 5):

- About 25 kinds of marker file in a run or intake folder, with no index,
  beside Git, GitHub and the agent's own state.
- Every run starts at the flow's first step and works out again what each
  step did (`walkFlow`, flow_run.go).
- About 40 package-level variables hold a run's state, and `stop()` exits
  the process from 106 places, so a decision cannot be tested without
  running the program. The tests are 3,753 lines that spawn the binary.

The review traced half of an outside review's findings to this root, and
two gaps that cost the owner attention: a failed read of GitHub or Git
became a wait for a person, and nothing recorded a decision waiting for the
owner.

Tend 0.7.0 patched the symptoms on the old core (pull request #61): agents
run headless, a failed read is retried, and a stop opens a GitHub issue
the owner answers by closing it. None of that is in the maintained specs,
and the core under it is unchanged.

Two more things from the review belong here. Issue builds and Grove
builds double the attempt logic (section 4, gap 7). And a verdict for a
head is taken wherever it is found, so one written before the reviewer
was asked would count (section 2, finding 4).

## Intended outcome

A run is one build attempt or one proposal draft. Each has one record,
`record.json` in its run folder, written by the one tend that holds its
lock and replaced whole. It holds only what tend itself did: what it
asked and of whom, which results it accepted, which outcome it followed,
the pull request it opened, the decision it asked. What Git, GitHub,
Grove or an agent can answer is read on every run and never stored.

Each run reads first, then decides, then acts. The decision is one of a
fixed set of actions and reads nothing itself, so `tend status` can print
what tend would do next without doing it.

- After a head is published, deleting the run folder loses nothing: the
  next run rebuilds the record from the branch, the pull request and the
  ledger.
- A read that keeps failing ends the run with exit status 5 and asks no
  one. `tend watch` tries again.
- What waits for the owner is a decision: one GitHub issue, answered by
  closing it or by `tend answer` at the runner. `tend status <repo>`
  lists the open ones.
- A run keeps the flow and prompts it began under.
- A result counts only if it was written after its step was asked, and
  tend keeps the hash of what it accepted.
- Proposal drafts run on the same record. `TEND_STATE/intake/` goes.
- Agents run headless unless the person running tend chooses Herdr or
  rex, which stay.
- `tend <repo> issue-<n>` and the `tend-build` label go.

## Scope

### In scope

- The record, the run folder and what tend keeps in them.
- Reading, deciding and acting as separate parts of tend, for build and
  proposal runs, and `tend status` printing the decision.
- Exit status 5.
- Decisions: the issue tend opens, the two ways to answer it, and their
  place in `tend status`.
- The flow and prompts a run began under.
- Headless agents as the default, written into the terminals spec, with
  Herdr and rex kept.
- Removing direct issue builds.
- The guides and README where this makes them false.

### Out of scope

- The work view that joins requests, changes, attempts and pull requests
  in `tend status` (change 261130-kq47p).
- A terminal interface or dashboard over the record. The review's thread 5.
- A spend cap, and repair bounded by progress and budget in place of a
  count.
- Migrating runs begun under tend 0.7. They are finished or closed first.
- Changing what the built-in flows do: their steps, the review and its one
  repair, intake's cap.

## Decisions

- **tend keeps one record per run of a flow, build or propose, with one
  writer, holding past-tense facts only tend knows; the loop is observe,
  decide, act, with a pure decide; a failed observation is a retry, never
  a human wait; after publish the record can be rebuilt from the branch,
  the pull request and the ledger, and a test proves it.** The owner said
  yes on 2026-11-26, recorded in section 14.2, decision 2, of the design
  review's thread 1.
- **A decision is its own record, and the queue is the open decisions.**
  Section 14.4, point 2, which the owner accepted.
- **It does not matter if existing flow files break.** The owner, asked on
  2026-11-29 whether to keep the flow file's format unchanged: "It doesn;t
  matter if existing flow files break". So this change keeps the format
  where nothing calls for a change and is free to change it where
  something does.
- **A run keeps the flow and prompts it began under.** The owner: "I think
  yes". Given up, as the question said: a fix to the flow reaches only
  runs started after it.
- **A read that keeps failing ends the run with a new exit status, 5, and
  asks the owner nothing.** The owner: "yes".
- **`tend propose` moves onto the same record in this change.** The owner:
  "yes".
- **Herdr and rex stay.** The owner: "I don't want to remove Herdr and rex
  - I feel like they are UI's that I want to be able to use to manage
  things in tend. Not everything has to be coordinated through a comment
  in github and that will slow me down a lot." This amends the review's
  thread 2, which had them go.
- **A stuck step is asked again by answering its decision, not by deleting
  a file.** The owner: "Dont love this but fine." With the sentence above,
  this change adds an answer at the runner beside closing the issue.
- **Direct issue builds go.** Asked on 2026-11-29 whether to drop `tend
  <repo> issue-<n>` and the `tend-build` label, giving up building in
  repositories without Grove, the owner answered "yes".
- **No migration.** The owner: "yes".
- **Accepted from a review on 2026-11-29 (the owner: "ok"):**
  - A rebuilt record takes the target's flow as it then is and holds every
    limited step as used, so a lost run folder leads to no extra repair.
    The review proposed publishing the record with the pull request;
    this is smaller.
  - A verdict tend accepted that no longer has its hash stops for a
    person, where the review spec had the head reviewed again, and a stuck
    repair is asked again by answering its decision, where it said to
    delete `repair-asked`.
  - A ledger push that origin refuses because the branch moved is tried
    again and is not a refusal that stops for a person.
  - "New work starts from origin's target" covers new attempts only.

## Open questions

None must be answered before review.

1. **Is `tend answer <repo> <item> go|leave` the right command for an
   answer at the runner?** Any process of the runner's OS user can run it,
   an agent included. Recommended: yes, and accept that. An answer only
   has a stuck step asked once more or leaves the attempt alone; what may
   merge is GitHub's rule, which no answer touches. Decides T-04.
2. **Does the flow file's format change?** Recommended: no. The owner
   allows a break, and nothing here needs one: a step still names its
   result as `commit`, `file <name>` or `verdict <name>`, and the name is
   still a file in the run folder. Decides T-03.
3. **What does `tend status` say when the target's flow has changed since
   a run began?** Recommended: one line saying the run uses the flow it
   began under and that the target's differs. It changes nothing else.
   Decides T-03.
4. **What does a result file found before its step is asked become?**
   Recommended: tend sets it aside under a name that says so and asks the
   step, as it sets aside a rejected verdict today. Decides T-03.
5. **How long does a failing read retry before exit 5?** Tend 0.7.0 tries
   six times, doubling from 15 seconds. Recommended: keep that. Decides
   T-02.
6. **Which Go package layout holds reading, deciding and acting?**
   Recommended: the implementer's choice, held to one rule the tests can
   check: the deciding code imports nothing that runs a command or reads a
   file. Decides T-02.
7. **Routine choices** inside this approach, such as the record's field
   names and the wording `tend status` prints for each action, are the
   implementer's.

## Related documents

- Requirements: [record](specs/record/spec.md),
  [attempts](specs/attempts/spec.md),
  [flows](specs/flows/spec.md), [decisions](specs/decisions/spec.md),
  [terminals](specs/terminals/spec.md),
  [work-items](specs/work-items/spec.md), [intake](specs/intake/spec.md),
  [publication](specs/publication/spec.md),
  [review](specs/review/spec.md),
  [watch-and-status](specs/watch-and-status/spec.md)
- Tasks: [tasks.md](tasks.md)

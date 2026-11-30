# tend keeps its own claim ledger

## Problem

An attempt has two owners. Grove records its start with `grove claim`,
tend runs its life, and nobody records its end. The design review
reproduced what follows from that on Grove `3cfd2ef`
(docs/work/261126-design-review at 88f3c73):

- **A claim whose attempt ended without landing stays in flight.** After
  a pull request is closed and tend tidies its worktree, the change is
  not claimable, a second claim is refused, and every change that shares
  a file with it waits. Only `grove claim --retry` by hand clears it
  (thread-1-state-model.md, section 14.1).
- **`grove claim` moves the owner's local target.** It leaves a staged
  deletion in a checked-out target, and on a clean runner it leaves the
  checkout dirty so that tend stops seeing newly approved work
  (evidence.md, sections 3.1 and 3.2).
- **A failed setup leaves a recorded claim.** Grove pushes the record
  before it makes the branch, and tend makes its run folder only after
  the claim (evidence.md, section 3.3).
- **Overlap is computed against today's plan**, not the plan the
  in-flight attempt was claimed at, and `--retry` skips every refusal,
  overlap with other work included (section 14.1; read, not reproduced).

Each fix the review first planned was a change to Grove's claim made for
tend's sake. The owner then decided the ledger is tend's.

## Intended outcome

tend keeps the claims of a repository itself, on the branch `tend/runs`,
and Grove's `claim` is no longer called.

- A claim is one record pushed with compare-and-swap, written after tend
  has recorded its intent and before it makes a worktree. A kill at any
  point leaves either no claim or one tend finds again.
- An attempt that ends is released by a record that names it: when its
  pull request is merged or closed, or when a person runs `tend release`.
  A released attempt reserves nothing.
- tend decides what may be claimed from what Grove holds at the commit it
  fetched, and reads each in-flight attempt's plan at that attempt's own
  claim commit.
- tend moves, fast-forwards and checks out no branch it did not make.
- `tend status` and `tend watch` give tend's verdict on what would be
  claimed.

## Scope

### In scope

- The ledger on `tend/runs`: claim and release records, and how they are
  written.
- What tend refuses to claim, and the sentence it gives.
- Carrying on an attempt, and claiming one, without `grove claim`.
- `tend release <repo> <attempt>`.
- Reading Grove at a named commit, and removing the fast-forward of the
  local target.
- `tend status` and `tend watch` reading the ledger.

### Out of scope

- Changes to Grove. This change needs a Grove release that reads at a
  named commit and whose project value gives, for each change, the files
  its tasks name and whether it is approved and waits on nothing, without
  reference to Grove's own claims. That is proposed in Grove's
  repository as change 261130-3fam2
  ([mascah/grove#210](https://github.com/mascah/grove/pull/210)).
  Removing `grove claim` from Grove follows there.
- Claims made with `grove claim`. tend does not read `grove/runs`.
- A command for a person to claim a change they build by hand.
- Several changes claimed as one attempt without a cycle.
- The run record and the loop (change 261130-6mgx5) and the work view
  (261130-kq47p).
- The name of an attempt's branch, which stays `grove/<attempt ID>`.

## Decisions

- **The claim ledger moves from Grove to tend.** The owner, asked on
  2026-11-29 to move it and so amend the review's thread 1: "Yes".
  Recorded in section 20.10 of the design review's thread 10. Reason:
  five of the six changes thread 1 asked of Grove's claim become code
  tend owns, and Grove gets smaller.
- **A new ref, `tend/runs`, and tend ignores `grove/runs`.** Asked on
  2026-11-29, the owner answered "yes". Given up, as the question said: a
  change claimed by hand with `grove claim` is invisible to tend.
- **The ledger gets a release record naming the attempt; the caller
  supplies the attempt ID; overlap is read at each in-flight attempt's
  own claim commit.** The owner said yes to these on 2026-11-26, recorded
  in section 14.4 of thread 1.
- **Reads take a commit, and tend touches no one's checkout.** Section
  14.2, decision 1, of thread 1.
- **No migration.** Asked on 2026-11-29, the owner answered "yes":
  attempts begun under tend 0.7 are finished or closed first.
- **Accepted from a review on 2026-11-29 (the owner: "ok"):**
  - tend reads the ledger before it fetches the target, so a piece
    released as merged is never claimed from an older fetch.
  - Any runner releases an attempt whose pull request is merged or closed
    or whose changes are archived, so a runner that is away holds up no
    one; each tidies only its own worktrees.
  - `tend release` refuses an attempt whose pull request is open, or that
    a tend or an agent on this runner is working on. It does not refuse
    another runner's attempt, which is how a runner that died is recovered
    from; a running tend reads the ledger before it publishes and stops if
    its attempt was released.
  - An attempt's agents read Grove at its claim commit.
  - A worktree made again keeps the attempt's local branch where it
    exists.

## Open questions

None must be answered before review. The first blocks the build.

1. **How does tend name a commit to Grove?** The review wrote `grove
   changes --json --at <commit>`. Grove's proposal (mascah/grove#210)
   names it with an environment variable instead: with
   `GROVE_AT=<commit>` every Grove command but `claim` reads at that
   commit, so tend sets it for its own reads and for each agent it
   starts: to the target's commit as just fetched when it decides what may
   be claimed, and to an attempt's claim commit for that attempt's agents.
   The same proposal gives each task's `files`, each change's
   `capabilities` and each cycle's `ready` in the JSON. Recommended: use
   them as proposed. T-02 and T-03 are blocked until a Grove release has
   them.
2. **Does `/grove-implement --runner <id>` build an approved change on a
   branch Grove did not claim?** Not tested. `grove instructions
   implement` reads no attempt record (`internal/cli/instructions.go`,
   mascah/grove at 712fefd), so nothing suggests it would not.
   Recommended: one real run
   settles it before T-03; if Grove needs its own claim there, removing
   that need is part of Grove's change. Decides T-03.
3. **When is an attempt released without a person?** Recommended: when
   tend finds its pull request merged or closed, on any run or watch
   pass, as it tidies. An attempt that stopped for a person stays in
   flight: that is how a parked attempt keeps its reservation. Decides
   T-04.
4. **How is a record stored?** Recommended: one commit on `tend/runs` for
   each record, its message the record as JSON, as Grove's ledger does
   now. Decides T-01.
5. **Who moves the Grove version CI installs?** `.github/workflows/ci.yml`
   pins it, and the publishing account cannot push a workflow edit.
   Recommended: the owner pushes that one line. Decides T-06.
6. **Routine choices** inside this approach, such as the fields of a
   record beyond those the spec names and the wording of a refusal, are
   the implementer's.

## Related documents

- Requirements: [ledger](specs/ledger/spec.md),
  [attempts](specs/attempts/spec.md),
  [watch-and-status](specs/watch-and-status/spec.md)
- Tasks: [tasks.md](tasks.md)

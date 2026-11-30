# GitHub authorizes and merges; tend only asks it to

## Problem

tend decides who may merge, and it runs as the same OS user as the agents
it supervises. The design review checked what that is worth
(docs/work/261126-design-review/thread-3-authorization.md at 88f3c73,
sections 18.1 and 18.5):

- `tend/review` is a commit status the publishing account posts. Every
  agent on the runner can read that account's token and post the same
  status in one API call. A required check with no source pinned accepts
  it (sandbox test 3).
- The protected-path hold (`hold` in landing.go at 88f3c73) and the
  approval read (`approved`, `approvedOn` and `writer` in publication.go)
  are decided by tend, so they bind only an agent that does not look for
  the token.
- The rule is bypassed in practice. Seven of the nine merged pull requests
  the bot opened carry no `tend/review` at all.
- `land` holds the repository's landing lock while it polls GitHub for up
  to four hours, then makes the merge call itself and parses GitHub's
  refusal (landing.go, `landStep`).

The same sandbox showed GitHub already does the work. A required approving
review from someone who did not push the head cannot be given by the bot
(tests 4 and 5). GitHub keeps an approval across a clean merge of the
target and dismisses it for anything else (tests 12 to 14). With auto-merge
enabled, GitHub merges once the rule is met (test 16).

## Intended outcome

tend holds no authorization. What must be true before a merge is a rule on
GitHub, which the owner sets, and tend only asks GitHub to merge.

- tend posts no `tend/review` status, on an implementation or a proposal.
  The reviewer's verdict is still posted as a comment review.
- tend reads no protected paths. The flow file's `protect` goes.
- A person's approval is what GitHub's review decision says, not what tend
  works out from each review's author.
- At `land`, tend asks GitHub to squash-merge the pull request once its
  rules are met, and merges the target into the candidate when it is
  behind. GitHub makes the merge.
- A candidate that waits for an approving review does not hold up the
  candidates behind it.
- The setup guide gives the ruleset and repository settings this relies
  on.

## Scope

### In scope

- `land`: asking GitHub to merge, the merge of the target, reading checks
  for the `failed` outcome, and not waiting on a person.
- `publish`: the comment review without a status, and `approved` read from
  GitHub's review decision.
- Removing the protected-path hold and `protect` from the flow file.
- Removing the `tend/review` status on proposal pull requests.
- `tend watch` running again an attempt that waited at `land` for an
  approval.
- `tend watch` refusing to start on a runner where `gh` holds a token of
  any account but the publishing one, or where that account administers
  the repository.
- `publish` no longer making a failed head's pull request a draft.
- The guides, the README and tend's own flow file where this makes them
  false, and the ruleset in `guide/setup.md`.

### Out of scope

- Applying a ruleset or changing a repository's settings. The owner does
  that: the publishing account cannot, and must not be able to. On
  `mascah/tend` the ruleset requires `tend/review` today, so it has to
  change when this lands, or every pull request waits on a status nothing
  posts.
- CODEOWNERS for protected paths, and a hosted gate that approves without
  the owner. The review calls these Stage 2 and defers them.
- The reviewer and its one repair. They stay, as advice that drives the
  repair.
- tend's own claim ledger (change 261130-m5r67), the run record and loop
  (261130-6mgx5) and the work view (261130-kq47p). They are separate
  changes that follow this one.
- The refusal to run when the bot's token has `workflow` scope. Tend 0.7.0
  has it.

## Decisions

- **tend holds no authorization; the authorizing act is a required
  approving review from someone who did not push the head, with `check`
  pinned to GitHub Actions; `tend/review` is no longer required.** The
  owner decided this on 2026-11-26, recorded in section 18.6, item 1, of
  the design review's thread 3. Reason: a gate authorizes only when the
  agents' OS user cannot read the credential that satisfies it.
- **`land` is two acts: enable auto-merge, and merge the target into the
  candidate at the front when it is behind.** Section 18.6, item 4.
  Reason: the lock across polling, the merge call and the parsing of
  GitHub's refusal go.
- **`hold`, the `protect` list, `vouch`, `notDocs`, the `tend/review`
  posts and `passed` as a landing guard go.** Section 18.6, "Stage 1 as it
  now stands".
- **This is the first of four changes that rewrite tend's core, and it
  lands alone.** Asked on 2026-11-29 whether to split the rewrite into
  four changes in this order, the owner answered "yes". Reason given in
  the question: this one is mostly deletion, so the rest carry less.
- **No migration.** Asked whether attempts begun under tend 0.7 are
  finished or closed first, with no migration, the owner answered "yes".

- **The runner holds the publishing account's credential alone, and
  `tend watch` refuses when `gh` holds a token that administers the
  repository.** Section 18.4, item 2, which section 18.6, item 1, accepts.
  The first draft of this change left it out; a review on 2026-11-29 found
  that, and the owner answered "ok", adding: "I am not worried about
  backwards compatability with tend if that matters, I'm currently the
  only person using it." A second review round found that a token with
  only write access approves as well as an administrator's, so the
  refusal covers any account but the publishing one; the owner: "ok".
  Reason: an agent that can read another account's token can approve or
  bypass, whatever the rule says.
- **Accepted from that review (the owner: "ok"):** only the target's rules
  hold a merge back, so a check that must block is required there; a
  candidate behind the target and not approved is asked of GitHub without
  the target merged in; and tend makes no pull request a draft, since a
  draft cannot merge once approved (`markDraft` in `publication.go` at
  88f3c73).

## Open questions

None must be answered before review. Each has a recommended answer that
the change specs and tasks follow.

1. **What does GitHub's review decision read where the target requires no
   approving review?** On `mascah/tend`, which has no such rule, `gh pr
   view --json reviewDecision` gives an empty value for a pull request
   with no approval; what it gives once a person approves was not tested.
   Recommended: treat only `APPROVED` as an approval at `publish`, and at
   `land` treat an empty decision as nothing required. Check it on a
   disposable repository before building T-02. Decides T-02.
2. **Who writes the squash commit's subject and body?** Today tend passes
   the pull request's title, number and description to the merge call.
   With GitHub merging, recommended: tend passes nothing and the
   repository's squash setting decides, which the setup guide says to set
   to the pull request's title and description. `mascah/tend` is set so.
   Decides T-01.
3. **Does "a person with write access" stay for requested changes?**
   Section 18.6 lists `writer` among what goes. Recommended: keep it for
   requested changes only. Whose request an agent acts on is not
   authorization, and GitHub's review decision does not say which review
   to read. Decides T-02.
4. **What happens to a flow file that still holds `protect`?**
   Recommended: it is refused as a field tend does not know, as the flows
   spec's "A flow that is not valid" already says, and the sentence says
   protected paths are now the repository's rule. A silent ignore would
   leave an owner believing a path is held. Decides T-03.
5. **Does a head made by a clean merge of the target still skip the
   reviewer?** Recommended: yes, until the run record change. The old core
   replays the flow on every run, and without it a rerun after `land`
   merged the target in would prompt the reviewer for a head that holds no
   new work. Decides T-01.
6. **Routine choices** inside this approach, such as how a test stand-in
   reports auto-merge and what `status` says while a candidate waits, are
   the implementer's.

## Related documents

- Requirements: [specs/credentials/spec.md](specs/credentials/spec.md),
  [landing](specs/landing/spec.md),
  [publication](specs/publication/spec.md), [flows](specs/flows/spec.md),
  [intake](specs/intake/spec.md)
- Tasks: [tasks.md](tasks.md)

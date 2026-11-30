# One list of work and who it waits on

## Problem

One unit of work has a request, a proposal branch and pull request, a
change, an attempt, an attempt branch and pull request, and perhaps a
decision, and nothing joins them
(docs/work/261126-design-review/evidence.md at 88f3c73, section 6).

- `tend status <repo>` prints six lists, one for each kind of thing. To
  learn what waits for them, the owner reads all six and joins them by
  eye.
- A request stays open and labelled after its change is built. Issue #43
  was open and labelled `tend` with its proposal merged and its
  implementation open (section 4, gap 6). Issue #54 asks for this to be
  fixed.
- A change has no place to say which request asked for it. Grove's `check`
  refuses a `requests` field in a change's `.grove.yaml`
  (thread-4-intake.md, section 19.2, test 3).
- Work an implementer finds outside its change is written as a `Found:`
  line in `implementation.md`. No code reads those lines. The four
  projects' change folders hold eight of them (thread-10-work.md, section
  20.9).

The review's thread 10 decided that what needs doing gets no store of its
own. Each fact already has a home: requests and decisions on GitHub, the
agreement and its plan in Grove, claims in tend's ledger, done as the
merge. What is missing is one view that joins them, and two references
that make the join possible.

## Intended outcome

- A change names the requests it came from, and its implementation's pull
  request says `Closes #<n>` for each, so GitHub closes the request when
  the work lands.
- `tend status <repo>...` prints one list of work items across the
  repositories given. An item is a request, its change, its attempt and
  their pull requests taken together. The list is grouped by who each item
  waits on, the owner first, and each line gives the one thing awaited and
  its link.
- `tend status --json` gives the same items for a program to read.
- Each `Found:` line is filed as an issue with no label when its pull
  request opens, where it waits for the owner like any other idea.

## Scope

### In scope

- The work item: how a request, a change, an attempt, pull requests and a
  decision are joined, and what each waits on.
- `tend status` over one or several repositories, as text and as JSON.
- The drafter naming the request in the change, and tend refusing a draft
  that does not.
- `Closes` lines in an implementation's commit message.
- Filing `Found:` lines.

### Out of scope

- A terminal interface or dashboard. `--json` is what one would read.
- Kinds of work, and a different flow for each. The review's thread 4.
- Changing which requests intake takes or when one counts as handled.
- A `requests` field in Grove. This change needs a Grove release that
  accepts it in a change's `.grove.yaml` and gives it in what Grove reads
  at a commit. That is proposed in Grove's repository as change
  261130-3fam2
  ([mascah/grove#210](https://github.com/mascah/grove/pull/210)).
- Moving a Jira issue through its workflow. tend still only comments.
- Storing work items. The view is computed on each run and kept nowhere.

## Decisions

- **No third project and no new store; the work model is a read view
  inside tend over GitHub, Grove and the ledger.** The owner, 2026-11-29:
  "agreed, lets ditch beads like tool". Recorded in section 20.10 of the
  design review's thread 10.
- **A change names its requests, and its pull request says `Closes #n`
  for each.** Asked on 2026-11-29 with the other four questions below, the
  owner answered "yes to all". Reason given: GitHub closes the request at
  the merge, so "done" has one answer.
- **`tend status <repo>` becomes one list of work items, grouped by who
  each waits on, the owner first, and the per-kind headings go.** "yes to
  all".
- **`tend status --json`.** "yes to all". Reason given: a dashboard or
  terminal interface can be built on it later.
- **`tend status` takes several repositories.** "yes to all".
- **Each `Found:` line is filed as an unlabelled issue when the pull
  request opens.** "yes to all". Given up, as the question said: issues
  the owner did not ask for, which wait for a label.
- **Accepted from a review on 2026-11-29 (the owner: "ok"):**
  - "Waiting for you" also holds an approved pull request that nothing
    will merge, a run the owner left, and a request whose proposal was
    closed unmerged, so that no item is without a heading.
  - A pull request says `Closes #n` only when no other open change names
    the request, and `Refs #n` otherwise, so a request split across
    changes closes with the last.
  - An item is done once its changes are archived, whether or not GitHub
    closed the issue: GitHub closes one only at a merge into the default
    branch, with closing from pull requests left on.
  - tend closes a request that is still open once every change naming it
    is archived: two pull requests opened before either merged both say
    `Refs`, and a target that is not the default branch closes nothing.

## Open questions

None must be answered before review. The first blocks part of the build.

1. **What does Grove call the field, and what does it hold?** The review
   proposed `requests`, a list of strings Grove does not interpret, with
   tend writing each request's URL. Grove's proposal (mascah/grove#210)
   has it so, and gives it as each change's `requests` in `grove changes
   --json`. T-01 and T-02 are blocked until a Grove release has it.
2. **Which group does an item go in when more than one thing holds it?**
   Recommended: the first that applies of the owner, then tend, then
   GitHub, then other work. An approved pull request with running checks
   waits on GitHub; an unapproved one with running checks waits on the
   owner. Decides T-04.
3. **How is a `Found:` line recognised as already filed?** Recommended: a
   hidden marker in the issue's body holding the change's ID and a hash of
   the line, found by search, as tend finds its other comments again.
   Decides T-03.
4. **Does a change with no request, proposed by hand, show as an item?**
   Recommended: yes, titled by the change. Most of the owner's own work
   starts that way. Decides T-04.
5. **Routine choices** inside this approach, such as the JSON field names
   beyond those the spec gives and the width of a line, are the
   implementer's.

## Related documents

- Requirements: [work](specs/work/spec.md),
  [watch-and-status](specs/watch-and-status/spec.md)
- Tasks: [tasks.md](tasks.md)

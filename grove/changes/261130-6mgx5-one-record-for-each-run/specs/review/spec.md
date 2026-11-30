# Changes to review

The changes that change 261130-6mgx5 proposes to the requirements of
[review](../../../../specs/review/spec.md). This is future work: nothing
here describes the target branch until the change is implemented and the
maintained spec is reconciled.

## MODIFIED Requirements

### Requirement: One repair

When the head's verdict is a failure marked actionable and the attempt has
asked no repair, the system shall record the ask and the reviewed head in
the run's record just before prompting the implementer once with the
verdict's findings, stop for a person if no commit follows, and have the new
head reviewed; it shall ask no second repair in the attempt, and a failure
that is not actionable, or that remains after the repair, shall exit 0 with
that verdict for a person to decide.

#### Scenario: Repaired and passed

- GIVEN a reviewer that fails the first head as actionable and passes the next
- WHEN the owner runs tend on the cycle
- THEN the repair is asked once, the new head passes, `tend status` says
  `done: success`, and tend exits 0

#### Scenario: A finding that needs a decision

- GIVEN a reviewer that fails the head with `actionable` false
- WHEN tend has it reviewed
- THEN no repair is asked, and tend exits 0 printing the failed verdict

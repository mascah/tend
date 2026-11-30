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

### Requirement: Only a valid verdict counts

The system shall count a verdict only when its file is valid JSON naming
the head it is for, with `conclusion` `success` or `failure`, `actionable`
a boolean, `summary` a string, and `notes`, where present, a string, and,
once tend has accepted it, only while the file has the hash the record
holds, as the flows spec's "A step prompts once and its result is checked"
says; and if the reviewer settles without writing a valid verdict, it shall
stop for a person, naming the reviewer.

#### Scenario: An accepted verdict that now names another head

- GIVEN a reviewed attempt whose verdict file, accepted, now names head
  `0000…0000`
- WHEN the owner runs tend again
- THEN tend exits 3 saying the verdict is not the one it accepted, and no
  reviewer is prompted

#### Scenario: An accepted verdict that lost its conclusion

- GIVEN a reviewed attempt whose accepted verdict file has lost its
  `conclusion`
- WHEN the owner runs tend again
- THEN tend exits 3 saying the verdict is not the one it accepted

#### Scenario: A new verdict without a conclusion

- GIVEN a reviewer that writes a verdict with no `conclusion`
- WHEN the owner runs tend
- THEN tend exits 3, saying the reviewer settled without a valid verdict

#### Scenario: A verdict without notes

- GIVEN a reviewer that writes a passing verdict with no `notes`
- WHEN the owner runs tend
- THEN the verdict counts, and tend exits 0

#### Scenario: Notes that are not text

- GIVEN a reviewer that writes a verdict whose `notes` is a list
- WHEN the owner runs tend
- THEN tend exits 3, saying the reviewer settled without a valid verdict

### Requirement: An uncertain repair goes to a person

If the record holds a repair asked at the head under review, no commit has
followed and the implementer is there and not working, then the system
shall stop for a person on every run, saying the repair's outcome is
unknown, until a person commits a fix or answers the run's decision to
carry on, which has the repair asked once more; an implementer that is gone
shall be asked the repair once more in a new session, as the flows spec's
"Any step recovers without being prompted twice" says; an implementer still
working on the repair shall be waited for; and a repair refused before its
prompt went, as by a blocked implementer, shall leave the repair unused.

#### Scenario: A stalled repair prompt

- GIVEN tend stopped with exit 3 because the repair prompt stalled, and the
  implementer is idle with no new commit
- WHEN the owner runs tend again
- THEN it exits 3 without asking the repair again, saying the repair has no
  commit and the implementer is not working on it, and `tend status` shows
  `needs-you: the repair asked`

#### Scenario: The owner has it asked again

- GIVEN that stopped attempt, whose decision the owner answers to carry on
- WHEN the owner runs tend again
- THEN the repair is asked a second time, the new head passes, and tend exits 0

#### Scenario: The implementer still repairing

- GIVEN the repair prompt timed out and the implementer is still working
- WHEN the owner runs tend again
- THEN tend waits for it, has the new head reviewed, exits 0, and the repair
  was asked once

#### Scenario: A blocked implementer

- GIVEN the implementer is blocked when the head fails as actionable
- WHEN tend would ask the repair
- THEN it exits 3 with the record holding no repair asked; once the
  implementer is idle, the next run asks the repair and passes

#### Scenario: The implementer is gone

- GIVEN tend was killed after asking the repair, no commit has followed, and
  the implementer's session is gone
- WHEN the owner runs tend again
- THEN the repair is asked once more of a new implementer session, the new
  head is reviewed, and tend exits 0

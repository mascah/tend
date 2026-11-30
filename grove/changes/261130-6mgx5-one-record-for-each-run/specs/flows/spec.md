# Changes to flows

The changes that change 261130-6mgx5 proposes to the requirements of
[flows](../../../../specs/flows/spec.md), as change 261130-2f9vb leaves
them. This is future work: nothing here describes the target branch until
the change is implemented and the maintained spec is reconciled.

## MODIFIED Requirements

### Requirement: The built-in flows

Where the target branch holds no flow file, the system shall run its built-in
flows, `build` for a Grove cycle or a change in no cycle and `propose` for a
request, whose behaviour is what the attempts, review, publication and
intake specs say.

#### Scenario: A project without a flow file

- GIVEN a repository whose target branch holds no `tend/flow.yaml`, with one
  approved cycle
- WHEN the owner runs tend on the cycle
- THEN the cycle is implemented, reviewed, repaired at most once and
  published as those specs say, and tend exits 0

### Requirement: The flow is read from the target branch

When a run begins, the system shall read the flow file and the prompt files
it names from the target branch as origin holds it, fetched first, never
from the run's branch or worktree, and keep them in `def/` in the run
folder; every later run of that attempt or draft shall use what `def/`
holds; and `tend status` shall say when the target's flow has changed since.

#### Scenario: The implementer edits the flow

- GIVEN an attempt whose implementer commits a `tend/flow.yaml` that drops the
  `review` step
- WHEN tend carries on the attempt
- THEN the head is reviewed as the flow the attempt began under says, and
  the edit is part of the candidate like any other file

#### Scenario: The target's flow changes during an attempt

- GIVEN an attempt that began under a flow whose `repair` has the limit 1,
  after which the target's flow file gives `repair` the limit 2
- WHEN the owner runs tend on the attempt, then starts an attempt at another
  change
- THEN the first asks one repair in all and `tend status` on it says the
  target's flow has changed since it began, and the second may ask two

### Requirement: A step prompts once and its result is checked

When a run reaches a step, the system shall prompt the step's agent once
with the step's prompt, filled in with the attempt's branch, base, head, run
folder and work item, wait for the agent's turn to end, and then check the
result the step names: a new commit on the attempt's branch, a file in the run
folder that is not empty, or a verdict file as the review spec defines one. A
result file shall count only if it was written after the step was asked, one
found before the ask being set aside; and once the system accepts a result
file it shall record the file's SHA-256 and, on a later run, use the file
only while it still has that hash, stopping for a person otherwise. If the
result is not there, the system shall stop for a person, naming the step and
what is missing.

#### Scenario: A step that leaves no result

- GIVEN a step `check` whose result is the file `check-<head>.json`, and an
  agent whose turn ends without writing it
- WHEN tend runs the flow
- THEN tend stops with exit 3 saying `check` wrote no `check-<head>.json`,
  and prompts no later step

#### Scenario: A verdict written before the reviewer was asked

- GIVEN an implementer that writes a passing `verdict-<head>.json` for its
  own head in the run folder before its turn ends
- WHEN tend goes on to `review`
- THEN that file is set aside, the reviewer is prompted, and the verdict
  published is the reviewer's

#### Scenario: A result changed after tend accepted it

- GIVEN a head whose failing verdict tend accepted, after which the file is
  replaced with a passing one
- WHEN the owner runs tend again
- THEN tend exits 3 saying the verdict is not the one it accepted, and
  publishes nothing from it

### Requirement: Any step recovers without being prompted twice

When tend is about to prompt a step, the system shall first record in the
run's record that the step was asked, and at which head. On a later run, an
agent still working on that prompt shall be waited for; a step recorded as
asked whose result is there shall be taken as done; a step recorded as asked
with no result whose agent is gone shall be asked once more in a new session
or by resuming its own, that second ask recorded too and not counted toward
the step's limit; and a step recorded as asked with no result whose agent is
there and not working, or that has already been asked once more, shall stop
for a person on every run, until the person supplies the result or answers
the run's decision to carry on, as the decisions spec says, which has it
asked once more.

#### Scenario: tend is killed during a project's own step

- GIVEN a flow with a step `check`, and tend killed while the `check` agent
  is working
- WHEN the owner runs tend again and the agent finishes
- THEN `check` was prompted once in all, its result is taken, and the flow
  goes on

#### Scenario: The outcome of a step is unknown

- GIVEN `check` recorded as asked, no result, and its agent there and not
  working
- WHEN the owner runs tend again
- THEN tend stops with exit 3 saying `check` was asked and left nothing, and
  prompts no agent

#### Scenario: The agent is gone

- GIVEN `check` recorded as asked, no result, and its agent gone
- WHEN the owner runs tend again
- THEN `check` is prompted a second time, its result is taken, and the flow
  goes on

#### Scenario: Gone a second time

- GIVEN `check` asked once more because its agent was gone, still no result,
  and its agent gone again
- WHEN the owner runs tend again
- THEN tend stops with exit 3 saying `check` was asked twice and left
  nothing, and prompts no agent

#### Scenario: The owner has it asked again

- GIVEN `check` asked twice with nothing left, and a decision open for it
- WHEN the owner answers the decision to carry on, and tend runs again
- THEN `check` is prompted once more, and its result is taken

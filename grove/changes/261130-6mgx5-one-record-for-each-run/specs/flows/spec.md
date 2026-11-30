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

### Requirement: A step prompts once and its result is checked

When a run reaches a step, the system shall prompt the step's agent once
with the step's prompt, filled in with the attempt's branch, base, head, run
folder and work item, wait for the agent's turn to end, and then check the
result the step names: a new commit on the attempt's branch, a file in the run
folder that is not empty, or a verdict file as the review spec defines one. If the
result is not there, the system shall stop for a person, naming the step and
what is missing.

#### Scenario: A step that leaves no result

- GIVEN a step `check` whose result is the file `check-<head>.json`, and an
  agent whose turn ends without writing it
- WHEN tend runs the flow
- THEN tend stops with exit 3 saying `check` wrote no `check-<head>.json`,
  and prompts no later step

### Requirement: Any step recovers without being prompted twice

When tend is about to prompt a step, the system shall first write in its
record that the step was asked, and at which head. On a later run, an
agent still working on that prompt shall be waited for; a step recorded as
asked whose result is there shall be taken as done; a step recorded as asked
with no result whose agent is gone shall be asked once more in a new session, that second ask recorded too and not counted toward
the step's limit; and a step recorded as asked with no result whose agent is
there and not working, or that has already been asked once more, shall stop
for a person on every run, until the person supplies the result or answers its decision,
which has it asked once more.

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


# Changes to terminals

The changes that change 261130-6mgx5 proposes to the requirements of
[terminals](../../../../specs/terminals/spec.md). This is future work:
nothing here describes the target branch until the change is implemented
and the maintained spec is reconciled.

What the maintained spec says of Herdr and rex holds where one of them is
chosen.

## ADDED Requirements

### Requirement: Headless unless a terminal is chosen

The system shall run its agents headless, with no terminal, unless
`TEND_TERMINAL` is `herdr` or `rex`, when it shall run them in that terminal
as this spec says of it; and what a run does, records and decides shall be
the same either way.

#### Scenario: No terminal chosen

- GIVEN `TEND_TERMINAL` unset, in a shell with neither Herdr nor rex
- WHEN tend takes a cycle to a verdict
- THEN it asks Herdr and rex nothing, and the attempt is built and reviewed

#### Scenario: rex chosen

- GIVEN `TEND_TERMINAL=rex`
- WHEN tend takes a cycle to a verdict
- THEN it asks Herdr nothing, and each agent runs in a rex block labelled with
  its name

#### Scenario: Herdr chosen

- GIVEN `TEND_TERMINAL=herdr`
- WHEN tend takes a cycle to a verdict
- THEN each agent runs in a Herdr pane labelled with its name

### Requirement: A headless agent's turn

When it prompts a headless agent, the system shall start one process of the
agent's harness, detached so that it outlives a killed tend, with the
prompt on its standard input, starting the agent's session on its first
turn and resuming that session on each later one.

#### Scenario: tend is killed mid-turn

- GIVEN a headless implementer on its turn, and tend killed with `kill -9`
- WHEN the owner runs tend again
- THEN tend waits for that same process, the implementer was prompted once
  in all, and the head is reviewed

#### Scenario: A turn that ended with nothing

- GIVEN a headless implementer whose process ended leaving no commit
- WHEN the owner runs tend again
- THEN the step is asked once more in the same session, as the flows spec's
  "Any step recovers without being prompted twice" says of an agent that is
  gone

### Requirement: What a headless turn leaves

The system shall keep each headless turn's prompt and output under
`TEND_STATE/agents/<name>/`, hold the agent working while its process runs
and gone once it has ended, and make the agent's worktree with Git under
`TEND_STATE/worktrees/`.

#### Scenario: A second prompt to the same agent

- GIVEN a headless implementer whose first turn ended, and a repair asked
  of it
- WHEN tend prompts the repair
- THEN the new process resumes the implementer's session, and
  `TEND_STATE/agents/impl-<attempt>/` holds both turns' prompts and output


### Requirement: A headless stop tells no terminal

Where tend runs its agents headless, the system shall tell a person of a
stop or a finished attempt on standard error only, the decisions spec's
issue being what reaches the owner.

#### Scenario: A stop headless

- GIVEN tend running headless stops because the implementer left no commit
- WHEN it exits 3
- THEN standard error says so, and no terminal is asked anything


## REMOVED Requirements

### Requirement: Herdr or rex

It made Herdr the default. "Headless unless a terminal is chosen" replaces
it: headless is the default, and Herdr or rex is chosen by name.

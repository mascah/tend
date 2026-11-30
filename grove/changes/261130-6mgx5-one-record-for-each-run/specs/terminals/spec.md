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
agent's harness, detached so that it outlives a killed tend, with the prompt
on its standard input, starting the agent's session on its first turn and
resuming that session on each later one; it shall keep each turn's prompt
and output under `TEND_STATE/agents/<name>/`; it shall hold the agent
working while that process runs and gone once it has ended; and it shall
make the agent's worktree with Git under `TEND_STATE/worktrees/`.

#### Scenario: tend is killed mid-turn

- GIVEN a headless implementer on its turn, and tend killed with `kill -9`
- WHEN the owner runs tend again
- THEN tend waits for that same process, the implementer was prompted once
  in all, and the head is reviewed

#### Scenario: A second prompt to the same agent

- GIVEN a headless implementer whose first turn ended, and a repair asked
  of it
- WHEN tend prompts the repair
- THEN the new process resumes the implementer's session, and
  `TEND_STATE/agents/impl-<attempt>/` holds both turns' prompts and output

#### Scenario: A turn that ended with nothing

- GIVEN a headless implementer whose process ended leaving no commit
- WHEN the owner runs tend again
- THEN the step is asked once more in the same session, as the flows spec's
  "Any step recovers without being prompted twice" says of an agent that is
  gone

## MODIFIED Requirements

### Requirement: Telling a person

When tend stops for a person or finishes an attempt, the system shall tell
them through the terminal it runs its agents in: under Herdr a notification
titled `tend <item> needs you` with the reason, or `tend <item>:
<conclusion>` saying the branch or pull request is ready; under rex by
reporting tend's own state, `blocked` or `done` with that message, to the
terminal tend runs in; and headless, on standard error only, the decisions
spec's issue being what reaches the owner.

#### Scenario: A stop under Herdr

- GIVEN tend under Herdr stops because the implementer left no commit
- WHEN it exits 3
- THEN Herdr shows a notification `tend <item> needs you` whose body says
  the implementer left no commit

#### Scenario: A stop headless

- GIVEN tend running headless stops because the implementer left no commit
- WHEN it exits 3
- THEN standard error says so, and no terminal is asked anything

## REMOVED Requirements

### Requirement: Herdr or rex

It made Herdr the default. "Headless unless a terminal is chosen" replaces
it: headless is the default, and Herdr or rex is chosen by name.

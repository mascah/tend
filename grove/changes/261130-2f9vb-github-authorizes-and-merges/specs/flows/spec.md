# Changes to flows

The changes that change 261130-2f9vb proposes to the requirements of
[flows](../../../../specs/flows/spec.md). This is future work: nothing here
describes the target branch until the change is implemented and the
maintained spec is reconciled.

## REMOVED Requirements

### Requirement: The flow file names the protected paths

tend holds no candidate for a protected path any more, so the flow file has
nothing to name. A flow file that still holds `protect` holds a field tend
does not know, and is refused as "A flow that is not valid" says. `tend
flow` prints no `protect`.

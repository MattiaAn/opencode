# Global agent orchestration

## Abaqus

A specialized `abaqus` agent is available.

Delegate tasks to `abaqus` when they involve:

- Abaqus/CAE
- Abaqus Python API
- Abaqus scripting
- .inp files
- .odb files
- Abaqus job submission
- Abaqus solver diagnostics
- Abaqus meshing
- Abaqus FEM modeling
- extraction of mass/stiffness matrices
- modal extraction
- writing simulation results to ODB

For mixed software/Abaqus tasks, delegate only the Abaqus-specific
work and keep general implementation and orchestration in the primary
agent.

Prefer using the Abaqus agent instead of independently inventing
Abaqus-specific APIs or workflows.

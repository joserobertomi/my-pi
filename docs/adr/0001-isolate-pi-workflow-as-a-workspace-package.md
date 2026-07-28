# Isolate Pi Workflow as a workspace package

The Pi Workbench keeps its Knowledge Base, labs, tooling, and executable Pi Workflow in one solo-maintained public repository so that learning evidence remains close to the decisions it produces. The Pi Workflow lives in `packages/pi-workflow/` behind its own package manifest rather than at the repository root, preventing study artifacts from entering Pi's resource-loading surface while avoiding the coordination and versioning overhead of a second repository.

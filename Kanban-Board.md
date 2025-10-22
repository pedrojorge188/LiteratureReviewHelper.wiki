# Kanban Board

The Kanban board is the central tool for visualizing and managing the flow of work.  
It represents our **Lean way of working**, making progress and bottlenecks transparent while supporting continuous delivery of value.

## Workflow

```mermaid
flowchart LR
    %% Main workflow
    A[To Do] --> B[In Progress]
    B --> C[In Review]
    C --> D[Done]

    %% Rules as visible notes
    noteA["One card = One work item\nCard titles must match User Story"] --> A
    noteB["Pull just-in-time\nRespect WIP limits (2 Cards Per Person / this can be tailored depending the tasks dependencies)"] --> B
    noteC["Peer review\nQuality checks\nAutomated pipeline validation"] --> C
    noteD["Only reviewers finalize Done\nBoard updated in real-time"] --> D
```
**For reviewers marking tasks as completed**, please ensure the following quality checklist:
- Task implementation is in accordance with the Definition of Done
- Static analysis checks are successful
- Tests are passing

## Flow Golden Rule (Definition of Done - DoD)
This policy links the technical rigor of Version Control to the Kanban work process.
- **Rule**: Any task that moves to the 'Review' or 'Done' columns must have the corresponding technical asset committed and pushed to the Git repository.
- **Justification (DoD)**: Ensures that progress on the board reflects a stable and traceable delivery in our official repository, protecting our workflow.
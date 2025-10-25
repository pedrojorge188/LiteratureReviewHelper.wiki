# Documenting Scope

Our scope management follows a **Lean/Agile workflow**, User Stories, and continuous backlog refinement to ensure clarity and alignment.

```mermaid
flowchart LR
    A[Gather Requirements] --> B[Define User Stories]
    B --> C[Duplicate if needed: Frontend / Backend]
    C --> D[Prioritize Backlog]
    D --> E[Ongoing Scope Management]
    
    subgraph Kanban Board
        B_card[User Story Card] 
        C_card[To Do / Ready / In Progress / In Review / Done] 
        D_card[Updated Cards Reflect Scope Changes]
    end
    
    A --> B
    B --> B_card
    C --> C_card
    D --> D_card
    E --> D_card
```
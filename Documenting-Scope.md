# Documenting Scope

Our scope management follows a **Lean/Agile workflow**, User Stories, and continuous backlog refinement to ensure clarity and alignment.

```mermaid
flowchart LR
    B[Define User Stories] --> C[Prioritize Backlog]
    C --> D[Ongoing Scope Management]
    
    subgraph Kanban Board
        B_card[User Story Card] 
        C_card[To Do / In Progress / In Review / Done] 
        D_card[Updated Cards Reflect Scope]
    end
    
    B --> B_card
    C --> C_card
    D --> D_card
```
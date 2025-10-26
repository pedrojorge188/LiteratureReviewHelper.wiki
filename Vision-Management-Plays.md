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

**DAD reference:** 
> Inception -> Explore Scope -> Explore Usage, The team chose to work solely with User Stories on the Kanban board. This aligns with Kanban’s focus on continuous flow over hierarchical structures, keeping the workflow simple, visual, and value-driven. Each User Story directly represents a deliverable piece of value, minimizing overhead and maintaining execution focus.

# Vision Strategy

Our Vision Strategy ensures that the team and stakeholders have a **shared understanding of the problem, goals, and expected outcomes**, guiding technical work throughout the project.

## 1. Conduct a Kickoff Meeting
- Invite all key stakeholders and team members.  
- Ask stakeholders to present the **main problem, goals, and expected outcomes**.  
- Allow the team to ask **clarifying questions** to ensure full understanding.

## 3. Align Technical Work
- Use the documented vision to guide **solution exploration and implementation**.  
- Continuously check that proposed solutions **support stakeholder goals**.

## 4. Provide Ongoing Feedback
- Identify any **technical limitations** that may affect the vision.  
- Communicate constraints and propose **refinements to stakeholders**.  
- Ensure adjustments keep the vision **achievable and aligned with priorities**.
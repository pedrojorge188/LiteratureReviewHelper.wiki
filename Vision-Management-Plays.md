## Establish a Shared Vision
Create a common understanding of the problem, goals, and outcomes among stakeholders and the team. The vision serves as the north star for decisions, prioritization, and solution design.

### When to use
At project start and whenever major shifts in objectives or context occur.

### Steps to achieve
1. Conduct a kickoff meeting with all stakeholders and team members
2. Have stakeholders present the main problem, goals, and expected outcomes.
3. Allow the team to ask clarifying questions to ensure full understanding
4. Record the problem statement, goals, and expectations in a shared digital document accessible to everyone

### Outcomes
* Shared purpose and direction across the team
* Stronger alignment between business goals and technical work
* Reduced risk of rework due to unclear expectations

## Align Technical Work with the Vision
Use the project vision to guide design, development, and prioritization decisions. Ensure all technical efforts directly support the agreed goals.

### When to use
During planning, implementation, and review of all features or changes.

### Steps to achieve
1. Refer to the vision when discussing new solutions or changes
2. Validate that each proposed solution supports the stated outcomes
3. Review progress periodically to ensure technical direction remains aligned

### Outcomes
* Coherent, purpose-driven technical work
* Clear linkage between tasks and strategic outcomes
* Improved decision-making consistency across the team

## Provide Ongoing Feedback
Establish a feedback loop between the team and stakeholders to ensure evolving technical work remains feasible and aligned with priorities.

### When to use
Regularly during development, especially when new constraints or insights emerge.

### Steps to achieve
1. Communicate any technical limitations or risks early
2. Discuss and propose refinements to maintain feasibility
3. Adjust goals collaboratively while preserving overall vision alignment

### Outcomes
* Early detection of misalignment or constraints
* Informed stakeholders and realistic delivery expectations
* Continuous synchronization between business intent and technical execution

## Document the Scope
Capture and manage the project scope through User Stories and continuous backlog refinement. Keep scope visible, flexible, and aligned with stakeholder needs by mapping all work directly on the Kanban board.

### When to use
Throughout the project lifecycle - from initial requirement gathering to ongoing scope updates.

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

**DA reference:** 
> Inception -> Explore Scope -> Explore Usage, The team chose to work solely with User Stories on the Kanban board. This aligns with Kanban’s focus on continuous flow over hierarchical structures, keeping the workflow simple, visual, and value-driven. Each User Story directly represents a deliverable piece of value, minimizing overhead and maintaining execution focus.

### Outcomes
* Transparent and traceable scope management
* Continuous alignment between stakeholder intent and technical execution
* Simplified, flow-based scope governance without heavy documentation
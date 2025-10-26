# Kanban Board – Workflow & Governance

The **Kanban Board** is the team’s primary tool for **visualizing, managing, and improving the flow of work**.  
It embodies our **Lean-Agile principles**, ensuring transparency, continuous delivery, and sustainable pace.

Our workflow is designed to make every stage of work **visible**, **actionable**, and **traceable** — from the moment a task is proposed until it is validated and delivered.

---

## Workflow Overview

```mermaid
flowchart LR
    %% Main workflow with Ready column
    A[To Do] --> B[Ready]
    B --> C[In Progress]
    C --> D[In Review]
    D --> E[Done]

    %% Rules as visible notes
    noteA["One card = One work item\nTitle = User Story name or task identifier"] --> A
    noteB["Task refined, clear scope, and meets Definition of Ready (DoR)"] --> B
    noteC["Pulled when capacity allows\nRespect WIP limits (2 cards per person unless dependencies justify)"] --> C
    noteD["Peer review, automated validation, and QA verification"] --> D
    noteE["Approved and merged by reviewer\nBoard updated in real time"] --> E
```

---

## Column Definitions

### **To Do**
- Contains **all approved and prioritized** work items that are not yet ready for implementation.  
- Tasks here may need further refinement, clarification, or technical validation.  
- Only items with a **clear owner and priority** move forward to **Ready**.

---

### **Ready**
- Represents work items that have passed **refinement** and meet the **Definition of Ready (DoR)**.  
- These items are fully actionable and can be pulled into **In Progress** as soon as capacity allows.  
- Ensures smooth flow and prevents waste caused by unclear or incomplete work.

**Entry Criteria (To Do → Ready):**
- User Story is clearly defined and accepted by the team.  
- Acceptance Criteria are explicit and testable.  
- Dependencies, risks, and blockers are identified or resolved.  
- Estimation (if applicable) is complete.  
- The work item is prioritized and approved by the Product Owner.

---

### **In Progress**
- Represents active work being developed.  
- Each card corresponds to one **atomic piece of deliverable value** (e.g., a single User Story, Bug Fix, or Technical Task).  
- Team members **pull work** into this column rather than being assigned.

**Rules:**
- Respect **WIP limits** (maximum 2 active cards per person, unless justified).  
- Developers are encouraged to **focus and finish**, avoiding context switching.  
- Continuous integration practices must be followed.

---

### **In Review**
- The work has been completed by the assignee and is pending **peer review and validation**.  
- The reviewer verifies code quality, completeness, and compliance with standards.

**Checklist before marking as “In Review”:**
- Code committed and pushed to repository.  
- Unit/integration tests written and passing.  
- Documentation updated (if applicable).  
- Task description updated with **what was done** and **approximate time spent**.

---

### **Done**
- Represents tasks that have passed review, validation, and merge.  
- The card is **finalized by the reviewer** (not by the developer).  
- Reflects **stable, traceable, and deployable work**.

**Exit Criteria (Review → Done):**
- Pull request merged.  
- CI/CD pipeline successful.  
- DoD (Definition of Done) fully met.  
- No outstanding issues, bugs, or documentation gaps.

---

## Definition of Ready (DoR)

The **Definition of Ready** ensures that every task entering the workflow is **clear, feasible, and actionable**.  
Only items meeting the DoR criteria can move from **To Do → Ready**.

**A task is “Ready” when:**
1. **Clarity:** The User Story or task is clearly described and understood by the team.  
2. **Acceptance Criteria:** Are defined, measurable, and testable.  
3. **Dependencies:** Identified, resolved, or clearly noted.  
4. **Estimation:** The team has provided an agreed effort estimate (if required).  
5. **Value Alignment:** The task contributes to a defined outcome or sprint goal.  
6. **Feasibility:** There are no blockers preventing execution.  
7. **Ownership:** A responsible developer or team has been identified.

---

**DA reference:**
> Construction -> Address Changing Stakeholder needs -> Explore Stakeholder Needs, The team uses a Definition of Ready (DoR) to ensure stakeholder needs are clearly understood, feasible, and aligned with value before work begins — providing a simple quality gate that promotes collaboration, clarity, and readiness for execution.

## Definition of Done (DoD)

The **Definition of Done** guarantees that every completed task represents **a fully integrated, tested, and shippable increment** of value.

**A task is “Done” when:**
1. **Code:** All changes are committed, reviewed, and merged into the main branch.  
2. **Quality:**  
   - All static analysis checks pass.  
   - Automated tests (unit/integration) succeed.  
   - Peer review completed with no pending feedback.  
3. **Documentation:**  
   - Relevant documentation is updated (README, wiki, or task description).  
   - Task includes a short summary of what was implemented.  
   - Time spent (approx. hours) recorded in the task.  
4. **Delivery:**  
   - Feature is deployable and validated in a staging or test environment.  
   - Product Owner or reviewer confirms completion.  
5. **Traceability:**  
   - Board reflects current state.  
   - Linked commits and pull requests are referenced in the card.

---

**DA reference:**
> Construction -> Accelerate Value Delivery -> Verify Quality of Work, The team uses a Definition of Ready (DoR) and Definition of Done (DoD) to create a shared understanding with stakeholders about what work can be started and what constitutes a completed deliverable. The DoR ensures that inputs meet agreed-upon quality criteria, preventing delays and rework, while the DoD guarantees that outputs meet stakeholder expectations and quality standards. This practice increases transparency, trust, and predictability, aligning with DA’s focus on disciplined governance and consistent delivery of high-quality solutions.

## State Transitions

| **From** | **To** | **Trigger / Action** | **Validation** |
|-----------|--------|----------------------|----------------|
| To Do | Ready | Task refined and meets DoR | Product Owner / Team Lead approval |
| Ready | In Progress | Developer pulls task when capacity allows | Self-assigned; WIP limits respected |
| In Progress | In Review | Development complete, code pushed | Peer review requested; CI checks run |
| In Review | Done | Review passed, merge completed | Reviewer validates DoD and merges PR |

**Golden Rule:**  
> A task must never move forward unless it **meets all entry criteria** for the next column.  
> This preserves workflow integrity and keeps the Kanban board a reliable source of truth.

---

## Best Practices Summary

- **Visualize everything:** Every task must exist on the board and reflect its real state.  
- **Pull, don’t push:** Team members pull work as capacity allows.  
- **Limit WIP:** Too much work in progress slows the flow and hides problems.  
- **Finish before starting:** Complete current work before starting new tasks.  
- **Document after completion:** Update task with description and hours before merge.  
- **Review ownership:** Only reviewers move tasks to “Done”.

---

*This workflow promotes flow efficiency, shared accountability, and continuous improvement through visibility and discipline in execution.*


**DA reference:**
> Inception -> Explore Scope -> Choose a Backlog Management Strategy, The team chose to use a Kanban board to manage work from proposal to delivery. This aligns with DA principles by visualizing progress, enforcing DoR/DoD standards, limiting WIP for smooth flow, and ensuring clear ownership. The approach supports value delivery, transparency, and continuous improvement while keeping the workflow lightweight and disciplined.

# Intake Work
Our team follows a Lean, continuous intake approach to manage new work efficiently while respecting team capacity and flow. Work flows into the team as it arrives. The team examines incoming tasks, evaluates priority, and pulls them into the Kanban board as capacity allows.

## Consider and accept new work 
Incoming work is evaluated to determine whether it is ready to be worked on. The team ensures that work items meet the Definition of Ready (DoR) before being pulled into the Kanban workflow. This avoids bottlenecks caused by unclear or incomplete tasks and ensures that every card on the board is actionable.

**DA reference:**
> On going -> Intake work -> Consider new work & Accept new work, The team adopted a Lean, continuous intake approach for managing new work. This decision aligns with the principles of flow efficiency and pull-based work management central to Kanban. Rather than planning large batches of work upfront, we continuously evaluate, prioritize, and pull new tasks only when capacity allows, ensuring that the team remains focused on finishing ongoing items before starting new ones. 

## Work priorization
To ensure the team delivers value efficiently, work items are prioritized based on desired outcomes and functional improvements, with a clear process for team and product owner involvement.

### What to Prioritize
The team takes into account several key considerations when prioritizing items that help balance value and risk. These considerations align with the type or class of work item and guide the team or Product Owner in making informed decisions.
- Desired Outcome: High-level goal or strategy that a stakeholder wants to achieve. Usually broken down into smaller, tactical steps.
- Functional Improvement: A new requirement, often captured as a user story, epic, feature, change request, or value increment (VI).

**DA reference:**
> On going -> Intake work -> Priorize work (what), This approach emphasizes making prioritization decisions based on value delivery, risk reduction, and stakeholder needs. By considering both desired outcomes and functional improvements, the team ensures that each work item contributes meaningfully to business objectives while maintaining a healthy balance between innovation, maintenance, and risk management.

### Who Prioritizes
Work items are prioritized by the team first, allowing all members to consider technical feasibility, dependencies, effort, and potential value.
- The Team: Work items are first prioritized collectively by the team, typically led by the Product Owner.
- Product Owner: If the team cannot reach consensus, the Product Owner takes the final decision, ensuring alignment with stakeholder priorities.

**DA reference:**
> On going -> Intake work -> Prioritize Strategic Items (What) & Prioritize Small Work items (Who), The team collectively prioritizes work, balancing value with technical feasibility and dependencies. If consensus isn’t reached, the Product Owner makes the final decision to stay aligned with stakeholder priorities. This approach fosters shared ownership and transparency while keeping decisions consistent with business goals.

### How to Prioritize
MoSCoW Method: Each work item is rated as:
- Must: Critical; must be done in the current cycle.
- Should: Important; should be done but can be deferred if needed.
- Could: Nice-to-have; optional for the current cycle.
- Won’t: Not in scope for now; will not be done.

**DA reference:**
> On going -> Intake work -> Priorize Work (how), The team uses the MoSCoW method for its simplicity, collaboration, and fit with our Lean, Kanban-based workflow. This approach helps the team and Product Owner quickly classify work as Must, Should, Could, or Won’t without complex analysis—ideal for our academic context.
MoSCoW enables transparent, efficient prioritization that balances value, effort, and feasibility while maintaining flow and minimizing bureaucracy.

### Post-Completion Review Before Merge

Before merging a completed task, the team member responsible must:

Update the task description to clearly summarize what was done, including any technical decisions, approaches, or relevant details that may help future maintenance or review.

Record the time spent, indicating approximately how many hours the task required from start to finish.

This ensures consistent documentation, supports more accurate effort forecasting, and promotes continuous improvement through better visibility into actual work effort.

## Prioritize Collaboratively
Prioritize tasks based on value, risk, and feasibility, ensuring alignment between team and stakeholders.

### When to use
Whenever backlog or new work items require ordering or selection.

### Steps to achieve
1. Discuss items as a team to balance technical effort and business value

**DA reference:**
> On going -> Intake work -> Priorize work (what), This approach emphasizes making prioritization decisions based on value delivery, risk reduction, and stakeholder needs. By considering both desired outcomes and functional improvements, the team ensures that each work item contributes meaningfully to business objectives while maintaining a healthy balance between innovation, maintenance, and risk management.

2. Apply the MoSCoW method (Must, Should, Could, Won’t) to classify priorities


**DA reference:**
> On going -> Intake work -> Priorize Work (how), The team uses the MoSCoW method for its simplicity, collaboration, and fit with our Lean, Kanban-based workflow. This approach helps the team and Product Owner quickly classify work as Must, Should, Could, or Won’t without complex analysis—ideal for our academic context.
MoSCoW enables transparent, efficient prioritization that balances value, effort, and feasibility while maintaining flow and minimizing bureaucracy.

3. If consensus isn’t reached, the Product Owner makes the final call

**DA reference:**
> On going -> Intake work -> Prioritize Strategic Items (What) & Prioritize Small Work items (Who), The team collectively prioritizes work, balancing value with technical feasibility and dependencies. If consensus isn’t reached, the Product Owner makes the final decision to stay aligned with stakeholder priorities. This approach fosters shared ownership and transparency while keeping decisions consistent with business goals.

### Outcomes
* Transparent prioritization decisions
* Balanced focus between strategic outcomes and operational tasks
* Shared ownership of planning and delivery
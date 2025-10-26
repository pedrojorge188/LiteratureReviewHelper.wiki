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

# Team Playbook

This playbook documents the **processes, practices, and decisions** used by the team in daily work.  
Its purpose is to provide **clarity, alignment, and consistency**, serving as a reference guide for all members.

This document includes:

- Defined team workflows  
- Agile practices applied in our context  
- Decision-making flows for recurring situations  
- Sections organized by topic (planning, ceremonies, communication, etc.)  

# Way of Working

Our team consists of students with **limited availability**, so our Way of Working (WoW) is designed to be **lightweight, flexible, and effective**, following **Lean principles**.  

## Team Rhythm
- **Weekly Meeting**: The team meets at least **once per week** depending on the availability of the team/project to synchronize, plan, and discuss priorities.  
- **Asynchronous Work**: Outside the weekly meeting, team members work independently on their tasks, updating the **Kanban board** to keep everyone informed.  
- **Task Updates**: Progress is made visible through the Kanban board, which tracks work items, bottlenecks, and completed tasks.  

## Team Spirit & Principles
- **Lean Flow**: Work is pulled from the backlog and progressed incrementally, avoiding overloading team members.
- **Avoid over-production:** Do not add assumed work to the backlog - only agreed upon with customer work or work that actively contributes to unlocking discussions with the customer should be added.
- **Flexibility**: Task allocation and deadlines are adapted to the availability of each member.  
- **Transparency**: Everyone can see what others are working on, enabling collaboration and avoiding duplicated effort.  
- **Focus on Finishing**: Even with a limited schedule, the team always focus on finishing tasks that are in progress under the same user story.

## Team Governance
- **Collaborative vision:** The team actively participates in the development and evolution of the vision.
- **Self organization:** The team has the authority and resources required to make autonomous decisions to reach the agreed upon vision, and internally defines roles and attributes responsibilities as needed.
- **Transparency:** The team makes its progress transparent to both stakeholders and to itself.
  - Definition-of-Ready (DoR) and Definition-of-Done (DoD) serve as a contract between the team and stakeholders.
    - DoR serve as the gate for what the team accepts to work on.
    - DoD defines what the team agrees to deliver.
  - Kanban board offers a visual support for prioritization discussion, identification of bottlenecks and a general overview of project state, including items not yet reflected in demo versions.
  - Scheduled lightweight milestone reviews are used to enact an all-hands demo, where stakeholders are asked to make a go-forward decision:
    - *continue as before* if they are satisfied with how to solution is evolving
    - *release internally* if they want to assess in depth the current snapshot of the solution in their own time
    - *release to production* if they are happy with the current snapshot of the solution and believe it is good enough to release to the public

## Team Optimization

To maximize Value Flow and the efficiency of our construction process, our team organization should reflect Lean principles of flexibility and waste minimization.  
The following approaches in team management and composition are fundamental for the success of our Kanban system:

### 1. Generalizing Specialists
This is the cornerstone of our team strategy. In construction, where dependencies and work peaks are common, the ability of an individual to transition between tasks is crucial to keep work flowing on our Kanban board.

**Objective & Benefits**

| Objective                  | Lean/Kanban Benefits                                                                |
|----------------------------|-------------------------------------------------------------------------------------|
| Increase Versatility       | Allows team members to help unblock bottlenecks on the Kanban board, preventing WIP accumulation in a single stage. |
| Reduce Waste               | Decreases waiting time and the number of handoffs, eliminating delays.              |
| Improve Productivity       | The team becomes more self-managed and capable of resolving issues locally without waiting for external intervention. |

**Action:** Encourage knowledge sharing so that specialists develop supporting skills in related areas.

# Roles & Responsibilities

## Roles

| Role              | Responsibilities |
|------------------|----------------|
| **Product Owner** | - Works with stakeholders to identify and prioritize work<br>- Helps the team understand stakeholders’ needs<br>- Facilitates effective interaction between the team and stakeholders |
| **Architecture Owner** | - Guides the team through architecture and design decisions |
| **Team Members** | - Collaborate to produce the solution<br>- Possess one or more specialties (testing, programming, DevOps, etc.) |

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

# Intake Work
Our team follows a Lean, continuous intake approach to manage new work efficiently while respecting team capacity and flow. Work flows into the team as it arrives. The team examines incoming tasks, evaluates priority, and pulls them into the Kanban board as capacity allows.

## Consider and accept new work 
Incoming work is evaluated to determine whether it is ready to be worked on. The team ensures that work items meet the Definition of Ready (DoR) before being pulled into the Kanban workflow. This avoids bottlenecks caused by unclear or incomplete tasks and ensures that every card on the board is actionable.

## Work priorization
To ensure the team delivers value efficiently, work items are prioritized based on desired outcomes and functional improvements, with a clear process for team and product owner involvement.

### What to Prioritize
The team takes into account several key considerations when prioritizing items that help balance value, effort, and risk. These considerations align with the type or class of work item and guide the team or Product Owner in making informed decisions.
- Desired Outcome: High-level goal or strategy that a stakeholder wants to achieve. Usually broken down into smaller, tactical steps.
- Functional Improvement: A new requirement, often captured as a user story, epic, feature, change request, or value increment (VI).

### Who Prioritizes
Work items are prioritized by the team first, allowing all members to consider technical feasibility, dependencies, effort, and potential value.
- The Team: Work items are first prioritized collectively by the team, typically led by the Product Owner, Team Lead, or Architecture Owner.
- Product Owner: If the team cannot reach consensus, the Product Owner takes the final decision, ensuring alignment with stakeholder priorities.

### How to Prioritize
MoSCoW Method: Each work item is rated as:
- Must: Critical; must be done in the current cycle.
- Should: Important; should be done but can be deferred if needed.
- Could: Nice-to-have; optional for the current cycle.
- Won’t: Not in scope for now; will not be done.


# Metrics
At this stage, the only metric the team has chosen to implement was the biweekly meetings. Since the team follows Lean Kanban workflow, it prioritizes continuous flow and qualitative feedback over numerical tracking.
Given the team's small size, performance and any other metric wise statistic is monitored through transparency, collaboration, reflection and deliverables rather than structured measurement.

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

# Manage Assets
Our asset management is a hybrid approach, balancing technical rigor (Version Control) with rapid collaboration (Shared Folders) to optimize the value flow (Lean) and ensure explicit policies (Kanban). The goal is to optimize the value flow, ensuring traceability and quick feedback.

## Asset Domains
- **Technical Truth (Version Control)**: Focus on code, operational documentation, and traceability.
- **Collaboration (Shared Folders)**: Focus on simple access, client documents, and deliverables.


## Version Control (Git)
Git is the official repository and the Single Source of Technical Truth for the project.

- **Purpose**: Traceability, version control, and quality assurance.
- **Managed Assets**:
  1. Source Code / Project Models (Ensures the exact version of the Value Increment).
  2. Operational Documentation (Wiki/Playbook) (Team working rules are versioned).
  3. Kanban Board (The management of items and their history are linked to Git).
- **Discipline Requirement**: Consistent use of Git is mandatory for the team, which is essential to prevent bottlenecks.

## Shared Folders (Microsoft 365 Share)
We use the Microsoft 365 Share (SharePoint/OneDrive) for assets requiring collaboration and immediate visibility.

- **Purpose**: Simple access and simultaneous collaboration with the team and non-technical stakeholders.

- **Managed Assets**:
  1. Client Documentation.
  2. Prototypes, Wireframes, and Final Deliverables.
- **Risk Mitigation**: We rely on the versioning functionalities of M365 to restore documents.

# Architecture Strategy

Our architecture strategy focuses on **greenfield solutions**, emphasizing **visual modeling, collaboration, and lightweight documentation** over extensive textual specs.  

## Key Practices

### 1. Model Collaboratively
- **Action**: Informal team modeling sessions, stakeholder interviews, what-if discussions.  
- **Visual Approach**: Architectural stack diagrams, component diagrams, system context diagrams.  
- **Rationale**: Builds a shared understanding and robust architecture considering multiple scenarios.

### 2. Design the User Interface
- **Action**: Create **low-fidelity prototypes** and map UI flow with wireframes, validate with stakeholders.  
- **Visual Approach**: Wireframe diagrams and UI flow diagrams.  
- **Rationale**: Quick iteration, low overhead, early stakeholder feedback.

### 3. Document at a High Level
- **Action**: Compile diagrams and supporting documentation into a **single high-level architecture diagram**. 
- **Visual Approach**: Use diagrams as primary documentation, keep textual notes minimal.  
- **Rationale**: Lightweight documentation increases likelihood of updates, executable specs ensure architecture compliance.


# Code Development Strategy

Our code development strategy ensures **consistent, maintainable, and readable code**, aligned with Lean and Agile practices.

## 1. API Design – REST Principles
- **Requirement**: All backend services must expose APIs following **RESTful principles**.  

## 2. Naming Convention
- **Requirement**: All variables and parameters must follow a **consistent naming convention** depending on the technology and ecosystem.  

## 3. Code Documentation – Minimum 30% Comments
- **Requirement**: At least **30% of code lines must be comments**.  
- Comments should focus on **business logic and design decisions**, not only code description.  
- Use **docstrings** for functions, classes (if applicable), and modules.  



# Code Integration Strategy

Our code integration strategy ensures **quality, traceability, and continuous integration** in alignment with Lean and Agile principles.

## 1. Merge Strategy
- **Requirement**: All code and documentation must be integrated through **Pull Requests**.  
- Direct commits to the default branch (e.g., `main`) are **strictly forbidden**.

## 2. Pull Request
- **Requirement**: A Pull Request can only be merged if it meets all of the following:  
  1. The CI (Continuous Integration) pipeline passes successfully.  
  2. At least **1 reviewer approval** (not the author).  
  3. The **changelog** is updated with an entry describing the change (e.g., feature, fix, improvement).  

```mermaid
flowchart TD
    PR[Pull Request]
    CI[CI Pipeline Passes?]
    REVIEW[At least 1 Reviewer Approval?]
    CHANGELOG[Changelog Updated?]
    MERGE[Merged into Default Branch]

    PR --> CI
    CI -- Yes --> REVIEW
    CI -- No --> PR[Blocked]
    REVIEW -- Yes --> CHANGELOG
    REVIEW -- No --> PR[Blocked]
    CHANGELOG -- Yes --> MERGE
    CHANGELOG -- No --> PR[Blocked]
```

## 3. Branch Lifetime
- **Requirement**: Feature branches must be **short-lived** (less than one week) and deleted after being merged.  

## 4. Commit Naming Convention
- **Requirement**: Each commit must include the **User Story or task identifier**, followed by a short, clear description written in the imperative.  
- **Format**: `<US-ID>: <short description>`  
- **Example**: `US-123: add validation for user email format`

# Test Strategy

Our Test Strategy ensures **quality, reliability, and usability** while keeping the approach **lightweight and practical** for a student team.

## 1. Team Organization
- Every developer is responsible for creating **white-box unit tests** for each new feature.

## 2. Test Plan
- **Lightweight Test Strategy**: Provides clear and practical guidance while remaining concise.  
- **Rationale**: Reduces risk of oversight and ensures everyone can follow it effectively.

### a. Testing Approach
Testing follows a defined sequence to ensure system stability and user experience:  
1. **API Testing**: Validate response correctness and error handling first to guarantee reliability.  
2. **Usability Testing**: Confirm critical workflows are efficient and user-friendly after technical stability.  

## 3. Defect Reporting
- Any detected defect must be **reported and recorded**.  
- Defects found during development can be fixed immediately.

## Risk Management

Managing risks helps keep work flowing and value delivery smooth. Our approach is informal and focuses on **communication and collaboration** rather than rigid processes. The goal is to spot problems early, talk about them openly, and act quickly.

- **Choose Risk Strategy:** Align risk actions with project value.  
  Keep it simple – decide together how to handle risks, focusing on the ones that really matter. The goal isn’t to create complex plans but to make sure everyone knows what’s important.

- **Identify Risks:** Team discusses and lists potential issues.  
  Talk openly about possible problems. Write them down somewhere visible so the whole team can see and contribute. This keeps everyone aware and ready to help.

- **Classify and Score Risks:** Evaluate severity to prioritize attention.  
  Quickly decide which risks are serious and which can be monitored. No need for complicated scoring – just a shared understanding of what needs attention first.

- **Address a Threat:** Apply simple mitigation actions and track on the Kanban board.  
  Take action where needed, assign someone to follow up, and keep it visible. The Kanban board helps the team see what’s happening and stay coordinated.

**Goal:** Keep work moving, reduce surprises, and make sure everyone is talking and helping each other.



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

# Release Plan

```mermaid
flowchart TD
    Inception[Inception Phase] --> Construction[Construction Phase] --> Transition[Transition Phase]

    subgraph Notes
        N1["Internal releases: demos every 2 weeks"]
        N2["Rolling-wave planning: detailed at sprint start"]
        N3["Estimations: team + experienced individual guesses"]
        N4["Story points for high-level estimation"]
    end

    Construction --> N1
    Inception --> N2
    Inception --> N3
    Construction --> N4
```

### Phase Summary

| Phase | Weeks | Start | End | Overview | Stakeholders | Tools | Key Outputs |
|-------|-------|-------|-----|---------|--------------|-------|------------|
| Inception | 1–4 | Sep 10 | Oct 1 | Team setup, initial requirements, lifecycle definition | Client, Product, PO, Arch Owner | GitHub, Teams, MS365 | Playbook V1 (Oct 1) |
| Planning | 5–6 | Initial WoW | Oct 15 | Detailed vision, architecture, use cases| Client, PO, Dev Team | Figma, Miro/Draw.io, MS365, Teams, GitHub | KOM (Oct 8), Playbook V2 (Oct 15) |
| Execution | 7–13 | Oct 22 | Nov 19 | Incremental delivery, Kanban, backlog updates | Client, full team | GitHub Actions, JUnit, Npm/Vite, Spring Boot, React, Teams, Figma, ESLint/Prettier, Postman/Insomnia | Playbook V3, MVP release, flow reviews, Playbook V4 |
| Closure | 14–15 | MVP delivered | Final release | Consolidation, lessons learned | Client, PO, Arch Owner, team | GitHub releases, Teams, MS365 | Playbook V5, final release, project analysis |

### Key Decisions
- Team-managed releases: engagement and knowledge sharing.
- Rolling-wave planning: detailed upcoming activities, high transparency.
- Iteration length: 2 weeks each with internal release → consistent stakeholder value and feedback.
- Single Release: Due to the project’s short, predefined timeline

# Meetings

Our team follows a **Lean meeting structure**, keeping sessions short, purpose-driven, and focused on producing clear outcomes. Meetings serve as synchronization points to ensure alignment between students (team members) and stakeholders, considering our limited collective availability.  

---

## Kickoff Meeting Strategy

The **Kickoff Meeting** marks the start of the project lifecycle and represents our **Sprint 0** where we align on goals, expectations, structure, and collaboration methods before development begins.  
This meeting ensures that every participant (both team and client) understands the project vision, scope, and delivery roadmap.

### Objectives
- Align objectives and expectations with stakeholders.  
- Define the project scope, roadmap, and responsibilities.  
- Present team members, roles, and strengths.  
- Establish collaboration channels and meeting cadence.  
- Clarify next steps and ensure full alignment.  

```mermaid
flowchart TD
    A[Kickoff Meeting Start] --> B[Introduction & Background]
    B --> C[Define Objectives & Scope]
    C --> D[Plan Roadmap & Resources]
    D --> E[Assign Roles & Responsibilities]
    E --> F[Define Collaboration]
    F --> G[Review Next Steps]
    G --> H[Q&A and Wrap-Up]
    H --> I[Document Meeting Summary in Sharepoint]

    %% Labels explaining key principles
    A:::step -->|Sprint 0 Initialization| B
    C:::step -->|Clear Goals| D
    F:::step -->|Collaboration Agreements| G
    I:::step -->|Transparency & Documentation| End[Project Kickoff Complete]

```
## Weekly Meeting

The **Weekly Meeting** is used to ensure quick alignment on development progress, identifying blockers,
and enabling knowledge sharing among team members.

-   **Maximum duration:** **45 minutes**, to maintain focus, pace, and
    respect for collective availability.
-   **Frequency:** Weekly, at a fixed pre-agreed time.
-   **Format:** Fast, outcome-oriented, not for long discussions (those
    are spun off into specific follow-up sessions if needed).

### Objectives

-   Align weekly progress on development tasks.
-   Identify blockers and support needs between members.
-   Share relevant technical or process learnings (**knowledge
    sharing**).
-   Agree on improvements to the workflow.
-   Reinforce transparency and delivery cadence.

``` mermaid
flowchart TD
    A[Weekly Meeting Start] --> B[Quick Round - Progress Sync]
    B --> C[Discuss Blockers & Dependencies]
    C --> D[Identify Improvements / Process Adjustments]
    D --> E[Knowledge Sharing Highlight]
    E --> F[Confirm Priorities for Next Week]
    F --> G[Capture Actions & Responsible Owners]
    G --> H[Wrap-Up & Time Check]

    %% Lean labels
    A:::step -->|Max 45 min Timebox| B
    B:::step -->|Each Member Shares Status| C
    C:::step -->|Expose Constraints Early| D
    E:::step -->|Continuous Learning| F
    G:::step -->|Clarity on Next Steps| H[Weekly Sync Complete]
```

## Milestone Review
In the **Milestone Review** the team synchronizes with as many stakeholders as possible, making a demonstration of the current state of the solution and gathering feedback directly from the most relevant stakeholders. In the end, stakeholders are asked to make a go-forward decision.

- **Typical duration:** 1 hour
- **Frequency:** Every two weeks, at agreed upon time with stakeholders
- **Format:** Demonstration, followed by open discussion

### Objectives

- Demo the current state of the solution
- Gather feedback directly from stakeholders, enabling early course correction if necessary
- Get a go-forward decision:
  - continue as before
  - release internally
  - release to production

```mermaid
flowchart TD
    A[Milestone Review Start] --> B[All-hands Demo]
    B --> C[Open Discussion]
    C --> |Go-forward decision| E[Milestone Review Complete]

C:::step -->|Stakeholder feedback| E
```
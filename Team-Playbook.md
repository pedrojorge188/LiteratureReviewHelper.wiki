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
- **Weekly Meeting**: The team meets at least **once per week** to synchronize, plan, and discuss priorities.  
- **Asynchronous Work**: Outside the weekly meeting, team members work independently on their tasks, updating the **Kanban board** to keep everyone informed.  
- **Task Updates**: Progress is made visible through the Kanban board, which tracks work items, bottlenecks, and completed tasks.  

## Team Spirit & Principles
- **Lean Flow**: Work is pulled from the backlog and progressed incrementally, avoiding overloading team members.  
- **Flexibility**: Task allocation and deadlines are adapted to the availability of each member.  
- **Transparency**: Everyone can see what others are working on, enabling collaboration and avoiding duplicated effort.  
- **Continuous Improvement**: Even with a limited schedule, the team reflects regularly on what works and what can be improved.  

# Roles & Responsibilities


## Roles

| Role              | Responsibilities |
|------------------|----------------|
| **Product Owner** | - Works with stakeholders to identify and prioritize work<br>- Helps the team understand stakeholders’ needs<br>- Facilitates effective interaction between the team and stakeholders |
| **Architecture Owner** | - Guides the team through architecture and design decisions |
| **Team Members** | - Collaborate to produce the solution<br>- Possess one or more specialties (testing, programming, DevOps, etc.) |

## Team by Role

| Role              | Assignment |
|------------------|------------|
| **Product Owner** | Pedro Jorge |
| **Architecture Owner** | Rafael Cardoso |
| **Team Members** | Alberto Varandas<br>Jorge Martins<br>João Santos<br>José Cruz<br>Rodrigo Duarte<br>Francisco Simões<br>Pedro Jorge<br>Rafael Cardoso |

## Proposed Technology Stack

- **Frontend:** React (Javascript)
- **Backend:** Spring Boot (Java)  
- **Build & Deployment:** Maven, GitHub Actions (CI/CD)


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
    noteB["Pull just-in-time\nRespect WIP limits"] --> B
    noteC["Peer review\nQuality checks\nAutomated pipeline validation"] --> C
    noteD["Only reviewers finalize Done\nBoard updated in real-time"] --> D
```

# Documenting Scope

Our scope management follows a **Lean/Agile workflow**, using Epics, User Stories, and continuous backlog refinement to ensure clarity and alignment.

```mermaid
flowchart LR
    A[Define Epics] --> B[Break into User Stories]
    B --> C[Prioritize Backlog]
    C --> D[Ongoing Scope Management]
    
    subgraph Kanban Board
        A_card[Epic Card] 
        B_card[User Story Card] 
        C_card[To Do / In Progress / In Review / Done] 
        D_card[Updated Cards Reflect Scope]
    end
    
    A --> A_card
    B --> B_card
    C --> C_card
    D --> D_card
```

# Architecture Strategy

Our architecture strategy focuses on **greenfield solutions**, emphasizing **visual modeling, collaboration, and lightweight documentation** over extensive textual specs.  

## Key Practices

### 1. Align with Reference Architectures
- **Action**: Review existing reference architectures and use them if possible. Document deviations.  
- **Visual Approach**: Diagram the reference architecture vs. our solution.  
- **Rationale**: Frees the team to focus on other solution aspects and leverages known solutions.

### 2. Explore with Spikes and Proofs of Concept
- **Action**: Define uncertainties, create timeboxed spikes or PoCs, document findings.  
- **Visual Approach**: Diagrams showing experiment setups, technologies explored, and outcomes.  
- **Rationale**: Hands-on exploration reduces risk and accelerates construction phase.

### 3. Model Collaboratively
- **Action**: Informal team modeling sessions, stakeholder interviews, what-if discussions.  
- **Visual Approach**: Architectural stack diagrams, component diagrams, system context diagrams.  
- **Rationale**: Builds a shared understanding and robust architecture considering multiple scenarios.

### 4. Model Business Processes
- **Action**: Document workflows, model events and interactions, validate with stakeholders.  
- **Visual Approach**: Business process diagrams, event models, sequence diagrams.  
- **Rationale**: Ensures the team understands the problem and how data flows through the solution.

### 5. Design the User Interface
- **Action**: Create **low-fidelity prototypes** and map UI flow with wireframes, validate with stakeholders.  
- **Visual Approach**: Wireframe diagrams and UI flow diagrams.  
- **Rationale**: Quick iteration, low overhead, early stakeholder feedback.

### 6. Document at a High Level
- **Action**: Compile diagrams and supporting documentation into a **single high-level architecture document**. Include **executable specifications** where possible.  
- **Visual Approach**: Use diagrams as primary documentation, keep textual notes minimal.  
- **Rationale**: Lightweight documentation increases likelihood of updates, executable specs ensure architecture compliance.

```mermaid
flowchart TD
    A[Business Processes] --> B[Event Models]
    B --> C[Component Diagram]
    C --> D[Architecture Stack]
    D --> E[UI Wireframes & Flow]
```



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
- **Requirement**: Feature branches must be **short-lived** (ideally less than one week) and deleted after being merged.  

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
2. **Compatibility Testing**: Verify system works across current versions of major browsers.  
3. **Usability Testing**: Confirm critical workflows are efficient and user-friendly after technical stability.  
4. **Testing Coverage**: Ensure **minimum 75% coverage** across the backend codebase.

### b. Test Environments and Tools
- **Backend**: JUnit 5 and Mockito. Tests run primarily on developer workstations.  
- **Frontend**: Manual usability testing to validate user flows and interaction quality.

## 3. Defect Reporting
- Any detected defect must be **reported and recorded**.  
- Defects found during development can be fixed immediately, but:  
  - A **card or work item** must be created for the defect.  
  - The related code must be **re-tested** to ensure the fix is effective.



# Vision Strategy

Our Vision Strategy ensures that the team and stakeholders have a **shared understanding of the problem, goals, and expected outcomes**, guiding technical work throughout the project.

## 1. Conduct a Kickoff Meeting
- Invite all key stakeholders and team members.  
- Ask stakeholders to present the **main problem, goals, and expected outcomes**.  
- Allow the team to ask **clarifying questions** to ensure full understanding.

## 2. Document the Vision
- Record the **problem statement, goals, and expectations** in a shared digital document.  
- Ensure all team members have **access** for future reference.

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
- Estimation strategy: team + experienced individual guesses to encourage discussion.
- Story points: quick high-level estimates, facilitates burndown tracking.
- Iteration length: 2 weeks with internal releases → consistent stakeholder value and feedback.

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

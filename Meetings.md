Our team follows a **Lean meeting structure**, keeping sessions short, purpose-driven, and focused on producing clear outcomes. Meetings serve as synchronization points to ensure alignment between students (team members) and stakeholders, considering our limited collective availability.  

---

## Kickoff Meeting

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

**DA reference:**
> Inception -> Develop Common Vision -> Communicate the Vision, The Kickoff Meeting is the team primary method to communicate the project vision and align all stakeholders at the start of Inception. It provides a transparent, collaborative forum to share objectives, scope, and delivery strategy, ensuring everyone understands how the team intends to proceed. This approach effectively builds a shared understanding, strengthens team cohesion, and publicly signals the official start of the project

## Weekly Meetings

### 1. Checkpoint Meeting (15 minutes)

**Purpose:**\
A short, focused alignment meeting to ensure clarity on ongoing tasks
and early detection of blockers.

**Duration:** 15 minutes\
**Frequency:** Weekly

**Agenda:**\
- Quick task status update\
- Identification of immediate blockers\
- Alignment on priorities for the week

------------------------------------------------------------------------

### 2. Review Meeting (25--35 minutes)

**Purpose:**\
A review-oriented session focused on progress evaluation, quality
checks, and identifying improvements.

**Duration:** 25--35 minutes\
**Frequency:** Weekly

**Agenda:**\
- Review of completed or near-completed work\
- Validation of progress against goals\
- Discussion of risks, challenges, and improvements\
- Alignment on workflow updates and next steps

**DA reference:**
> Construction -> Produce a Pontecially Consumable Solution -> Organize the Work, The team chose a Weekly Meeting to plan, coordinate, and guide their work in a lightweight, recurring fashion. During the meeting, team members align on progress, expose blockers, share knowledge, and adjust priorities, which ensures the work is organized effectively for the upcoming week. This approach ensures the team plans small batches of work, coordinates frequently, and adjusts as situations evolve. It provides transparency, enables timely interventions, and helps maintain focus on delivering value while minimizing overhead.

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

**DA reference:**
> Ongoing → Govern Team → Provide Transparency & Milestone Review Strategy, The team conducts lightweight milestone reviews to provide transparency and validate progress at regular intervals. By demonstrating the solution and obtaining direct stakeholder feedback, the team enables informed go-forward decisions while minimizing overhead. This approach ensures consistent, low-cost governance and maintaining agility without the burden of formal, document-heavy reviews.
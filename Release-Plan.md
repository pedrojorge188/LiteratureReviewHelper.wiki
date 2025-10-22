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
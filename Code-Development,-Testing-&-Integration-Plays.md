## Code Development
Ensure consistent, readable, and maintainable code through shared standards.

### When to use
Throughout coding and review activities.

### Steps to achieve
1. Apply RESTful API principles for backend design
2. Apply naming conventions per tech stack
3. Ensure at least 30% of code lines are comments
  * comments should focus on business logic and design decisions, not only code description
  * use docstrings for functions, classes and modules, where applicable

### Outcomes
* High code readability and maintainability
* Easier collaboration and onboarding
* Reduced defects due to misinterpretation

## Testing
Adopt a simple, effective testing approach that ensures system stability and usability without heavy overhead. Keep it practical and maintainable for a small team.

### When to use
Continuously during development and prior to key integration or release milestones.

### Steps to achieve
1. Each developer must follow a two-step testing sequence
  * API Testing: verify correctness, reliability, and error handling first
  * Usability Testing: validate critical workflows and user experience after core functions are stable

**DA Reference:**
> Inception > Develop a Test Strategy > Level of Detail of Test Plan, The team chose a Lightweight overview because it provides clear, concise, and practical guidance for the team while remaining concise and practical. Additionally, there is no risk of senior developers overlooking it.

### Outcomes
* Reliable, user-friendly solution with minimal test overhead
* Team-wide understanding of testing priorities

## Usability Testing: ISO 9241-11 Framework
This framework outlines the metrics based on the internationally recognized **ISO 9241-11** usability testing standard. This approach focuses on three core components: **Effectiveness**, **Efficiency**, and **Satisfaction**.

### When to Use
* **After Core Feature Stability:** Conduct usability testing once the functionality being tested is stable and has passed the **API Testing** step (i.e., the function works, now we check *how well* it works for the user).
* **Prior to Major Milestones:** Execute formal tests before a **key release** (e.g., Alpha, Beta, Production Candidate) or a significant **integration point** to capture feedback when changes can still be made efficiently.

### Steps to Achieve
1.  **Define Critical Workflows:** Identify the **2-5 most important tasks** a user must complete successfully (e.g., **A core process, a main administrative function, or a key information retrieval task**).
2.  **Establish Success Criteria:** For each task, define the minimum acceptable metric targets (e.g., TSR > 90%, Average TCT < 60 seconds).
3.  **Execute Task Scenarios:** Observe or log user interactions as they attempt the tasks, focusing on capturing the data for the three metric categories:

#### I. Effectiveness Metrics (Task-Based)
| **Metric** | **Measurement/Definition** | **Calculation** |
| :--- | :--- | :--- |
| **Task Success Rate (TSR)** | Binary measure (**Pass/Fail**). | $$\frac{\text{Number of successfully completed tasks}}{\text{Number of tasks attempted}} \times 100\%$$ |
| **Error Rate** | Count the number of incorrect actions a user takes while attempting a task. | (Count-based) |

#### II. Efficiency Metrics (Performance-Based)
| **Metric** | **Measurement/Definition** | **Calculation** |
| :--- | :--- | :--- |
| **Task Completion Time (TCT)** | Time taken by a user to complete a specific task. | Average time needed to complete a specific task. |
| **Clicks to Completion** | The total number of mouse clicks or taps required to complete a task. | (Count-based) |

#### III. Satisfaction Metrics (Survey-Based)
| **Survey Type** | **Method** | **Value** |
| :--- | :--- | :--- |
| **Per-Task** | **Single Ease Question (SEQ)** on a 7-point Likert Scale. | Provides immediate, task-specific qualitative context. |
| **Overall System** | **System Usability Scale (SUS)** (10 questions). | Provides a single, standardized, quantitative score (0-100) for overall subjective usability. |

4.  **Analyze and Prioritize:** Review the data. Any metric falling below the established success criteria must be addressed and prioritized for improvement in the next development sprint.

### Outcomes
* **Quantifiable Usability Data:** Moving beyond subjective feedback to measurable data points in **Effectiveness, Efficiency, and Satisfaction**.
* **Targeted Improvements:** A clear understanding of *where* and *why* users struggle (high error rates, long completion times, low satisfaction).
* **User-Centric Design:** Reinforces a team culture that prioritizes the user experience alongside technical stability.
* **Minimal Overhead:** Uses standardized, proven metrics (**SUS, SEQ**) that are easy to calculate and benchmark.

## Code Integration
Keep the main branch stable while ensuring quality and traceability by integrating code frequently through disciplined pull requests.

### When to use
Before merging any new feature or fix.

### Steps to achieve
1. Use Pull Requests for all changes
  * direct commits to the default branch are strictly forbidden
  * Pull Request titles must include the user story or task identifier, followed by a short, clear description written in the imperative
    * **Format**: `<US-ID>: <short description>`  
    * **Example**: `US-123: add validation for user email format`
2. Enforce merge conditions:
  * CI pipeline must pass successfully
  * At least one team member who's not the author must review and approve the change
  * An entry is added to the changelog describing the change
  * Only the person that created the PR can complete it
3. Keep branches short lived (<1 week) and delete them after merge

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

**DA Reference:**
> Construction > Accelerate Value Delivery > Choose an SCM Branching Strategy, The team chose a Branch by task/story approach (feature-branch) as it promotes clean version control and reduces merge conflicts by isolating work per feature. It also supports parallel development, allowing multiple team members to work independently without interfering with each other’s code

> Construction > Accelerate Value Delivery > Maintain Traceability, The team chose to maintain traceability manually. Even though it requires additional manual effort, this approach trades speed for greater confidence, auditability, and contextual clarity.

> Construction > Accelerate Value Delivery > Optimize Work & Construction > Accelerate Value Delivery > Verify Quality of Work, The team chose Informal reviews, Quality checklist, Static analysis and Definition of Done as informal reviews (code/peer review) present an excellent opportunity to exchange not only technical knowledge of the tech stack, but also knowledge of the solution without the overhead imposed by a formal review; creating a quality checklist that reviewers must verify before approving new code makes the process more objective and guarantees that a minimum level of quality of the product, while also increasing the chance that what the team develops meets customer expectations.


### Outcomes
* High-quality, traceable commits
* Stable main branch

## Defect Management
Track, communicate, and address defects quickly to maintain flow and prevent recurring issues.

### When to use
Whenever a defect is detected — during development, testing, or user review.

### Steps to achieve
1. Make defects visible by creating new tasks in the Kanban board
2. Defects found during development can be fixed immediately

### Outcomes
* Clear visibility into system stability and quality
* Reduced technical debt and faster resolution time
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
### Outcomes
* High-quality, traceable commits
* Stable main branch
### Code Integration Strategy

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
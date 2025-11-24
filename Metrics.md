## Metrics

The team follows a Lean Kanban–inspired measurement philosophy, emphasizing qualitative feedback, transparency, and continuous flow over heavy or prescriptive metric systems. As the team has matured, it has introduced a small, purposeful set of delivery and quality metrics that support continuous improvement without creating measurement overhead. These metrics focus on **code quality**, **workflow consistency**, and **team collaboration**.

---

## Current Metrics and Evaluation Approach

### **1. Code Quality Metrics**

#### **Code Coverage**
The team monitors automated test coverage to ensure that critical logic is validated and maintainability remains high. Coverage is not treated as a target to maximize; instead, the team looks for **stability and meaningful trends** rather than strict thresholds. Fluctuations are reviewed during retrospectives to determine whether they result from new features, refactoring, or areas that require additional testing.

#### **SonarQube Issues**
Static analysis results are reviewed with a focus on **severity over quantity**. Only issues that present risks to maintainability, reliability, or security receive attention. Low-severity or informational findings are monitored but do not trigger mandatory rework unless they indicate recurring or emerging patterns.

---

### **2. Collaboration and Workflow Metrics**

#### **Pull Request Activity and Review Quality**
The team tracks the number of pull requests and ensures that **cross-checking peer reviews** are consistently performed. The intent is not to maximize PR volume but to promote steady flow, shared ownership, and high-quality collaboration. The **quality and timeliness** of review feedback are valued more than numerical PR counts.

#### **Meetings Compliance**
Weekly synchronization sessions and milestone reviews help maintain alignment and enable continuous reflection. Compliance with this cadence is monitored to ensure communication remains predictable and effective. The emphasis is on the **value and effectiveness** of these touchpoints, not on attendance for its own sake.

---

### **3. Delivery Pipeline Metrics**

#### **CI/CD Stability**
The team monitors build and deployment pipeline outcomes, aiming to maintain **stable and reliable CI/CD executions**. Build failures are treated as learning opportunities, with attention given to:
- time required to resolve issues,
- recurrence of similar failures,
- confidence in automated validation.

The goal is to ensure a predictable, trustworthy pipeline that supports continuous delivery.

---

**DA Reference**

> **Ongoing → Organize Metrics → Choose Measurement Focus**  
> The team uses a combination of lightweight quantitative indicators and qualitative insights to understand value delivery, code health, and collaboration effectiveness. Metrics are used to **inform decisions**, not dictate them.

Aligned with DA guidance, the team emphasizes:
- **outcomes over outputs**,  
- **learning over compliance**,  
- **flow and quality over volume-based tracking**.

This reflects the principle of applying “just enough” measurement to support transparency, reflection, and continuous improvement.

# 📦 Order Returns Process Redesign: Business Analysis Case Study (Jira)

A complete Business Analyst deliverable set for one real-world style problem: an online retailer whose refunds take too long and cost too much to handle. It follows the work from the first stakeholder question to user acceptance testing, with the backlog ready to import into Jira.

**Skills shown:** requirements gathering · BRD · as-is / to-be process mapping · gap analysis · user stories with acceptance criteria · MoSCoW prioritisation · Jira backlog · UAT planning · KPI definition

> The company, people and figures are fictional and were created for this case study.

---

### 📌 The problem

> *"Customers are angry about refunds, and my team spends all day on returns emails."* (Head of Customer Support)

| Baseline metric | Value |
|---|---|
| Average return-to-refund time | 9.4 days |
| Returns handled manually per day | ~120 |
| Support tickets about refund status | 38% of all tickets |
| Return requests rejected for missing details | 1 in 5 |

**Goal:** refund in **4 days or less** and cut "where is my refund?" tickets by **50%** within two quarters.

---

### 🗂 Deliverables

| # | Document | What it covers |
|---|---|---|
| 1 | [Business Requirements Document](BRD.md) | Scope, stakeholders, business and functional requirements, KPIs, risks |
| 2 | [Process maps](process_maps.md) | As-is and to-be returns flow, with the gap analysis between them |
| 3 | [User stories](user_stories.md) | 3 epics, 12 stories with Given / When / Then acceptance criteria and MoSCoW priority |
| 4 | [Jira backlog import](jira_backlog.csv) | The same stories as a CSV ready for **Jira → Import issues from CSV** |
| 5 | [UAT test plan](uat_test_cases.md) | 12 test cases tied to the stories, with entry and exit criteria |

---

### 🔄 How the work was done

```mermaid
flowchart LR
    A[Stakeholder interviews<br/>Support, Warehouse, Finance] --> B[As-is process map]
    B --> C[Gap & root-cause analysis]
    C --> D[BRD sign-off]
    D --> E[Epics & user stories<br/>MoSCoW]
    E --> F[Jira backlog<br/>3 sprints]
    F --> G[UAT with users]
    G --> H[KPI tracking<br/>after go-live]
```

---

### 🔍 Root causes found

1. **Return requests arrive by email,** so details are missing and agents chase customers.
2. **The warehouse checks items on paper.** Finance only learns that an item is back when the sheet is typed up the next day.
3. **Refunds are approved one by one in finance,** with no rule for low-value items.
4. **Customers get no status updates,** so they raise tickets to ask.

### ✅ Proposed solution

- A self-service return form in the app with mandatory reason, photos and pickup slot.
- Warehouse scanning that updates the return status instantly.
- Auto-approval of refunds under ₹2,000 when the item passes inspection.
- Automatic SMS, email and app notifications at every status change.
- A returns KPI dashboard for support and finance leads.

### 🎯 Expected impact

| KPI | Baseline | Target |
|---|---|---|
| Return-to-refund time | 9.4 days | ≤ 4 days |
| Refund-status tickets | 38% of tickets | ≤ 19% |
| Requests rejected for missing details | 20% | ≤ 5% |
| Manual approvals per day | ~120 | ≤ 30 |

---

👤 **Premveer Yadav** · Business Analyst · [LinkedIn](https://www.linkedin.com/in/premveeryadavofficial/)

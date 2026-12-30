# User Stories: Returns & Refunds Redesign

Prioritised with **MoSCoW**. Story points use the Fibonacci scale. Each story traces back to a functional requirement in the [BRD](BRD.md).

| Priority | Stories | Points |
|---|---|---|
| Must | 8 | 30 |
| Should | 3 | 13 |
| Could | 1 | 3 |
| **Total** | **12** | **46** |

---

## RET-E1: Self-service return request

### RET-1 · Must · 5 pts · Sprint 1
**As a** customer, **I want** to start a return from my order page, **so that** I do not have to email support.

*Traces to:* FR-1

**Acceptance criteria**
- **Given** my order was delivered in the last 7 days, **when** I open the order, **then** I see a "Return item" button.
- **Given** my order was delivered more than 7 days ago, **when** I open the order, **then** the button is hidden and the return policy is shown.

### RET-2 · Must · 2 pts · Sprint 1
**As a** customer, **I want** to choose a return reason from a list, **so that** support knows why I am returning.

*Traces to:* FR-2

**Acceptance criteria**
- **Given** I am on the return form, **when** I try to submit without a reason, **then** I see "Please choose a reason" and cannot submit.

### RET-3 · Must · 3 pts · Sprint 1
**As a** customer, **I want** to upload up to 3 photos for a damaged or wrong item, **so that** my claim is accepted first time.

*Traces to:* FR-2

**Acceptance criteria**
- **Given** I chose "Damaged" or "Wrong item", **when** I submit with no photo, **then** I am asked to add at least one photo.
- **Given** I add a 4th photo, **when** I upload it, **then** I see "Maximum 3 photos".

### RET-4 · Must · 5 pts · Sprint 1
**As a** customer, **I want** to pick a pickup slot, **so that** I am home when the courier comes.

*Traces to:* FR-3

**Acceptance criteria**
- **Given** the courier API returns slots, **when** I open the slot picker, **then** I see slots for the next 3 days.
- **Given** the courier API is down, **when** I open the slot picker, **then** I see "We will call you to book a pickup" and support gets a task.

---

## RET-E2: Warehouse inspection & refund approval

### RET-5 · Must · 5 pts · Sprint 2
**As a** warehouse associate, **I want** to scan a returned parcel and mark pass or fail, **so that** the return status updates without paperwork.

*Traces to:* FR-4

**Acceptance criteria**
- **Given** a parcel has a valid return barcode, **when** I scan it, **then** the status changes to "Received".
- **Given** I mark the item "Fail", **when** I save, **then** I must choose a fail reason.

### RET-6 · Should · 5 pts · Sprint 2
**As a** finance controller, **I want** refunds under ₹2,000 that pass inspection to be approved automatically, **so that** my team only reviews risky refunds.

*Traces to:* FR-6

**Acceptance criteria**
- **Given** a ₹1,499 item passed inspection, **when** inspection is saved, **then** the refund is approved with approver "System".
- **Given** a ₹2,000 item passed inspection, **when** inspection is saved, **then** the refund goes to the finance queue.

### RET-7 · Must · 3 pts · Sprint 2
**As a** finance executive, **I want** a queue of refunds of ₹2,000 or more with the inspection photos, **so that** I can approve them within 24 hours.

*Traces to:* FR-7

**Acceptance criteria**
- **Given** a refund has waited more than 24 hours, **when** I open the queue, **then** it is highlighted in red at the top.

### RET-8 · Must · 2 pts · Sprint 2
**As a** finance controller, **I want** every approval logged with who, when and why, **so that** we pass audits.

*Traces to:* NFR

**Acceptance criteria**
- **Given** any refund is approved, **when** I open its history, **then** I see approver, time and reason.

---

## RET-E3: Customer updates & reporting

### RET-9 · Must · 5 pts · Sprint 3
**As a** customer, **I want** an SMS, email and app update at every status change, **so that** I never need to ask where my refund is.

*Traces to:* FR-5

**Acceptance criteria**
- **Given** my return is scanned at the warehouse, **when** the scan is saved, **then** I get a "Received" update within 5 minutes.

### RET-10 · Should · 3 pts · Sprint 3
**As a** support agent, **I want** to see the full return timeline on the customer screen, **so that** I can answer questions in one look.

*Traces to:* FR-5

**Acceptance criteria**
- **Given** a customer calls about a return, **when** I open their order, **then** I see each status with date and time.

### RET-11 · Should · 5 pts · Sprint 3
**As a** head of customer experience, **I want** a daily returns dashboard, **so that** I can track refund time and top reasons.

*Traces to:* FR-8

**Acceptance criteria**
- **Given** it is 9 am, **when** I open the dashboard, **then** I see yesterday's volume, average refund time, top 5 reasons and auto-approval rate.

### RET-12 · Could · 3 pts · Sprint 3
**As a** risk analyst, **I want** customers with more than 3 returns in 30 days flagged, **so that** possible abuse is reviewed.

*Traces to:* FR-9

**Acceptance criteria**
- **Given** a customer raises a 4th return in 30 days, **when** the request is submitted, **then** it is tagged "Review" and auto-approval is switched off for it.


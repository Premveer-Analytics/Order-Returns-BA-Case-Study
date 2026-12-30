# Business Requirements Document: Returns & Refunds Redesign

| Item | Detail |
|---|---|
| Project | Returns & Refunds Redesign |
| Version | 1.0 (approved) |
| Author | Premveer Yadav, Business Analyst |
| Sponsor | Head of Customer Experience |
| Status | Signed off by Support, Warehouse, Finance and Product |

---

## 1. Background
The company handles about 120 returns a day. Customers request returns by email, the warehouse records inspections on paper and finance approves every refund by hand. Refunds take 9.4 days on average, and 38% of support tickets ask about refund status.

## 2. Objectives
| ID | Objective | Measure |
|---|---|---|
| OBJ-1 | Refund customers faster | Return-to-refund time ≤ 4 days |
| OBJ-2 | Reduce support load | Refund-status tickets down 50% |
| OBJ-3 | Get complete requests first time | Rejections for missing details ≤ 5% |
| OBJ-4 | Reduce manual finance work | Manual approvals ≤ 30 a day |

## 3. Scope
**In scope:** return requests from the app and website, pickup scheduling, warehouse inspection, refund approval, customer notifications, returns reporting.
**Out of scope:** exchanges, marketplace-seller returns, changes to the return policy itself.

## 4. Stakeholders
| Stakeholder | Role | Interest |
|---|---|---|
| Head of Customer Experience | Sponsor | Fewer tickets, happier customers |
| Support team lead | User | Less manual chasing |
| Warehouse manager | User | Simple scanning, no extra paperwork |
| Finance controller | Approver | Control over refund risk |
| Product manager | Owner of the app | Fits the app roadmap |
| Logistics partner | External | Pickup slot integration |

## 5. Business requirements
| ID | Requirement | Priority |
|---|---|---|
| BR-1 | Customers must be able to raise a return without contacting support | Must |
| BR-2 | Every return must have a reason, photos (for damage claims) and a pickup slot | Must |
| BR-3 | Return status must be visible to customers and agents in real time | Must |
| BR-4 | Low-value refunds must not need manual approval | Should |
| BR-5 | Leaders must see returns KPIs daily | Should |
| BR-6 | The system should flag customers with unusually high return rates | Could |

## 6. Functional requirements
| ID | Requirement | Traces to |
|---|---|---|
| FR-1 | Return form in app and website for orders delivered in the last 7 days | BR-1 |
| FR-2 | Mandatory fields: reason (list), comments, up to 3 photos for "damaged" or "wrong item" | BR-2 |
| FR-3 | Pickup slot selection from the logistics partner's available slots | BR-2 |
| FR-4 | Warehouse scans the return barcode and records pass / fail with a reason | BR-3 |
| FR-5 | Status changes (Requested, Picked up, Received, Inspected, Refunded) are pushed by SMS, email and app | BR-3 |
| FR-6 | Refunds under ₹2,000 that pass inspection are approved automatically | BR-4 |
| FR-7 | Refunds of ₹2,000 or more go to a finance approval queue with a 24-hour target | BR-4 |
| FR-8 | Daily dashboard: volume, refund time, top reasons, auto-approval rate | BR-5 |
| FR-9 | Flag customers with more than 3 returns in 30 days for review | BR-6 |

## 7. Non-functional requirements
- Status updates reach the customer within 5 minutes of a scan.
- The return form loads in under 2 seconds on a 4G connection.
- All approvals are logged with who, when and why for audit.

## 8. KPIs and success criteria
Measured for 8 weeks after go-live against the baseline in the README. The project is successful if OBJ-1 and OBJ-2 targets are met.

## 9. Assumptions, constraints and risks
| Type | Item | Mitigation |
|---|---|---|
| Assumption | Logistics partner exposes a pickup-slot API | Confirmed in discovery call |
| Constraint | Warehouse has 6 scanners for 3 shifts | Buy 4 more scanners (budget approved) |
| Risk | Auto-approval could be abused | ₹2,000 cap and FR-9 high-return flag |
| Risk | Agents keep using email out of habit | Close the returns inbox 2 weeks after go-live |

## 10. Sign-off
| Name | Role | Decision |
|---|---|---|
| Head of Customer Experience | Sponsor | Approved |
| Finance Controller | Approver | Approved with the ₹2,000 cap |
| Warehouse Manager | User | Approved |
| Product Manager | Owner | Approved for Q1 roadmap |

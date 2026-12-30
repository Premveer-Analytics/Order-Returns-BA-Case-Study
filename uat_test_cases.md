# UAT Test Plan: Returns & Refunds Redesign

**Entry criteria:** all Must stories pass QA; test data loaded (10 delivered orders, 3 under 7 days old, items above and below ₹2,000).
**Exit criteria:** 100% of Must tests pass, no open Critical or High defects, sign-off from Support, Warehouse and Finance leads.

| Test ID | Story | Scenario | Expected result | Tester | Result |
|---|---|---|---|---|---|
| UAT-01 | RET-1 | Given my order was delivered in the last 7 days, when I open the order | I see a "Return item" button | Support lead | ☐ Pass ☐ Fail |
| UAT-02 | RET-2 | Given I am on the return form, when I try to submit without a reason | I see "Please choose a reason" and cannot submit | Support lead | ☐ Pass ☐ Fail |
| UAT-03 | RET-3 | Given I chose "Damaged" or "Wrong item", when I submit with no photo | I am asked to add at least one photo | Support lead | ☐ Pass ☐ Fail |
| UAT-04 | RET-4 | Given the courier API returns slots, when I open the slot picker | I see slots for the next 3 days | Support lead | ☐ Pass ☐ Fail |
| UAT-05 | RET-5 | Given a parcel has a valid return barcode, when I scan it | The status changes to "Received" | Warehouse & Finance | ☐ Pass ☐ Fail |
| UAT-06 | RET-6 | Given a ₹1,499 item passed inspection, when inspection is saved | The refund is approved with approver "System" | Warehouse & Finance | ☐ Pass ☐ Fail |
| UAT-07 | RET-7 | Given a refund has waited more than 24 hours, when I open the queue | It is highlighted in red at the top | Warehouse & Finance | ☐ Pass ☐ Fail |
| UAT-08 | RET-8 | Given any refund is approved, when I open its history | I see approver, time and reason | Warehouse & Finance | ☐ Pass ☐ Fail |
| UAT-09 | RET-9 | Given my return is scanned at the warehouse, when the scan is saved | I get a "Received" update within 5 minutes | Support lead | ☐ Pass ☐ Fail |
| UAT-10 | RET-10 | Given a customer calls about a return, when I open their order | I see each status with date and time | Support lead | ☐ Pass ☐ Fail |
| UAT-11 | RET-11 | Given it is 9 am, when I open the dashboard | I see yesterday's volume, average refund time, top 5 reasons and auto-approval rate | Support lead | ☐ Pass ☐ Fail |
| UAT-12 | RET-12 | Given a customer raises a 4th return in 30 days, when the request is submitted | It is tagged "Review" and auto-approval is switched off for it | Support lead | ☐ Pass ☐ Fail |

## Defect severity

| Severity | Meaning | Go-live? |
|---|---|---|
| Critical | Refund wrong or not issued | Blocks go-live |
| High | A Must story does not work | Blocks go-live |
| Medium | Workaround exists | Fix in next sprint |
| Low | Cosmetic | Backlog |

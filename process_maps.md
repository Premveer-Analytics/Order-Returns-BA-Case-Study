# Process Maps: Returns & Refunds

## As-is process (9.4 days on average)

```mermaid
flowchart TD
    A([Customer wants to return]) --> B[Emails support]
    B --> C{Details complete?}
    C -- No, 1 in 5 --> D[Agent emails customer<br/>and waits 1-2 days]
    D --> C
    C -- Yes --> E[Agent books pickup<br/>by phone with courier]
    E --> F[Item reaches warehouse]
    F --> G[Inspection recorded<br/>on paper sheet]
    G --> H[Sheet typed into<br/>spreadsheet next day]
    H --> I[Finance approves<br/>every refund by hand]
    I --> J([Refund issued])
    B -.-> K[Customer asks for status<br/>= support ticket]
    F -.-> K
    I -.-> K
```

## To-be process (target ≤ 4 days)

```mermaid
flowchart TD
    A([Customer wants to return]) --> B[Self-service return form<br/>reason, photos, pickup slot]
    B --> C[Pickup booked automatically<br/>via courier API]
    C --> D[Item reaches warehouse]
    D --> E[Barcode scan + pass/fail<br/>status updates instantly]
    E --> F{Passed and under ₹2,000?}
    F -- Yes --> G[Auto-approved]
    F -- No --> H[Finance queue<br/>24-hour target]
    G --> I([Refund issued])
    H --> I
    B -.-> N[Automatic SMS / email / app<br/>update at every step]
    E -.-> N
    I -.-> N
```

## Gap analysis

| Step | As-is | To-be | Gap closed by | Time saved |
|---|---|---|---|---|
| Request | Free-text email | Structured form with mandatory fields | FR-1, FR-2 | ~1.5 days |
| Pickup | Agent phones courier | Slot booked through API | FR-3 | ~1 day |
| Inspection | Paper sheet, typed next day | Barcode scan, live status | FR-4 | ~1 day |
| Approval | Manual for every refund | Auto under ₹2,000, queue above | FR-6, FR-7 | ~1.5–2 days |
| Status | Customer must ask | Proactive notifications | FR-5 | Fewer tickets |

## RACI for the new process

| Activity | Support | Warehouse | Finance | Product |
|---|---|---|---|---|
| Handle return exceptions | R/A | C | I | I |
| Inspect and scan returns | I | R/A | I | I |
| Approve refunds ≥ ₹2,000 | I | I | R/A | I |
| Maintain return form and rules | C | C | C | R/A |
| Review returns KPIs weekly | R | R | R | A |

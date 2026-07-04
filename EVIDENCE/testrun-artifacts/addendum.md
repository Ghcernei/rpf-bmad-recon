# Addendum — Health Pay Later

Downstream-owner detail that does not belong in the 1-page brief. Consumers: PRD workflow, solution design, compliance workstream.

## Risk-carrier options considered

| Option | Pros | Cons | Status |
|---|---|---|---|
| Partner lender (white-label) | Fast to market, no license needed, risk off balance sheet | Margin share, dependency, slower product iteration | Preferred for v1 [ASSUMPTION] |
| Platform's own regulated entity | Full margin, full control of UX and risk model | Licensing lead time, capital requirements, collections capability to build | Vision-stage (post-v1) |
| Provider carries risk | Zero platform exposure | Defeats the core value proposition (providers do not want to be lenders) | Rejected |

## Regulatory scoping checklist (gating, pre-build)

- Consumer-credit / installment-lending licensing regime in each launch market; whether merchant-settled BNPL is exempt or in scope.
- Medical-debt-specific consumer protections (some jurisdictions restrict interest, collections practices, or credit-bureau reporting on medical debt).
- Health-adjacent data: the payment platform learns treatment context from merchant category and bill metadata — assess whether this triggers health-data privacy obligations.
- Affordability/creditworthiness assessment requirements for instant approvals.
- Disclosure requirements at point of offer (total cost, schedule, missed-payment consequences) inside a compact checkout UI.

## Parked ideas (not v1)

- Pre-treatment financing quotes ("know your plan before you book").
- Insurance-claim integration to auto-compute patient responsibility.
- Employer / benefits-account integrations.
- Extension to adjacent unplanned-essential verticals (veterinary, urgent repairs).

## Notes on evidence quality

Produced in a non-interactive run without web-research validation: no market sizing, competitor teardown, or regulatory verification was performed. All market-shaped claims carry [ASSUMPTION] status until validated (suggested: bmad-market-research, bmad-domain-research).

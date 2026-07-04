---
title: "Product Brief: Health Pay Later"
status: draft
created: 2026-07-05
updated: 2026-07-05
---

# Product Brief: Health Pay Later

## Executive Summary

Health Pay Later is a buy-now-pay-later (BNPL) capability embedded directly in an existing payment platform, letting patients split medical bills into fixed installments at the exact moment they pay — at the clinic front desk, on a payment link, or in an online checkout.

Medical costs are unplanned by nature: nobody schedules an emergency. When a bill exceeds what a patient can absorb this month, today's options are delay, partial payment, or informal borrowing — all of which hurt the patient and leave the provider chasing receivables. Health Pay Later turns one stressful lump sum into a predictable plan, approved in seconds inside the payment flow the platform already owns. [ASSUMPTION] The host platform already processes healthcare-merchant payments and can surface an installment option at authorization time. (Statements tagged [ASSUMPTION] are inferred, not validated — correct them in review.)

## The Problem

- **Patients** face unpredictable, urgent bills (diagnostics, dental, surgery) that don't align with pay cycles. The coping mechanisms — postponing treatment, credit cards, borrowing from family — carry health or financial costs. [ASSUMPTION] A meaningful share of medical bills in the target market fall in a "painful but financeable" band (roughly 2–10x a typical daily wage) where installments change behavior.
- **Providers** absorb the cost of unpaid or delayed bills: manual in-house installment ledgers, awkward collection conversations, write-offs. They want to be clinicians, not lenders.
- **The platform** sees checkout abandonment and declined transactions on larger medical tickets — lost volume that a financing option could recover.

## The Solution

At payment time, bills above a configurable threshold present a "Pay in parts" option next to "Pay in full." The patient picks a plan (e.g., 3 / 6 / 12 installments), passes an instant eligibility check, and confirms. The provider is settled upfront (minus a financing fee); the platform (or a partner lender) collects installments automatically from the patient's linked payment method. Missed-payment handling, reminders, and early-repayment are managed in the patient's existing payment app/portal — no new app, no paper contract. [ASSUMPTION] Credit risk is carried by a licensed lending partner or the platform's regulated entity, not by the provider.

## What Makes This Different

- **Point-of-payment, not point-of-application.** No separate loan application journey; approval happens inside a flow the patient is already in. The moat is distribution — the platform's existing merchant network and payment rails — not novel credit technology. (Honest note: generic BNPL players can enter healthcare; the defensible edge is provider integration depth and settlement speed.)
- **Provider-first economics.** Provider gets full settlement next day; the receivable problem moves off their books entirely.
- **Healthcare-aware UX.** Discreet framing, and plans triggered on the patient-responsibility portion only. [ASSUMPTION] Insurance adjudication, where present, happens before the installment offer.

## Who This Serves

- **Primary: patients** with mid-size out-of-pocket bills who are payment-capable over time but cash-constrained today. Success = treatment not deferred, bill resolved without collections.
- **Secondary: healthcare providers** (clinics, dental, diagnostics, private hospitals) who want higher acceptance and zero collections overhead.
- **Tertiary: the platform's** merchant sales team, for whom this is a differentiator when signing healthcare merchants.

## Success Criteria

- ≥ X% of eligible bills (above threshold) choose installments within 6 months of launch [ASSUMPTION: target to be set from baseline checkout data; industry BNPL attach rates suggest 5–15% as a plausible band].
- Provider settlement within T+1; provider NPS uplift among pilot clinics.
- Portfolio default rate within the lending partner's approved risk envelope; zero regulatory findings.
- Measurable reduction in abandoned/declined large-ticket medical payments on the platform.

## Scope

**In (v1):** installment offer at point of payment for participating healthcare merchants; 3/6/12 fixed plans; instant eligibility via partner lender; upfront provider settlement; automated collection and reminders; patient self-service view of plans.
**Out (v1):** insurance claim integration, multi-currency, elective-procedure pre-financing (quotes before treatment), non-healthcare verticals, in-house credit underwriting.
**Gating open question:** regulatory scoping (licensing, medical-debt rules, health-adjacent data privacy) runs before build — detail in the addendum.

## Vision

If v1 works, Health Pay Later becomes the default way patients handle out-of-pocket healthcare costs on the platform: pre-treatment financing quotes, employer/HSA-style integrations, and a healthcare-tuned risk model that lets the platform extend the product to adjacent "unplanned essential" verticals (veterinary, urgent home repair). The platform shifts from processing medical payments to removing the financial barrier to care.

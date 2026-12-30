# TrustDesk AI

An evidence-led workflow copilot prototype for customer support team leads reviewing refund and escalation tickets. AI assists; humans decide.

## Explore

- Dashboard: illustrative ticket analytics and actionable pending reviews.
- Support Tickets: searchable, filtered queue with ticket details.
- AI Review Centre: high-confidence duplicate payment (TD-1048), low-confidence receipt (TD-1047), and conflicting policies (TD-1046).
- Human approval, rejection, correction, information-request and escalation workflows record reviewer names, reasons and before/after decisions.
- Audit Log: dynamically updated, searchable decision history.
- Trust & Metrics: North Star, activation, Week-3 retention, guardrails and a proposed ship-or-kill rule.
- Quick start: a four-step onboarding walkthrough to a first useful review.

## Honest demo boundaries

All customers, policies, AI responses and analytics are illustrative. No real AI model, payment service, customer messaging or external integrations are connected. Human approval records a decision; it never executes a refund. Changes live only in the current session and reset on page refresh. No API keys are required.

The supplied assignment’s real interviews, competitor hands-on evidence and usability research must be conducted by the applicant. This prototype does not fabricate those findings or claim the assignment is complete.

## Development

React 19, TypeScript, TanStack Start and Router, Tailwind CSS, shadcn/ui, Lucide and Recharts.

```sh
bun install
bun run dev
bun run test --maxWorkers=2
bun run build
```

Review guardrails are covered in `src/test/review-rules.test.ts`.

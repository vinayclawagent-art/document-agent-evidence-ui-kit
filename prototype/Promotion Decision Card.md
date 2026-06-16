# Promotion Decision Card: Document Agent Evidence UI Kit

Status: template-ready; no validation proof recorded yet.

Use this card after the [[First Real Trial Packet]] is filled from a real document-agent review. Do not choose a promotion outcome from memory, mock data, or the source X post alone.

## 1. Trial identity

- Decision date:
- Operator:
- Real document type / workflow:
- User-facing decision supported by the answer:
- Trial packet: [[First Real Trial Packet]]
- Prototype handoff link:
- Evidence folder / issue / PR:
- Reviewer:

## 2. Evidence completeness gate

| Required evidence | Link / path | Present? | Notes |
| --- | --- | --- | --- |
| Source document or page |  |  |  |
| Highlighted source span |  |  |  |
| Extracted answer / claim |  |  |  |
| Confidence or model note |  |  |  |
| Human approve/edit/reject decision |  |  |  |
| Audit handoff markdown |  |  |  |

If any required row is missing, choose **iterate** or **hold**; do not promote.

## 3. Promotion criteria

Score each criterion 1-5 using evidence from the packet.

| Criterion | Score | Evidence link / note | Threshold |
| --- | ---: | --- | --- |
| Source span made the answer auditable |  |  | 4+ |
| Confidence label matched operator judgment |  |  | 4+ |
| Approve/edit/reject path was fast enough |  |  | 4+ |
| Handoff markdown captured audit trail needs |  |  | 4+ |
| Pattern can repeat across similar documents |  |  | 4+ |
| UI reduced false confidence rather than hiding uncertainty |  |  | 4+ |

## 4. Decision

Choose exactly one after evidence is attached:

- [ ] **Promote** — treat as a reusable document-agent evidence UI pattern.
- [ ] **Pilot-only** — use on one more document workflow before promotion.
- [ ] **Iterate** — patch prototype fields or review copy before another trial.
- [ ] **Hold / retire** — review surface added friction, false confidence, or unclear evidence.

Decision rationale:

## 5. Patch queue

Only patch public/package claims after the decision above is evidence-backed.

- README change:
- Prototype field/copy change:
- Infographic/explanation change:
- Skill candidate change:
- Filled example to add:
- Loop next_focus update:

## Guardrail

Every positive claim needs a link to the trial packet, source document, screenshot, issue/PR, logs, or reviewer note. If the proof is not attached, leave the claim as "template-ready" rather than "validated".

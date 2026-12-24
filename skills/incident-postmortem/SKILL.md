---
name: incident-postmortem
description: Turn incident logs, alerts, timelines and discussion notes into a blameless postmortem with evidence-linked causes and prioritized follow-up actions. Use after an incident or near miss when the team needs to learn what happened.
---

# Incident postmortem

## Steps

1. **Establish the evidence.** Read the incident ticket, alert history, logs, deployment records and relevant discussion. Use a consistent time zone (prefer UTC). Link to source records rather than copying sensitive logs or personal details. Mark missing evidence and conflicting timestamps explicitly.
2. **Describe impact.** Identify the affected service, users or workflows, duration, and any measured error rates or data loss. Separate observed impact from estimates; do not turn missing measurements into zero impact.
3. **Reconstruct the timeline.** List the first known symptom, detection, acknowledgement, mitigation, recovery and verification of recovery. Keep events in chronological order with their time and evidence. Distinguish when a symptom began from when someone noticed it. Label unknown or approximate times.
4. **Explain the failure without blame.** Follow the causal chain from the trigger to user-visible impact. Ask why each condition existed until you reach an actionable system or process weakness. Split the supported root cause, contributing factors and hypotheses still needing investigation. Avoid assuming what a person knew or intended.
5. **Review the response.** Record what worked, what did not, and where luck or an unrelated safeguard reduced the impact. Consider detection gaps, escalation, mitigation, and recovery verification.
6. **Propose and verify follow-up.** Include preventive measures, earlier detection and safer recovery. For each action, name an accountable role or owner (unassigned if none agreed), priority, target date (proposed if uncertain), and an observable completion check. Link existing tickets rather than duplicating them. Ask the incident owner to review disputed or missing evidence before treating the draft as final.

## Output

- **Summary and impact:** affected services, incident status, known impact, and unknowns.
- **Timeline:** time (with zone), event, and evidence link or reference.
- **Causes:** trigger, supported root cause, contributing factors, unresolved questions.
- **Response and lessons:** what went well, what went poorly, what helped by chance.
- **Actions:** priority, proposed or agreed owner, target date, tracking link, and completion criterion.
- **Verification:** evidence consulted, remaining uncertainties, and review status.

Keep the draft blameless. Do not publish it, assign people, open follow-up tickets, or disclose raw incident data without authorization.

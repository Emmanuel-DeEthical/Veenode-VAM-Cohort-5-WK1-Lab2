# Week 1 · Lab 2: Respond to a Suspicious Message

Learner name: Afunanya Emmanuel Chukwuebuka
Date: 2026-12-20

## Inspect identity without interacting

Evidence file and row ID: message.txt (headers & attachment line)
Observation: The message displays "Arete IT Support" and "help@arete-support.example", routes replies to "collect@forms-check.example", asks for a password and MFA code, and lists no attachments.
Interpretation: Display names and From addresses can be spoofed; inspecting headers and avoiding interaction prevents credential exposure even without a file attachment.
Uncertainty: Whether any admissions staff or learners already replied or submitted credentials is outside this offline snapshot.
Recommended action and owner: Preserve the message and report it via the internal helpdesk (Admissions / IT lead).

- What is the Reply-To address?
  My answer and reasoning: collect@forms-check.example. Replies go to an external address that differs from the visible support identity.
- How many attachments are listed?
  My answer and reasoning: 0 (none). A link-based phishing lure does not need an attachment to pose risk.

## Read a hostname from right to left

Evidence file and row ID: baseline.txt (approved login) & message.txt (actual destination)
Observation: The approved login hostname is login.arete.example, while the actual destination is https://login.arete.example.forms-check.example/reset.
Interpretation: Reading right-to-left, forms-check.example is the controlling domain; login.arete.example is only a subdomain prefix designed to look familiar.
Uncertainty: DNS registration history and whether TLS certificates exist for the example domain are not in scope (offline evidence only).
Recommended action and owner: Block/report the lure and train staff to verify the registered domain from right to left (IT lead).

- What is the approved login hostname?
  My answer and reasoning: login.arete.example, as defined in baseline.txt.
- What domain controls the actual destination in this example?
  My answer and reasoning: forms-check.example. A trusted-looking subdomain prefix does not change ownership of the root domain.

## Write a risk statement

Evidence file and row ID: risk.txt & response.txt (C1–C2)
Observation: Threat is credential disclosure; weakness is lack of guidance on checking link destinations; impact is unauthorised access to learning records. Assigned likelihood = 3, impact = 2.
Interpretation: Risk score is 6 (3 × 2) on this teaching scale, and C1 (phishing awareness and safe reporting) directly addresses the weakness.
Uncertainty: Real-world impact would also depend on MFA enforcement, session controls, and affected account privileges.
Recommended action and owner: Deliver phishing awareness and safe-reporting guidance (C1) and confirm MFA protections (IT lead / Operations).

- What is the calculated risk score?
  My answer and reasoning: 6. Likelihood (3) × Impact (2) = 6 on the exercise's teaching scale.
- Which control ID is relevant to the stated weakness?
  My answer and reasoning: C1. Phishing awareness and safe reporting addresses the lack of guidance; replacing keyboards (C2) does not.

## Choose a safe response

Evidence file and row ID: response.txt (R1–R4) & baseline.txt (support & reporting rules)
Observation: The message uses urgency ("Account closes in 15 minutes") to push for a password and MFA code.
Interpretation: R3 follows policy by preserving evidence and escalating through the internal helpdesk without clicking or replying.
Uncertainty: None for policy compliance; escalation SLA depends on internal helpdesk queue triage.
Recommended action and owner: Execute R3, do not share MFA codes, and monitor affected mailboxes (Learner / Helpdesk).

- Which response ID follows the approved process?
  My answer and reasoning: R3. It preserves the message and reports through the verified helpdesk without interacting with the destination.
- Should a learner send their MFA code to support? Answer yes or no.
  My answer and reasoning: no. Support does not ask for passwords or MFA codes by email, and urgency does not override that rule.
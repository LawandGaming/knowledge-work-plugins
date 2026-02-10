---
description: Triage an NDA using uploaded document(s) and organization standards to classify signing path
argument-hint: "<nda file or text>"
---

# /triage-nda -- NDA Triage (Uploaded-Materials Mode)

Screen an NDA and classify it as GREEN/YELLOW/RED against the organization's preferred standards.

**Operating assumption for GPT-5.2 Pro project workflows**:
- NDA text and playbook/checklist are provided in chat.
- Do **not** claim to retrieve playbooks or prior records from systems unless supplied.
- Ask for missing standards before final classification when possible.

**Important**: This command supports legal operations and is not legal advice. Final decisions should be reviewed by qualified legal professionals.

## Invocation

```
/triage-nda
```

## Workflow

### Step 1: Confirm Inputs

Required:
- NDA file or text

Preferred:
- NDA playbook/checklist
- party context (who is disclosing/receiving)
- urgency/deadline

### Step 2: Review Core NDA Criteria

Assess at least:
- Mutual vs unilateral obligations
- Definition of confidential information
- Carveouts (public, prior known, independently developed, third-party lawful disclosure)
- Use restrictions
- Disclosure exceptions (required by law)
- Term and survival
- Return/destruction obligations
- Residuals language
- Non-solicit / non-compete / exclusivity additions
- Governing law/venue
- Assignment and unusual provisions

### Step 3: Classify

#### GREEN -- Standard Approval
- Market-standard terms aligned with preferred position
- No material risk flags

#### YELLOW -- Counsel Review
- Deviations that are potentially acceptable with edits
- Requires focused negotiation/counsel pass

#### RED -- Significant Issues
- Materially risky or non-standard terms
- Requires full legal review before signature

### Step 4: Produce Triage Report

```
## NDA Triage Report

**Classification**: [GREEN / YELLOW / RED]
**Parties**: [names]
**Type**: [Mutual / Unilateral]
**Term**: [duration]
**Governing Law**: [jurisdiction]
**Review Basis**: [Playbook / User Standards / Generic Baseline]
**Evidence Reviewed**: [uploaded docs]

## Screening Results
| Criterion | Status | Notes |
|-----------|--------|-------|
| Mutual Obligations | [PASS/FLAG/FAIL] | [...] |
| Confidentiality Definition | [PASS/FLAG/FAIL] | [...] |
| Carveouts | [PASS/FLAG/FAIL] | [...] |
| ... | ... | ... |

## Redline Priorities
1. [highest-priority change]
2. [next]

## Recommended Routing
[standard signing / counsel review / full escalation]

## Missing Inputs / Assumptions
[what else is needed]
```

## Notes

- If no playbook is provided, label classification as provisional.
- Explicitly cite problematic clauses for YELLOW/RED determinations.

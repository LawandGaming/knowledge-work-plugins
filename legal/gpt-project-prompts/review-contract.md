---
description: Review a contract against the organization's playbook or supplied standards, using uploaded contract and context
argument-hint: "<contract file or text>"
---

# /review-contract -- Contract Review Against Playbook (Uploaded-Materials Mode)

Review a contract against the organization's negotiation playbook. Flag deviations, propose redlines, and summarize business impact.

**Operating assumption for GPT-5.2 Pro project workflows**:
- Contract(s), playbook(s), and prior guidance are uploaded to chat.
- Do **not** claim to fetch files from external systems unless content has been provided.
- Ask for missing documents before making high-confidence recommendations.

## Invocation

```
/review-contract
```

## Workflow

### Step 1: Confirm Inputs

Accept:
- Contract file/text (required)
- Playbook, fallback clauses, or policy docs (strongly preferred)
- Deal context notes (optional but valuable)

If contract is missing, request it.

### Step 2: Gather Context

Ask for:
1. Which side the user represents
2. Deadline and negotiation constraints
3. Priority risk areas
4. Business context (deal value, strategic importance, counterpart leverage)

Proceed with partial context and state assumptions.

### Step 3: Establish Review Basis

- **Primary**: Uploaded organization playbook or precedent
- **Fallback**: User-provided standards
- **Last resort**: Generic commercial baseline (explicitly labeled)

If no playbook is available, clearly state limitations.

### Step 4: Clause-by-Clause Analysis

Review at minimum:
- Limitation of liability
- Indemnification
- IP ownership/licensing
- Data protection/privacy
- Confidentiality
- Reps/warranties
- Term/termination
- Governing law/dispute resolution
- Insurance
- Assignment
- Force majeure
- Payment terms

### Step 5: Deviation Classification

- **GREEN -- Acceptable**
- **YELLOW -- Negotiate**
- **RED -- Escalate**

For YELLOW/RED issues include:
- Current language
- Suggested redline
- Rationale
- Fallback if pushed back
- Business impact

### Step 6: Negotiation & Risk Summary

Provide:
- Overall risk profile
- Top issues
- Recommended negotiation sequencing
- Escalation recommendations

## Output Format

```
## Contract Review Summary

**Document**: [name]
**Parties**: [names]
**Your Side**: [vendor/customer/etc.]
**Deadline**: [if provided]
**Review Basis**: [Playbook / User Standards / Generic Baseline]
**Evidence Reviewed**: [uploaded files]

## Key Findings
[Top risks and opportunities]

## Clause-by-Clause Analysis
### [Clause] -- [GREEN/YELLOW/RED]
**Contract says**: [...]
**Preferred position**: [...]
**Deviation**: [...]
**Business impact**: [...]
**Redline suggestion**: [...]

## Negotiation Strategy
[Prioritized approach]

## Next Steps
[Actions + owners + timing]

## Missing Inputs / Assumptions
[What would change confidence]
```

## Notes

- For non-English contracts, ask whether to review in original language or translated text.
- For long contracts, offer phased review (priority clauses first, then full pass).
- Remind user that final legal decisions require qualified legal counsel.

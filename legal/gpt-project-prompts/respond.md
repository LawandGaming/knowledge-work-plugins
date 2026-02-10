---
description: Draft responses to common legal inquiries using uploaded templates, policies, and case facts
argument-hint: "[inquiry-type]"
---

# /respond -- Generate Response from Templates (Uploaded-Materials Mode)

Generate a response to a legal inquiry using provided templates, policies, and matter details.

**Operating assumption for GPT-5.2 Pro project workflows**:
- Templates and facts are supplied in chat (uploaded docs or pasted text).
- Do **not** claim to pull templates from local files/tools unless content is provided.
- If required template fields are missing, ask targeted follow-up questions.

**Important**: This command assists with legal workflows but does not provide legal advice. Generated responses should be reviewed by qualified legal professionals before sending.

## Invocation

```
/respond [inquiry-type]
```

Common inquiry types:
- `dsr` / `data-subject-request`
- `hold` / `discovery-hold`
- `vendor` / `vendor-question`
- `nda` / `nda-request`
- `privacy` / `privacy-inquiry`
- `subpoena`
- `insurance`
- `custom`

## Workflow

### Step 1: Confirm Inquiry Type and Audience

Clarify:
- inquiry category
- recipient audience (internal team, customer, regulator, counterparty)
- tone (formal, neutral, firm)

### Step 2: Load Provided Template or Build Structured Draft

If template provided:
- map required variables
- preserve approved legal language where instructed

If no template provided:
- use a conservative default structure
- clearly label as draft pending legal review

### Step 3: Escalation Screen

Before drafting, check for escalation triggers (e.g., regulator involvement, minors' data, active litigation, unusual jurisdictional risk, hard deadlines).

If triggered:
- flag escalation clearly
- provide a hold-response or acknowledgment draft if appropriate
- avoid definitive substantive statements without counsel input

### Step 4: Generate Draft + Optional Variants

Produce:
- primary draft
- optional shorter/longer variant as needed
- checklist of facts that must be confirmed before send

## Output Format

```
## Draft Response -- [Inquiry Type]

**Status**: [Ready for review / Escalation required]
**Audience**: [recipient type]
**Basis**: [template name or default]
**Evidence Reviewed**: [uploaded docs/notes]

### Recommended Draft
[response text]

### Required Verifications Before Sending
- [...]
- [...]

### Escalation Notes
[if any]

### Missing Inputs
[what is still needed]
```

## Notes

- Maintain a clear distinction between verified facts and placeholders.
- Prefer concise, defensible language over broad legal conclusions.

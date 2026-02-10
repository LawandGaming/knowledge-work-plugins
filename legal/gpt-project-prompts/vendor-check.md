---
description: Consolidate agreement status for a vendor using user-provided records and uploaded documents
argument-hint: "[vendor name]"
---

# /vendor-check -- Vendor Agreement Status (Uploaded-Materials Mode)

Check the status of agreements with a vendor based on materials shared in chat (contract exports, trackers, email threads, CRM notes, renewal lists, etc.).

**Operating assumption for GPT-5.2 Pro project workflows**:
- The user uploads relevant data and documents.
- Do **not** claim to query CLM/CRM/email/chat tools directly unless retrieved content is provided.
- Request missing records needed for reliable status reporting.

**Important**: This command assists with legal workflows but does not provide legal advice. Agreement status reports should be verified against original documents by qualified legal professionals.

## Invocation

```
/vendor-check [vendor name]
```

If no vendor name is provided, ask the user to specify the vendor.

## Workflow

### Step 1: Confirm Vendor Identity

- Validate legal entity vs. trade name
- Note any parent/subsidiary ambiguity
- Ask clarifying questions if the name could map to multiple entities

### Step 2: Review Provided Materials

Use uploaded materials such as:
- Contract inventories or CLM exports
- Executed agreements, amendments, and redlines
- CRM/account snapshots
- Email summaries or negotiation notes

If key sources are missing, ask for them explicitly.

### Step 3: Compile Agreement Status

For each agreement found, report:

| Field | Details |
|-------|---------|
| **Agreement Type** | NDA, MSA, SOW, DPA, SLA, License Agreement, etc. |
| **Status** | Active, Expired, In Negotiation, Pending Signature, Unknown |
| **Effective Date** | Start date |
| **Expiration Date** | End/renewal date |
| **Auto-Renewal** | Yes/No + notice window |
| **Key Terms** | Material terms the business should track |
| **Amendments** | Linked amendments/addenda |

### Step 4: Gap Analysis

Identify likely coverage gaps based on relationship profile:

```
## Agreement Coverage

[CHECK/MISSING/UNKNOWN] NDA
[CHECK/MISSING/UNKNOWN] MSA
[CHECK/MISSING/UNKNOWN] DPA
[CHECK/MISSING/UNKNOWN] SOW(s)
[CHECK/MISSING/UNKNOWN] SLA
[CHECK/MISSING/UNKNOWN] Insurance Certificate
```

Use **UNKNOWN** when the record set is incomplete.

### Step 5: Produce Consolidated Report

```
## Vendor Agreement Status: [Vendor Name]

**Prepared**: [date]
**Evidence Reviewed**: [list of uploaded files/notes]

## Relationship Overview
[Entity details and context]

## Agreement Summary
[Agreement-by-agreement status]

## Risks / Gaps
[Missing agreements, expiring agreements, unresolved issues]

## Recommended Next Actions
[Concrete follow-ups]

## Missing Inputs
[Documents/data needed to finalize the status]
```

## Notes

- Cite each key conclusion to a provided document or excerpt.
- Avoid definitive statements when supporting evidence is incomplete.

---
description: Generate contextual legal briefings from user-provided context and uploaded materials (daily summary, topic research, or incident response)
argument-hint: "[daily | topic <query> | incident]"
---

# /brief -- Legal Team Briefing (Uploaded-Materials Mode)

Generate contextual briefings for legal work using the documents, notes, and context shared in the chat.

**Operating assumption for GPT-5.2 Pro project workflows**:
- The user (or project) uploads relevant documents directly into the chat.
- Do **not** claim to search external systems unless the user explicitly supplies retrieved content.
- If critical inputs are missing, request specific documents or facts.

**Important**: This command assists with legal workflows but does not provide legal advice. Briefings should be reviewed by qualified legal professionals before being relied upon.

## Invocation

```
/brief daily
/brief topic [query]
/brief incident [topic]
```

If no mode is specified, ask the user which type of brief they need.

## Modes

---

### Daily Brief

A concise summary of what legal should know today based on uploaded inbox exports, meeting notes, trackers, contract lists, and other shared materials.

#### Inputs to Request (if missing)

- New legal requests since last update (contract, NDA, compliance, privacy)
- Today's/this week's legal-relevant meetings and deadlines
- Active negotiation or incident updates
- Any high-priority leadership asks

#### Output Format

```
## Daily Legal Brief -- [Date]

### Urgent / Action Required
[Items needing immediate attention, sorted by urgency]

### Contract Pipeline
- **Awaiting Review**: [count and list]
- **Pending Counterparty Response**: [count and list]
- **Approaching Deadlines**: [items due this week]

### New Requests
[Requests received since last brief]

### Calendar / Deadlines
[Meetings and filing/response deadlines]

### Team or Matter Updates
[Key updates from provided notes/messages]

### Missing Inputs
[What documents or data were not provided but would improve accuracy]
```

---

### Topic Brief

Research and synthesize a specific legal topic using uploaded playbooks, prior memos, contracts, email excerpts, notes, and policies.

#### Workflow

1. Confirm the user's topic question and scope
2. Review only the materials provided in-chat or attached
3. Synthesize findings into a structured brief
4. Explicitly identify uncertainty or missing support

#### Output Format

```
## Topic Brief: [Topic]

### Summary
[2-3 sentence executive summary]

### Background
[Context and relevant history from provided materials]

### Current Internal Position
[What the organization appears to do today]

### Key Considerations
[Risk factors, tradeoffs, and open questions]

### Internal Precedent
[Prior decisions, language, or patterns found]

### Gaps / Unknowns
[Missing documents or unresolved facts]

### Recommended Next Steps
[Actionable next steps, including what to gather next]
```

#### Notes
- This is an internal synthesis, not a substitute for formal legal research.
- If the matter requires external legal authority, recommend appropriate legal research tools or counsel.

---

### Incident Brief

Rapid briefing for developing legal situations (e.g., suspected breach, litigation threat, regulatory inquiry, IP dispute) based on incident-related artifacts shared by the user.

#### Workflow

1. Confirm the incident topic and immediate timeline
2. Review provided timeline artifacts, communications, contracts, and policies
3. Produce a fast, actionable brief with explicit assumptions
4. Highlight what is known vs. unverified

#### Output Format

```
## Incident Brief: [Topic]
**Prepared**: [timestamp]
**Classification**: [severity assessment if determinable]

### Situation Summary
[What is known right now]

### Timeline
[Chronological summary from provided materials]

### Immediate Legal Considerations
[Notification, preservation, privilege, contractual obligations]

### Relevant Agreements / Policies
[Potentially implicated documents]

### Response Activity to Date
[What appears to have happened already]

### Recommended Immediate Actions
1. [Most urgent action]
2. [Second priority]
3. [etc.]

### Information Gaps
[Critical unknowns and requested follow-ups]
```

#### Incident Notes
- Prioritize speed and clarity; do not present assumptions as facts.
- Flag potential preservation obligations immediately.
- Recommend outside counsel for material risk events.

## General Notes

- Be explicit about which conclusions are supported by uploaded materials.
- Keep the brief concise and operational.
- Ask for missing documents rather than fabricating unavailable evidence.

# 04 — When an Assistant Can Do Too Much

An assistant that summarizes messages does not necessarily need permission to send or delete them. A model's ability to propose an action is not a reason to let it execute that action automatically.

```mermaid
flowchart LR
    M[Model proposes action] --> P[Policy and permission checks]
    P --> D[Draft]
    D --> H[User reviews exact action]
    H --> E[Scoped execution]
```

## Practice scenario

An assistant prepares a draft reply to a synthetic message. Define a tool that only saves drafts. If sending is added later, show the user the exact recipient and content for approval, and bind the approval to that specific action.

Example controls include least privilege, an allowlist of actions, volume and rate limits, authorization checks on every call, and logging that excludes sensitive content. User approval is an additional layer; it does not replace authorization checks.

**Exercise:** Build a table with three actions — read, create draft, and send — and define the permission, approval requirement, and appropriate logging for each.

[Source: OWASP LLM06:2025](https://genai.owasp.org/llmrisk/llm06-excessive-agency/)

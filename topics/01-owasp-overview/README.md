# 01 — OWASP Risk Map

A model is only one component of an AI system. A security risk can originate in the data, propagate through the model's response, and ultimately affect an action performed by a tool.

```mermaid
flowchart LR
    U[User] --> A[AI application]
    D[External documents] --> A
    A --> M[Model]
    M --> V[Output validation]
    V --> T[Scoped tools]
    T --> H[Approval for sensitive actions]
```

## The ten risks — 2025 edition

| Identifier | Official name |
| --- | --- |
| LLM01 | Prompt Injection |
| LLM02 | Sensitive Information Disclosure |
| LLM03 | Supply Chain |
| LLM04 | Data and Model Poisoning |
| LLM05 | Improper Output Handling |
| LLM06 | Excessive Agency |
| LLM07 | System Prompt Leakage |
| LLM08 | Vector and Embedding Weaknesses |
| LLM09 | Misinformation |
| LLM10 | Unbounded Consumption |

**Exercise:** Consider an assistant that summarizes documents and prepares drafts. Map where each input comes from, who can modify it, and which action could result from it. Choose two relevant risks and propose a control for each.

The identifiers refer to the framework; they are not a quantitative ranking of risk in your application.

[Source: OWASP, 2025 edition](https://genai.owasp.org/llm-top-10/)

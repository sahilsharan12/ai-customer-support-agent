# From a chat request to a reviewed action

[FastAPI](../backend/main.py) authenticates the caller, applies a per-user chat limit and supplies history and intent predictions to the [graph](../backend/agent.py). The classifier supplies a routing signal. Authorization stays in the application.

```mermaid
flowchart TD
    API[FastAPI chat] --> Route[LangGraph route]
    Route --> Retrieval[Policy retrieval]
    Retrieval --> Docs[Markdown or Chroma]
    Route --> Model[Ollama Qwen]
    Model --> Check[Validate tool arguments]
    Check --> Tools[Customer scoped SQLite tools]
    Tools --> Model
    Route --> Confirm[Confirmation workflow]
    Confirm --> Review[Staff cases]
```

## Order lookup

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as FastAPI
    participant G as LangGraph
    participant M as Ollama
    participant T as Order tools
    C->>A: POST /chat with order question
    A->>G: Identity, history and predicted intent
    G->>M: Prompt and allowed tools
    M-->>G: Proposed lookup
    alt Arguments valid and budget available
        G->>T: Lookup scoped to customer
        T-->>G: Order data
        G->>M: Masked tool response
        M-->>G: Answer
    else Invalid request or budget exhausted
        G->>G: Guard or escalate
    end
    G-->>A: Turn result
    A-->>C: Chat response
```

## Boundaries and failure modes

[Tool validation](../backend/llm.py) checks argument names and field lengths. [Masking](../backend/guardrails.py) reduces disclosure risk but cannot ensure every identifier is removed. Three rounds and six calls limit loops and can cut short complex requests. Staff decisions require the appropriate role.

[Policy retrieval](../rag/retriever.py) can run without a vector service. Optional Chroma adds an index to maintain. Treat citations as pointers to inspect against policy text.

[Compose](../compose.yaml) exposes the service on loopback port 8000, persists support data and mounts the order directory read-only. Ollama runs on the host. Check host reachability and model availability if generation fails. The AWS checklist describes deployment preparation.

# Internal Engineering Support Assistant — Basic Architecture Diagram

## Use Case
An internal engineering assistant that answers policy and runbook questions using company documentation (RAG) and performs read-only ticket lookups via standardized tool interfaces (MCP), while logging every interaction for offline evaluation (Eval).

## Architecture Diagram

```mermaid
flowchart LR
    subgraph Your_System_Boundary ["Your System Boundary (Internal Control)"]
        UI[1. Web Chat UI] -->|"User Query (HTTPS)"| ORCH[2. Orchestrator / Agent Router]
        ORCH -->|"Semantic Search Query"| VDB[(3. Vector Database - RAG)]
        VDB -->|"Top-K Chunks"| ORCH
        ORCH -->|"Tool Call (MCP Client)"| MCP[4. MCP Server - Ticket & Runbook Tools]
        MCP -->|"Structured Tool Output"| ORCH
        ORCH -->|"Final Grounded Response"| UI
        ORCH -.->|"Note: Eval Collector sits here\n(logs query, retrieved context,\ntool calls & latency)"| EVAL[(5. Eval Collector & Trace Store)]
    end

    subgraph Third_Party_Boundary ["Third-Party / External Services"]
        ORCH -->|"Prompt + Context"| LLM[6. External LLM API]
        LLM -->|"Completion / Tool Choice"| ORCH
        MCP -->|"Authenticated API Read"| JIRA[7. External Issue Tracker API]
        JIRA -->|"Ticket JSON"| MCP
    end

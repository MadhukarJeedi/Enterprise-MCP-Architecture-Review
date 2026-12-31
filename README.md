# Enterprise MCP Architecture Review

Design review for an enterprise-scale, shared Model Context Protocol (MCP) platform serving support, engineering, sales, and data-science departments.

## Deliverables

- [MCP Architecture Design Review](DESIGN_REVIEW.md) - complete 2-3 page design covering every assessment requirement.
- [Architecture diagram](architecture.mmd) - Mermaid source for the hosts, clients, servers, identity plane, and transports.

## Architecture overview

```mermaid
flowchart LR
    IDP["Enterprise Identity Provider<br/>OIDC / OAuth 2.0"] --> GW["API Gateway / MCP Gateway<br/>TLS · Authentication · Policy · Rate Limits"]

    SH["Support Host"] --> SC["Support MCP Client"]
    EH["Engineering IDE Host"] --> EC["Engineering MCP Client"]
    SHA["Sales Host"] --> SAC["Sales MCP Client"]
    DSH["Data Science Host"] --> DSC["Data MCP Client"]

    SC --> GW
    SAC --> GW
    DSC --> GW
    EC -->|"stdio - local only"| ES["Engineering Repository Server"]

    GW --> SS["Support Operations Server"]
    GW --> KS["Enterprise Knowledge Server"]
    GW --> CS["CRM Server"]
    GW --> ES

    SS --> TICK["Ticket / Case Systems"]
    KS --> KB["Approved Knowledge Stores"]
    CS --> CRM["CRM"]
    ES --> REPOS["Repositories / CI"]

    GW --> OBS["Observability & Audit"]
    GW --> CACHE["Shared Cache"]
    GW --> SEC["Secrets Manager"]
```

## Scope

This is a proposed architecture, not a claim that the controls are already implemented. Organizations should adapt identity policies, data classifications, retention periods, and approval thresholds to their environment.

## Submission

Publish this folder as a public GitHub repository and submit exactly the repository URL, as required by the assessment brief.

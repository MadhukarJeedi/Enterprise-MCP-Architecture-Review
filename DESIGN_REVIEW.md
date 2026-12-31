# Enterprise MCP Architecture Design Review

**Assessment:** MCP Architecture Design Review  
**Scenario:** Shared enterprise MCP platform across support, engineering, sales, and data science  
**Status:** Proposed production architecture

## 1. Architecture and department mapping

The MCP **host** is the application that owns the AI session and coordinates model requests, policy, and MCP connections. The MCP **client** is the protocol component inside or directly controlled by the host that maintains a session with each server. The MCP **server** exposes discoverable tools, resources, and prompts for a bounded business or technical domain.

| MCP role | Enterprise mapping | Example |
|---|---|---|
| Host | Approved AI applications run by departments | Support copilot, engineering IDE agent, sales assistant, data-notebook assistant |
| Client | SDK session embedded in each host or supplied by a central MCP gateway | A support host maintains authenticated sessions to support and knowledge servers |
| Server | Independently deployed capability boundary | Support Operations, Enterprise Knowledge, Engineering Repository, and CRM servers |

The central **MCP control plane** maintains server registration, ownership, schemas, OIDC policy, routing metadata, and health. Each department host discovers only approved server endpoints. Tool and resource names are namespaced by capability (for example, `support://ticket/{id}`), and every mutating operation requires a domain-specific permission rather than a broad server-wide role.

```mermaid
flowchart LR
    IDP["Enterprise Identity Provider<br/>OIDC / OAuth 2.0"] --> GW["API Gateway / MCP Gateway<br/>TLS · authentication · policy · rate limits"]

    SH["Support Host"] --> SC["Support MCP Client"]
    EH["Engineering IDE Host"] --> EC["Engineering MCP Client"]
    SHA["Sales Host"] --> SAC["Sales MCP Client"]
    DHA["Data Science Host"] --> DAC["Data MCP Client"]

    SC --> GW
    SAC --> GW
    DAC --> GW
    EC -->|"stdio<br/>local client only"| ES["Engineering Repo Server"]

    GW --> SS["Support Operations Server"]
    GW --> KS["Enterprise Knowledge Server"]
    GW --> CS["CRM Server"]
    GW --> ES

    SS --> TICK["Ticket / Case Systems"]
    KS --> KB["Approved Knowledge Stores"]
    CS --> CRM["CRM"]
    ES --> REPOS["Repositories / CI"]

    GW --> OBS["Observability & Audit"]
    GW --> SEC["Secrets Manager"]
    GW --> CACHE["Shared Cache"]
```

The host remains responsible for presenting elicitation and approval requests to the user. The client does not grant new authority merely because a model asks for a tool; authorization is rechecked in the gateway and server. This is a hub-and-spoke model for shared control, but each server retains independent deployment and lifecycle ownership.

## 2. MCP servers and capabilities

### Support Operations Server

The server owns workflows that directly change or inspect customer cases. It exposes:

- **Tools:** `search_cases`, `get_case`, `add_case_note`, `propose_refund`, `execute_approved_refund`, and `create_follow_up`. Read tools are limited to authorized tenants and support queues; mutation tools require input schemas and object-level authorization. `execute_approved_refund` accepts an approval ID tied to the exact amount, currency, case, and requester.
- **Resources:** `support://cases/{id}`, `support://queues/{queue}/summary`, and `support://customer/{id}/entitlements`. Resources give the model authoritative, URI-addressed context while avoiding dumping unrelated customer records.
- **Prompt:** `investigate_support_case` accepts a case ID and intent, then instructs the model to ground conclusions in resource citations, list evidence, identify missing data, and route consequential actions through approval.

This organization keeps customer-state operations together, while read-only evidence and mutation remain distinct and separately auditable. It prevents a sales or engineering server from obtaining a generic customer database connection.

### Enterprise Knowledge Server

The server provides curated organizational information and is not a general network proxy:

- **Tools:** `search_knowledge`, `cite_document`, and `refresh_index_job`. The refresh job is restricted to knowledge administrators.
- **Resources:** `knowledge://collections/{collection}/index`, `knowledge://documents/{id}`, and `knowledge://documents/{id}/metadata`. Collections can represent approved HR, policy, product, or engineering material.
- **Prompt:** `answer_from_sources` requires retrieved source IDs and states that unsupported facts must be marked unknown.

The server is organized around retrieval provenance, collection authorization, and document freshness rather than by department. Department hosts receive only collections allowed by their identity and roots.

### CRM Server

The CRM server covers commercial workflows and can be reached by sales and authorized support hosts:

- **Tools:** `search_accounts`, `get_opportunity`, `create_task`, and `stage_discount_request`. Read tools and write tools use separate scopes.
- **Resources:** `crm://accounts/{id}`, `crm://opportunities/{id}`, and `crm://territory/{name}/policies`.
- **Prompt:** `prepare_account_brief` summarizes only authorized account context and requires uncertainty labels for missing CRM fields.

### Engineering Repository Server

The engineering server exposes:

- **Tools:** `search_repository`, `read_file`, `open_issue`, and `run_readonly_check`. Mutation is limited to issue creation or approved pull-request actions.
- **Resources:** `repo://project/{repo}/summary` and `repo://project/{repo}/policy/{path}`.
- **Prompt:** `triage_engineering_change` produces a bounded analysis and lists evidence, impacts, and required reviews.

Grouping capabilities by repository and source-control boundary prevents one host from receiving a general-purpose shell or arbitrary infrastructure credential.

## 3. Transport strategy

**Streamable HTTP** is the default for every remotely reachable server. Shared support, knowledge, CRM, and engineering services run behind TLS, use OAuth/OIDC or short-lived workload tokens, support load balancing and horizontal replicas, and expose health, readiness, and MCP endpoints. Streamable HTTP is appropriate because departments and hosts are separate processes and may run on different machines or regions.

**stdio** is used only for the Engineering Repository Server when it is launched as a private child process of an approved desktop IDE host. It provides a low-overhead local transport for read-only repository access and keeps that server's process and credentials isolated from remote callers. stdio is not used for centralized or multi-user deployments: it has no network authentication boundary and is difficult to scale, load-balance, and audit across users.

The gateway applies consistent TLS, authentication, authorization, rate limiting, request size limits, timeouts, and audit correlation to remote servers. It does not cache MCP results by default; domain servers decide when a result is safe to cache.

## 4. Security and secret management

At sign-in, the host uses enterprise OIDC to establish the employee identity and roles. MCP requests carry a short-lived, audience-bound access token. The gateway validates issuer, audience, expiration, signature, and token type, then forwards a signed identity context containing user, departments, tenant, and step-up state. Servers independently enforce object-level authorization and never treat a tool argument alone as proof of ownership.

Least privilege is enforced at three levels:

1. **Roots:** each client session declares roots representing the approved repository, support queue, tenant, or data collection. Servers reject targets outside those roots and expose resources only for authorized roots.
2. **Server scopes:** separate scopes such as `support.case.read`, `support.case.note.write`, `knowledge.search`, `crm.account.read`, and `repo.issue.write` allow only required operations.
3. **Action policy:** consequential operations require additional department or management approval and exact-payload binding.

The secrets manager stores database credentials, upstream API keys, signing keys, and workload identities. Servers receive short-lived credentials through workload identity or secret injection; no secret is embedded in prompts, resources, client source code, or logs. Credentials are rotated automatically, keys are separated per server and environment, and break-glass access requires elevated approval and is audited.

Inputs and resource content are untrusted. JSON schemas, size limits, allowlisted fields, tenant filters, output redaction, and prompt-injection boundaries are enforced. Audit logs exclude secrets and unnecessary personal data.

## 5. Sampling and elicitation

A refund of more than a policy threshold is a higher-risk workflow. The support host first calls `get_case` and `get_customer_entitlement`, then asks the model through **sampling** to produce a recommendation containing facts, missing evidence, policy references, and confidence. The sampling request is constrained to approved, short-lived model settings and does not directly grant refund authority.

Before mutation, the server sends an **elicitation** request to the host to obtain explicit human confirmation. The prompt displays the exact case ID, amount, currency, reason, proposed date, and expected account effect. The approval is bound to this payload and expires within five minutes. The server revalidates entitlement and authorization when `execute_approved_refund` is called. Rejection or timeout produces no mutation. The approval and final outcome are recorded in the audit store. This combines MCP sampling for controlled model reasoning with elicitation for explicit, user-visible approval rather than relying on the model to perform or claim the action.

## 6. Scalability and resilience

Streamable HTTP servers run as stateless replicas in a container platform behind a load balancer. The gateway routes by registered server and health status and is itself horizontally scaled. Stateful session data is encrypted in a shared store or is kept short-lived in the host, avoiding sticky sessions. Each server scales according to latency, queue depth, and upstream workload. Database pools, per-tenant quotas, bounded concurrency, circuit breakers, and request timeouts protect dependencies.

Caching has explicit scope and lifetime:

- Public, stable knowledge is cached as indexed retrieval results or signed metadata with a short to medium TTL.
- Account, case, CRM, repository, and other tenant-specific responses are not broadly cached. Where useful, cache entries are partitioned by tenant and user or role and carry authorization context.
- The gateway caches server registration and capability metadata, not tool results.
- Cache misses are retry-safe, and mutation tools use idempotency keys. Cache and content invalidation are driven by source events or administrative refresh.

Stateless replicas and shared observability let hosts survive individual instance failures. Deployments use rolling or blue-green releases, capability-version compatibility, and kill switches for new tools.

## 7. Observability and operations

Each MCP request receives a trace ID and correlation ID propagated through host, gateway, server, upstream service, and approval workflow. Logs include timestamp, tenant and server, authenticated subject, role or scope, operation, target root, tool/resource/prompt name, transport, latency, status, trace ID, token size or result size, cache status, and approval decision. Content logs are minimized: values such as customer text, model prompts, tool arguments, and refund details are omitted or redacted unless a specific investigation role needs a protected, encrypted copy.

The platform monitors availability and readiness, request and error rates, p95/p99 latency, concurrent sessions, replica saturation, upstream failures, authorization denials, elicitation timeouts, sampling outcomes, cache hit ratio, tool and model usage, and cost per active user or tenant. Alerts route by owner and page on gateway or server outages, data-plane authorization anomalies, unusual mutation volume, or repeated upstream errors.

Operational staff use traces for incident diagnosis and audit data for access review. SLOs can be defined for availability and latency by server. Dashboards also show cache efficiency and model/tool cost. Sampling and retrieval quality should be evaluated separately from infrastructure metrics using an approved test set, with human review for false refusals and unsupported claims.

## 8. Architectural risks and trade-offs

| Risk / trade-off | Mitigation |
|---|---|
| Central gateway becomes an availability or policy bottleneck | Run replicas across zones, minimize gateway logic, cache only registration metadata, and define degraded read-only or offline behavior. |
| Shared platform increases blast radius and complexity | Establish per-server ownership, isolation, independent deployments, scoped credentials, quotas, and capability schemas. |
| A model can misuse valid tools or reach unauthorized roots | Recheck roots and object-level authorization server-side; use typed schemas, exact-payload approvals, and no blanket database credentials. |
| Sensitive context is cached or logged | Partition caches by tenant and authorization, set short TTLs, redact logs, and encrypt restricted audit or investigation stores. |
| Retrieval quality or stale knowledge creates wrong answers | Track source freshness, require citations, support collection-specific refresh, ground answers, and route low-confidence responses for review. |
| Tool proliferation makes discovery and testing expensive | Central registry reviews names and schemas, requires owners and SLOs, deprecates unused tools, and caps capabilities per server. |

Before production, the platform should pass tests for tenant isolation, cross-root access, approval replay, cache isolation, prompt injection, tool-schema validation, secret exposure, replica failover, timeout recovery, and audit completeness. A staged rollout with feature flags, server-level kill switches, and an incident owner provides operational control.

## References

- Model Context Protocol specification: https://modelcontextprotocol.io
- MCP specification - Server Concepts: tools, resources, prompts, sampling, roots, and elicitation
- Enterprise OIDC/OAuth 2.0 authorization and workload identity guidance

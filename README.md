# StepZen

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

StepZen (now IBM API Connect Essentials) is a GraphQL-as-a-Service platform that enables developers to build, deploy, and manage GraphQL APIs by connecting to multiple backends including REST APIs, SQL databases, NoSQL databases, GraphQL endpoints, and SOAP services. APIs are defined declaratively using GraphQL SDL with custom directives like @rest and @dbquery. StepZen runs a high-performance in-memory Golang GraphQL engine deployed on Kubernetes, optimizing queries at runtime for low latency and high throughput.

**Areas:** Backend Integration · GraphQL · API Gateway · REST to GraphQL · IBM · Data Federation

## StepZen on APIs.io

Everything profiled for StepZen is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/stepzen/](https://apis.io/providers/stepzen/)** — or go straight to one of the APIs or properties below.

### APIs (5)

- [StepZen GraphQL API](https://apis.io/apis/stepzen/stepzen-api/) — GraphQL API platform for connecting to REST, databases, and other backends, automatically generating a GraphQL schema and resolvers from your data sources.…
- [StepZen Admin API](https://apis.io/apis/stepzen/stepzen-admin-api/) — REST API for managing StepZen accounts, deployed GraphQL endpoints, API keys, and usage metrics programmatically.
- [StepZen Account API](https://apis.io/apis/stepzen/stepzen-account-api/) — Account information and settings
- [StepZen API Keys API](https://apis.io/apis/stepzen/stepzen-api-keys-api/) — Manage API keys for endpoint access
- [StepZen Endpoints API](https://apis.io/apis/stepzen/stepzen-endpoints-api/) — Manage deployed GraphQL API endpoints

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### GraphQL (1)

GraphQL schemas.

- [StepZen GraphQL API](https://apis.io/graphqls/stepzen/stepzen-graphql/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [StepZen Agentic Access](https://apis.io/agentic-access/stepzen/stepzen-agentic-access/)

#### JSON Schema (7)

The data models the API reads and writes.

- [Account](https://apis.io/schemas/stepzen/stepzen-account/)
- [ApiKey](https://apis.io/schemas/stepzen/stepzen-api-key/)
- [ApiKeysListResponse](https://apis.io/schemas/stepzen/stepzen-api-keys-list-response/)
- [CreateApiKeyRequest](https://apis.io/schemas/stepzen/stepzen-create-api-key-request/)
- [CreateEndpointRequest](https://apis.io/schemas/stepzen/stepzen-create-endpoint-request/)
- [StepZen Endpoint](https://apis.io/schemas/stepzen/stepzen-endpoint/)
- [EndpointsListResponse](https://apis.io/schemas/stepzen/stepzen-endpoints-list-response/)

#### JSON Structure (1)

Data models expressed in JSON Structure.

- [StepZen Endpoint Structure](https://apis.io/json-structure/stepzen/stepzen-endpoint-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Stepzen Context](https://apis.io/jsonld/stepzen/stepzen-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [StepZen Vocabulary](https://apis.io/vocabularies/stepzen/stepzen-vocabulary/)

#### Examples (1)

Example requests and responses.

- [StepZen List Endpoints Example](https://apis.io/examples/stepzen/stepzen-list-endpoints-example/)

#### Collections (4)

Postman and Open Collection request collections.

- [StepZen Admin Account API](https://apis.io/collections/stepzen/open-stepzen-account-api/)
- [StepZen Admin API](https://apis.io/collections/stepzen/open-stepzen-admin/)
- [StepZen Admin Account API Keys API](https://apis.io/collections/stepzen/open-stepzen-api-keys-api/)
- [StepZen Admin Account Endpoints API](https://apis.io/collections/stepzen/open-stepzen-endpoints-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [StepZen — jsonschema rules](https://apis.io/rules/stepzen/stepzen-jsonschema-spectral-rules/)
- [StepZen API Rules](https://apis.io/rules/stepzen/stepzen-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [StepZen Authentication](https://apis.io/security/stepzen/stepzen-authentication/)
- [StepZen Domain Security](https://apis.io/security/stepzen/stepzen-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [StepZen Plans Pricing](https://apis.io/plans/stepzen/stepzen-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [StepZen Rate Limits](https://apis.io/rate-limits/stepzen/stepzen-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [StepZen Finops](https://apis.io/finops/stepzen/stepzen-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://stepzen.com/)
- [Documentation](https://stepzen.com/docs)
- [Getting started](https://developer.ibm.com/search?q=getting%20started)
- [GitHub](https://github.com/stepzen-dev)

## API Evangelist rating

**Kin Score 30.4** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 57.1 |
| Contract quality | 60.6 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 32.1 |
| Access clarity | 6.4 |

**Agent readiness 24.7** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 10.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/stepzen/](https://apis.io/providers/stepzen/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for StepZen: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/stepzen/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

# Auto.dev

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

Auto.dev provides automotive data APIs for developers and AI agents, including global VIN decoding, used-car vehicle listings with real-time market pricing and dealer data, vehicle specifications, photos, and NHTSA safety recalls. The REST API is served from https://api.auto.dev with API key authentication.

**Areas:** Automotive · Vehicle Data · VIN Decoding · Vehicle Listings · Recalls

## Auto.dev on APIs.io

Everything profiled for Auto.dev is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/auto-dev/](https://apis.io/providers/auto-dev/)** — or go straight to one of the APIs or properties below.

### APIs (7)

- [Auto.dev Financial Calculations API](https://apis.io/apis/auto-dev/auto-dev-financial-calculations-api/) — Calculate vehicle-related costs including payments, interest rates, taxes, fees, and total cost of ownership
- [Auto.dev Pricing & Incentives API](https://apis.io/apis/auto-dev/auto-dev-pricing-incentives-api/) — A vehicle's current market values, and the manufacturer incentives offered on new vehicles
- [Auto.dev Safety & Recalls API](https://apis.io/apis/auto-dev/auto-dev-safety-recalls-api/) — Access vehicle safety information including recall history and active recall alerts
- [Auto.dev Vehicle Information API](https://apis.io/apis/auto-dev/auto-dev-vehicle-information-api/) — Retrieve comprehensive vehicle data including VIN decoding, specifications, photos, and OEM build information
- [Auto.dev Vehicle Listings API](https://apis.io/apis/auto-dev/auto-dev-vehicle-listings-api/) — Search and retrieve vehicle listings from dealers across the United States
- [Auto.dev Vehicle Lookup API](https://apis.io/apis/auto-dev/auto-dev-vehicle-lookup-api/) — Convert license plates to VIN numbers and perform reverse vehicle lookups
- [Auto.dev Dealers API](https://apis.io/apis/auto-dev/auto-dev-dealers-api/) — Find dealers, and read their contact details and inventory statistics

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [auto-dev](https://apis.io/servers/auto-dev/auto-dev/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Auto.dev Agentic Access](https://apis.io/agentic-access/auto-dev/auto-dev-agentic-access/)

#### JSON Schema (20)

The data models the API reads and writes.

- [IncentivesResponse](https://apis.io/schemas/auto-dev/auto-dev-incentives-response/)
- [InterestRatesResponse](https://apis.io/schemas/auto-dev/auto-dev-interest-rates-response/)
- [Listing](https://apis.io/schemas/auto-dev/auto-dev-listing/)
- [ListingsResponse](https://apis.io/schemas/auto-dev/auto-dev-listings-response/)
- [OemBuildDataResponse](https://apis.io/schemas/auto-dev/auto-dev-oem-build-data-response/)
- [OemBuildPartialResponse](https://apis.io/schemas/auto-dev/auto-dev-oem-build-partial-response/)
- [OpenRecallsResponse](https://apis.io/schemas/auto-dev/auto-dev-open-recalls-response/)
- [PlateToVinResponse](https://apis.io/schemas/auto-dev/auto-dev-plate-to-vin-response/)
- [PriceResponse](https://apis.io/schemas/auto-dev/auto-dev-price-response/)
- [SingleListingResponse](https://apis.io/schemas/auto-dev/auto-dev-single-listing-response/)
- [SpecsResponse](https://apis.io/schemas/auto-dev/auto-dev-specs-response/)
- [TaxesFeesResponse](https://apis.io/schemas/auto-dev/auto-dev-taxes-fees-response/)
- [TotalCostOwnershipResponse](https://apis.io/schemas/auto-dev/auto-dev-total-cost-ownership-response/)
- [VehiclePaymentsResponse](https://apis.io/schemas/auto-dev/auto-dev-vehicle-payments-response/)
- [VehicleRecallsPartialResponse](https://apis.io/schemas/auto-dev/auto-dev-vehicle-recalls-partial-response/)
- [VehicleRecallsResponse](https://apis.io/schemas/auto-dev/auto-dev-vehicle-recalls-response/)
- [VehicleSpecsPartialResponse](https://apis.io/schemas/auto-dev/auto-dev-vehicle-specs-partial-response/)
- [VehicleSpecsResponse](https://apis.io/schemas/auto-dev/auto-dev-vehicle-specs-response/)
- [VinDecodePartialResponse](https://apis.io/schemas/auto-dev/auto-dev-vin-decode-partial-response/)
- [VinDecodeResponse](https://apis.io/schemas/auto-dev/auto-dev-vin-decode-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Auto Dev Context](https://apis.io/jsonld/auto-dev/auto-dev-context/)

#### Collections (6)

Postman and Open Collection request collections.

- [Auto.dev API](https://apis.io/collections/auto-dev/open-auto-dev/)
- [Auto.dev Dealers API](https://apis.io/collections/auto-dev/open-auto-dev-dealers-api/)
- [Auto.dev Dealers Listings API](https://apis.io/collections/auto-dev/open-auto-dev-listings-api/)
- [Auto.dev Dealers Market Value API](https://apis.io/collections/auto-dev/open-auto-dev-market-value-api/)
- [Auto.dev Dealers Recalls API](https://apis.io/collections/auto-dev/open-auto-dev-recalls-api/)
- [Auto.dev Dealers VIN Decoding API](https://apis.io/collections/auto-dev/open-auto-dev-vin-decoding-api/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Auto.dev API Rules](https://apis.io/rules/auto-dev/auto-dev-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Auto.dev Authentication](https://apis.io/security/auto-dev/auto-dev-authentication/)
- [Auto.dev Domain Security](https://apis.io/security/auto-dev/auto-dev-domain-security/)
- [Auto.dev Vulnerability Disclosure](https://apis.io/security/auto-dev/auto-dev-vulnerability-disclosure/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Auto.dev Plans Pricing](https://apis.io/plans/auto-dev/auto-dev-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Auto.dev Rate Limits](https://apis.io/rate-limits/auto-dev/auto-dev-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Auto.dev Finops](https://apis.io/finops/auto-dev/auto-dev-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.auto.dev)
- [Documentation](https://docs.auto.dev)
- [Getting started](https://docs.auto.dev/v2/getting-started)
- [API reference](https://docs.auto.dev/llms.txt)
- [Pricing](https://www.auto.dev/pricing)
- [Support](https://support.auto.dev/)
- [Blog](https://www.auto.dev/blog/rss.xml)
- [Terms of service](https://www.auto.dev/terms)
- [Privacy policy](https://www.auto.dev/privacy)
- [GitHub](https://github.com/drivly)

## API Evangelist rating

**Kin Score 29.8** — thin · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 51.9 |
| Contract governance | 13.6 |
| Operational transparency | 11.9 |
| Developer ergonomics | 31.0 |
| Access clarity | 6.4 |

**Agent readiness 58.2** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | na |
| Error Semantics | verified |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | served (partial credit) |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/auto-dev/](https://apis.io/providers/auto-dev/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Auto.dev: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/auto-dev/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

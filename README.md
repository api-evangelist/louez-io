# Louez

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

Louez (Louez.io) is a French equipment rental management platform: an online rental storefront, live stock and booking management, payments and card deposits through Stripe, and rental contracts with e-signature. It runs as a hosted SaaS at app.louez.io with data hosted in France, or self-hosted from its open-source code under the GNU AGPLv3. It publishes a beta REST API with an OpenAPI document and a remote MCP server so AI agents such as Claude and ChatGPT can run a rental store.

**Areas:** Company · Equipment Rental · Rental Management · SaaS · Bookings · Payments · E-Signature · Open Source · MCP

## Louez on APIs.io

Everything profiled for Louez is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/louez-io/](https://apis.io/providers/louez-io/)** — or go straight to one of the APIs or properties below.

### APIs (21)

- [Louez MCP Server](https://apis.io/apis/louez-io/louez-mcp-server/) — Remote MCP server that lets Claude, ChatGPT and other MCP clients run a Louez store with 100+ tools, authenticated with OAuth (no API key), per…
- [Louez Account API](https://apis.io/apis/louez-io/louez-io-account-api/) — The Louez account the API key acts for.
- [Louez Billing API](https://apis.io/apis/louez-io/louez-io-billing-api/) — What Louez bills the store, and the card Louez bills.
- [Louez Categories API](https://apis.io/apis/louez-io/louez-io-categories-api/) — How the store groups its products, with their images and their order.
- [Louez Handoffs API](https://apis.io/apis/louez-io/louez-io-handoffs-api/) — Steps only a person can take in their browser, such as Stripe's identity checks, adding a billing card, or approving a write that needs the approval of the…
- [Louez Inbox API](https://apis.io/apis/louez-io/louez-io-inbox-api/) — What needs the store's attention, such as booking requests to answer, late returns, failed payments or messages that did not go out: read what is new since…
- [Louez Jobs API](https://apis.io/apis/louez-io/louez-io-jobs-api/) — Work Louez runs in the background, such as an AI photo enhancement: where it stands, and its result.
- [Louez Online store API](https://apis.io/apis/louez-io/louez-io-online-store-api/) — The store's public site: its address, its appearance and its images.
- [Louez Partners API](https://apis.io/apis/louez-io/louez-io-partners-api/) — The store's local partners, such as campsites and hotels that send customers through their own link, and their monthly statements: what each booking earns…
- [Louez Payments API](https://apis.io/apis/louez-io/louez-io-payments-api/) — The payments, deposit returns and refunds given by hand recorded on a reservation: record one, delete one recorded by mistake, or list the deposits still to…
- [Louez Products API](https://apis.io/apis/louez-io/louez-io-products-api/) — What the store rents: its products, their prices, photos and status, their order, and what happened to each.
- [Louez Reservations API](https://apis.io/apis/louez-io/louez-io-reservations-api/) — Rental requests, quotes and bookings, from the request to the return: list and read them, follow the calendar, the planning and what is due or late, change…
- [Louez Search API](https://apis.io/apis/louez-io/louez-io-search-api/) — One search across the store's products, reservations and customers, as the dashboard's search bar does.
- [Louez Seasonal pricing API](https://apis.io/apis/louez-io/louez-io-seasonal-pricing-api/) — Prices that replace a product's own rates on the days of a season.
- [Louez Settings API](https://apis.io/apis/louez-io/louez-io-settings-api/) — How the store runs: its information, company and legal details, legal texts, reservation rules, business hours, delivery, pickup points and taxes.
- [Louez Statistics API](https://apis.io/apis/louez-io/louez-io-statistics-api/) — The store's figures: its dashboard's, its revenue over a period, and how each product performs.
- [Louez Stores API](https://apis.io/apis/louez-io/louez-io-stores-api/) — The stores within reach, a new one, and the launch of a store: what it still lacks before customers can book, and putting it online.
- [Louez Stripe API](https://apis.io/apis/louez-io/louez-io-stripe-api/) — The store's Stripe account, through which customers pay online: connect it, open its Stripe dashboard and refresh its status.
- [Louez Team API](https://apis.io/apis/louez-io/louez-io-team-api/) — The people who work in the store, and the invitations to join it.
- [Louez Units API](https://apis.io/apis/louez-io/louez-io-units-api/) — The tracked items of a product, each with its own identifier: their details and history, downtime for repair or maintenance, and retiring a unit for good.
- [Louez Variants API](https://apis.io/apis/louez-io/louez-io-variants-api/) — The options products come in, such as size or colour, shared by the store's products, and their values.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Louez Agentic Access](https://apis.io/agentic-access/louez-io/louez-io-agentic-access/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Louez Io Context](https://apis.io/jsonld/louez-io/louez-io-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Louez Louez Api Overlay](https://apis.io/overlays/louez-io/louez-io-louez-api-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Louez API Rules](https://apis.io/rules/louez-io/louez-io-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Louez Authentication](https://apis.io/security/louez-io/louez-io-authentication/)
- [Louez Domain Security](https://apis.io/security/louez-io/louez-io-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Louez Plans Pricing](https://apis.io/plans/louez-io/louez-io-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Louez Rate Limits](https://apis.io/rate-limits/louez-io/louez-io-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://louez.io/)
- [Documentation](https://louez.io/en/guides)
- [Getting started](https://louez.io/en/guides/start-a-rental-business)
- [API reference](https://app.louez.io/api/v1/docs)
- [Pricing](https://louez.io/en/pricing)
- [Sign up](https://app.louez.io/signup?locale=en)
- [Support](https://louez.io/en/contact)
- [Changelog](https://louez.io/en/changelog)
- [Blog](https://louez.io/en/blog)
- [Terms of service](https://louez.io/en/legal/terms)
- [Privacy policy](https://louez.io/en/legal/privacy-policy)
- [GitHub](https://github.com/Synapsr)
- [Status](https://status.louez.io/)

## API Evangelist rating

**Kin Score 64.4** — strong · rubric 0.27.0 · scored 2026-12-24

| Facet | Score |
|---|---|
| Discoverability | 71.7 |
| Contract quality | 49.3 |
| Contract governance | 79.1 |
| Operational transparency | 73.2 |
| Developer ergonomics | 54.0 |
| Access clarity | 73.2 |

**Agent readiness 62.1** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | verified |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | — |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | unknown |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |

**Regulatory alignment 22.3** — Payments

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/louez-io/](https://apis.io/providers/louez-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Louez: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/louez-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).

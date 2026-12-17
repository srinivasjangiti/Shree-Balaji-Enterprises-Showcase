# Shree Balaji Enterprises

**Client work · Real estate platform · Production deployment**

A customer-facing property discovery and advisory website for Shree Balaji Enterprises, serving Mumbai and the Mumbai Metropolitan Region. Built by Srinivas Jangiti as a real business website, rather than a sample application.

[**Visit the live website**](https://shreebalajienterprises.live/) · [Developer portfolio](https://srinivasjangiti.in/) · [LinkedIn](https://www.linkedin.com/in/srinivasajan/)

<a href="https://shreebalajienterprises.live/"><img src="https://raw.githubusercontent.com/srinivasjangiti/srinivasjangiti/main/assets/editorial/sbe.svg" alt="Shree Balaji Enterprises website preview from my public portfolio" width="560" /></a>

> This is a documentation-only engineering case study. The production application, proprietary source code, private integrations and business data are not included.

## The problem

A local real-estate advisory needs more than a static brochure. Prospective buyers, tenants and sellers need to discover relevant properties, understand different localities, estimate affordability and contact the business without navigating fragmented listings or generic enquiry channels.

## What I delivered

I built the public-facing website around those real customer journeys, with a consistent information architecture and an interface that connects property research to advisory enquiries.

| Capability | Engineering / product contribution | Inspect live |
| --- | --- | --- |
| Property discovery | Dedicated buying and rental journeys, listing search and filters, individual property detail pages | [Buy](https://shreebalajienterprises.live/buy) · [Rent](https://shreebalajienterprises.live/rent) |
| Regional discovery | Locality-specific information and navigation across 13+ areas of the Mumbai Metropolitan Region | [Locations](https://shreebalajienterprises.live/locations) |
| Property-owner journey | A dedicated selling page that explains the process and provides an enquiry path | [Sell](https://shreebalajienterprises.live/sell) |
| Affordability tools | Interactive EMI estimator with loan amount, rate and term inputs and a principal/interest breakdown | [Home loans](https://shreebalajienterprises.live/home-loans) |
| Lead generation | Contextual enquiry forms and direct contact pathways for different customer needs | [Website](https://shreebalajienterprises.live/) |

## Technical overview

**Stack:** Next.js · TypeScript · Vercel

The following diagram represents the public user journeys, not confidential infrastructure or an internal system design.

```mermaid
flowchart LR
    A[Visitor] --> B[Property platform]
    B --> C[Buy and rent discovery]
    B --> D[Locality guides]
    B --> E[EMI estimator]
    B --> F[Sell property]
    C --> G[Property detail]
    D --> C
    G --> H[Enquiry or contact]
    E --> H
    F --> H
```

### Engineering priorities

- Distinct, interlinked page types for listings, individual properties, localities and advisory services.
- Search-oriented information architecture with descriptive page titles and publicly discoverable routes.
- Interactive estimates and enquiry-focused user journeys that support the business's real workflows.
- Consistent visual design and a production deployment on a dedicated domain.

## Delivery evidence

- **Live production website:** [shreebalajienterprises.live](https://shreebalajienterprises.live/)
- **Public attribution:** The website footer identifies Srinivas Jangiti as its builder.
- **Observable scope:** Property listings, individual detail pages, area guides, selling and financing pages, calculator and enquiry interfaces.

Traffic, conversion, ranking and performance improvements are not reported here because no independently verified measurement is available. The live website is the primary demonstration; this repository is not a runnable copy of the application.

## Source and confidentiality

The application was developed for Shree Balaji Enterprises. Production source code, credentials, private data, internal administration and other non-public business details are intentionally excluded. No open-source licence is granted for the production application. The linked public preview is provided only to demonstrate delivered work.

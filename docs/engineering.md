# Engineering case study

[← Shree Balaji Enterprises overview](../README.md)

## Business and product context

Shree Balaji Enterprises operates in property advisory. The public site must serve several different intentions: browsing listings, learning about a locality, seeking financing guidance, or approaching the business to sell property. The project translates these needs into navigable page types rather than relying on a single promotional landing page.

## Public application model

The site was developed with Next.js and TypeScript, deployed through Vercel and delivered on a dedicated domain. The following page model describes the observable customer experience, not private application modules, APIs, data schemas or infrastructure.

| Page type | Purpose | User's next decision |
| :--- | :--- | :--- |
| [Homepage](https://shreebalajienterprises.live/) | Introduce business scope and initiate property discovery. | Select a search intent, location or service. |
| [Buy](https://shreebalajienterprises.live/buy) / [Rent](https://shreebalajienterprises.live/rent) | Organize inventory discovery by transaction type. | Narrow results and open a relevant property. |
| Property detail | Present a listing in greater context. | Decide whether to contact an advisor. |
| [Locations](https://shreebalajienterprises.live/locations) | Explain and connect regional markets to property search. | Choose an area and explore relevant inventory. |
| [Sell](https://shreebalajienterprises.live/sell) | Explain the property-owner advisory journey. | Initiate a seller enquiry. |
| [Home loans](https://shreebalajienterprises.live/home-loans) | Provide financing guidance and an interactive estimate. | Explore repayment assumptions before requesting advice. |

## Interaction design

**Property discovery.** Location, property category and price are meaningful constraints for a property seeker. The search experience makes these constraints visible early. Detail pages then provide a more focused decision surface than a generic enquiry form.

**Locality research.** The website exposes regional discovery for users who have not yet chosen a neighbourhood. This introduces a second route into the property search experience, complementing visitors who arrive knowing exactly where they want to look.

**Affordability exploration.** The EMI estimator accepts loan-related inputs and presents repayment estimates, including the principal/interest relationship. It is a decision-support interface, not a binding lending offer. Actual lending terms depend on the lender and customer circumstances.

**Enquiry hand-off.** Contact pathways are presented in the context of the user's current task, whether that is property discovery, selling or financing guidance.

## Delivery and engineering trade-offs

| Decision | Rationale | Boundary |
| :--- | :--- | :--- |
| Separate intent-specific routes | Make distinct customer journeys easier to discover and share. | Requires consistency across multiple page types and navigation paths. |
| Interactive filtering and financing tools | Support exploration without relying on a conversation for every preliminary question. | Accuracy depends on the information and inputs available to the public experience. |
| Dedicated production domain | Give the business a direct, shareable public website. | Ongoing domain and hosting operations remain business responsibilities. |
| Public case study instead of source publication | Demonstrate the delivered experience while protecting client ownership. | Internal architecture, inventory management, private data and integrations cannot be inspected here. |

## Production evidence

The public domain provides the customer-facing application and credits its developer in the footer. Project captures in this repository document actual presentation states. No independently measured conversion lift, load-time result, accessibility conformance, or SEO ranking is asserted.

See [verification](verification.md) for how to inspect the website as a public visitor.

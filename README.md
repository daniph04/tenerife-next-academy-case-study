<a href="https://tenerifenextacademy.com/"><img src="assets/banner.svg" width="100%" alt="Tenerife Next Academy: website delivery case study. Bilingual website for a football training-trip programme, live since November 2024."></a>

<p align="center">
  <a href="https://tenerifenextacademy.com/"><img src="assets/btn-open.svg" height="36" alt="Visit the website"></a>
  <a href="#what-i-contributed"><img src="assets/btn-docs.svg" height="36" alt="What I did"></a>
  <a href="https://daniph04.github.io"><img src="assets/btn-dani.svg" height="36" alt="Ask DANI about it"></a>
</p>

A stakeholder-led web project for Tenerife Next Academy, a football-training concept for teams, academies, university programs, players, and families planning training periods in Tenerife.

The work combined product discovery, information architecture, content structure, responsive implementation, deployment preparation, analytics, privacy controls, and ongoing technical support. The source repository remains private; this public case study shows the product decisions, verified build state, and boundaries without exposing credentials or private stakeholder material.

## Official website

### [Visit Tenerife Next Academy →](https://tenerifenextacademy.com/)

This case study links to the organization’s official domain. It does not mirror or host the website, and the Vercel project URL is not presented as a separate public product.

## The problem

The organization needed more than a single promotional page. Different audiences needed to understand:

- what a training period in Tenerife includes;
- which facilities and accommodation options are available;
- how programs can be adapted to a team's roster, dates, and objectives;
- what previous experiences looked like;
- how to move from interest to a structured enquiry;
- how media, analytics, cookies, and contact data are handled.

I translated those needs into a navigable site, reusable content model, contact journey, and release checklist.

## What I contributed

- Structured the site around the visitor journey: destination, facilities, accommodation, experiences, news, and contact.
- Turned stakeholder content and media into responsive pages and reusable components.
- Built and iterated the private Next.js and TypeScript implementation with AI coding tools integrated into development and review.
- Added English and Spanish presentation, MDX-based news content, media handling, responsive navigation, and mobile layouts.
- Integrated Resend for the contact flow and Vercel Web Analytics and Speed Insights for operational visibility.
- Added privacy, terms, cookies, legal notice, robots, and sitemap routes.
- Ran local lint, production-build, route, responsive, and content checks; documented unresolved release gates instead of claiming launch readiness.

AI coding tools substantially assisted implementation. I made the product and content decisions, supplied context and constraints, reviewed the generated work, tested the site, and decided what needed another iteration.

## Product walkthrough

### 1. Establish the offer

The homepage introduces the academy, the Tenerife setting, and the main planning action without forcing visitors through technical or operational detail.

### 2. Make the facilities concrete

The facilities route turns a broad “training in Tenerife” claim into specific components: natural-grass fields, a 50 m pool, gym and strength areas, recovery options, accommodation, and proximity to the island.

### 3. Explain the destination

The destination content supports the sporting offer with travel, climate, recovery, and island context. It is a separate decision layer rather than a decorative gallery.

### 4. Convert interest into a structured enquiry

The contact journey asks visitors to plan around a roster, dates, and goals. The responsive version keeps the main actions and program information usable on a phone.

The dated screenshots remain in [`assets/`](assets/) as build evidence. The official website is the primary presentation.

## Verified implementation

| Area | Verified state on 11 Aug 2026 |
|---|---|
| Framework | Next.js 16.2.12, React 19.2.8, TypeScript, Tailwind CSS 4 |
| Content | Reusable components plus English/Spanish MDX news content |
| Contact | Resend-backed server route with environment-based configuration |
| Observability | Vercel Web Analytics and Speed Insights integrated |
| Discovery | `robots` and sitemap routes present |
| Quality | `npm run lint` passed |
| Production build | `npm run build` passed and reported 34 route outputs |
| Responsive evidence | Desktop and 390 × 844 mobile captures reviewed |

See [Build and release audit](docs/BUILD-AND-RELEASE-AUDIT.md) for the exact checks and open gates.

## Live status and release boundaries

The implementation and Vercel configuration were reviewed on 11 August 2026, when the official domain did not resolve normally. It was working again when checked on 18 December 2026.

- In August the domain was unavailable because its registrar status included `clientHold`, a registrar matter and not a problem with the build.
- `npm audit` reported seven dependency advisories: one low and six high, including transitive findings involving the Next.js dependency tree. They require triage before a clean security claim can be made.
- The private compliance inventory marks some experience photography as requiring image-rights confirmation, including possible minors. Those photographs are intentionally excluded from this public case study.
- No claims are made about traffic, leads, conversions, revenue, or customer outcomes.

## Repository map

- [Product and information architecture](docs/PRODUCT-AND-INFORMATION-ARCHITECTURE.md)
- [Build and release audit](docs/BUILD-AND-RELEASE-AUDIT.md)
- [Privacy, media, and evidence boundaries](docs/PRIVACY-MEDIA-AND-BOUNDARIES.md)

## What this demonstrates

- translating a stakeholder brief into a working product structure;
- product, content, and technical decisions across a multi-route website;
- Next.js, TypeScript, responsive implementation, and MDX content;
- contact delivery, analytics, performance measurement, SEO discovery, and legal routes;
- QA and handoff that distinguish a passing build from a production-ready release.

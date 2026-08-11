# Product and information architecture

## Audiences and decisions

| Audience | Primary question | Product response |
|---|---|---|
| Team or academy decision-maker | Can this program support our roster and objectives? | Facilities, program framing, accommodation, and a planning contact journey |
| University program | Can the trip fit a structured sporting calendar? | Team-oriented language, facilities, experience evidence, and enquiry details |
| Player or family | What is Tenerife like and what would the experience include? | Destination, accommodation, news, and experience content |
| Stakeholder maintaining the site | Can content be updated without rebuilding every page? | Reusable data structures and MDX-based news content |

## Route model

The verified build includes route outputs for:

- homepage;
- about;
- Tenerife destination;
- facilities and accommodation;
- experiences and individual experience pages;
- destinations and individual destination pages;
- latest news and individual MDX articles;
- insights;
- contact;
- privacy, terms, cookies, and legal notice;
- sitemap and robots.

## Content model

The site separates three content types:

1. **Core proposition pages** — stable explanations of the academy, facilities, and Tenerife.
2. **Structured collections** — experiences and destinations generated from typed data.
3. **Editorial content** — news posts authored in MDX in English and Spanish.

That separation prevents every new article or experience from becoming a one-off page implementation.

## Contact journey

The contact experience is framed around the information required to start a program plan: roster, dates, and goals. A server route handles email delivery through Resend, while environment variables keep service credentials out of source control.

## Responsive behaviour

The navigation collapses to a mobile menu; typography, actions, and section layouts adapt to narrow screens. Verification included a 390 × 844 capture of the contact journey in addition to desktop review.

## Operational integrations

- Vercel Web Analytics for cookieless site analytics;
- Vercel Speed Insights for performance visibility;
- Resend for contact delivery;
- metadata, sitemap, and robots for discovery;
- privacy and legal routes for user-facing boundaries.

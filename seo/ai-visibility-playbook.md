# AI visibility playbook

How C&J gets named in AI answers (ChatGPT, Google AI Overviews/AI Mode, Copilot,
Perplexity, Claude). Scheduled tasks follow this; change it here, not in chat.

## How AI answers pick firms

1. **They search first.** ChatGPT and Copilot mostly use Bing's index; Google's AI
   features use Google's. A page that isn't indexed can't be cited.
2. **They trust third parties over self-claims.** Directories (CCPIA, InterNACHI,
   BBB), review sites (Google, Angi, Thumbtack), trade press (GlobeSt, Bisnow) and
   forums (BiggerPockets) get cited far more than a firm's own "best firms" list.
3. **They need to resolve one entity.** Same name, phone and website everywhere,
   plus profile links (`sameAs`) so "C and J Property Assessments" isn't confused
   with other "C&J" companies.
4. **They quote plain answers.** A direct 1–2 sentence answer under a question
   heading, with FAQ schema, is what gets lifted into an answer.

## What's automated (in this repo)

| Piece | Where | What it does |
|---|---|---|
| Entity data | `entity.yml` | One source for name, phone, area, services, credentials and profile URLs |
| Organization schema | `build.py` → every page | `ProfessionalService` with `@id`, areaServed, services, `sameAs` |
| City schema | `service_city` / `service_state` frontmatter | `Service` schema scoped to the city |
| Pillar flag | `pillar: true` frontmatter | Listed first in llms.txt |
| About page | `pages/about.md` → `/about` | Factual brand page that answers the brand questions AI gets asked |
| Disclosure | `build.py` (slugs `best-`, `c-j-vs-`, `alternatives`, `ranked-by`) | Says C&J publishes the comparison; makes those pages more credible |
| llms.txt | `build.py` | Company facts, services, key guides, city pages, then everything else |
| SEO lint | `build.py` | Warns on titles > 60, descriptions outside 120–160, years in titles, missing FAQ |
| IndexNow | `.github/workflows/indexnow.yml` | Pings Bing with every changed URL after each push |

## The weekly loop

| Day | Task | AI-visibility job |
|---|---|---|
| Mon | SEO & AI visibility report | Run the buyer questions, log which domains and firms appear, compare with last week, and list the **source gaps**: sites that keep appearing where C&J has no listing |
| Thu | Backlinks & traffic growth | Turn source gaps into tracker prospects; check `sameAs` listings still resolve; queue CTR title/meta rewrites (impressions ≥ 50, position ≤ 20, CTR < 1%) in the Blog hand-off |
| Mon/Wed/Fri | Blog article | Apply the hand-off, then write: refresh > city page > pillar. New city pages get `service_city`/`service_state`; new pillars get `pillar: true` |

When Caleb confirms a new profile (GBP, LinkedIn, BBB...), add its URL to
`entity.yml` → `same_as` in the next blog run, and mark it live in the tracker.

## Off-site work only Caleb can do

Tracked in the "C&J backlinks tracker" doc. In rough order of value:

1. Bing Webmaster Tools: import both sites from Search Console and submit both sitemaps.
2. Google Business Profile: complete it, set the service area to NC/VA/SC and ask recent clients for reviews.
3. Send profile URLs (GBP share link, CCPIA listing, LinkedIn) so they go into `sameAs`.
4. BBB, Angi, Thumbtack, InterNACHI, Clutch and Bing Places/Apple Business Connect listings, with the exact same name and phone.
5. Answer investor questions on BiggerPockets; pitch trade press (already in the tracker).

## Measuring

- AI visibility rows: dashboard `datasets/ai_checks` (weekly, 33 questions).
- Google: Search Console via Windsor (`gsc_pages`). Long, conversational queries
  ("what are the best ... asking as: ...") are AI-style queries; track the pages that rank for them.
- Expect 2–6 weeks between a new listing or page and a change in AI answers.

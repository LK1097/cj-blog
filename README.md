# C&J Property Assessments blog

Static blog for https://blog.candjpropertyassessments.com, deployed by Cloudflare Pages.

- `posts/<slug>.md` — one article per file (YAML frontmatter + Markdown/HTML body). The URL is `/<slug>`.
- `static/` — images (WebP) and favicon.
- `python3 build.py` — builds `dist/` (pages, sitemap.xml, robots.txt, llms.txt). **Run it and commit `dist/` with every change.**
- Cloudflare Pages settings: production branch `main`, no build command, output directory `dist`.
- `pages/<slug>.md` — standalone pages (e.g. `/about`), same frontmatter as posts, not listed as articles.
- `entity.yml` — company facts and profile URLs used for schema, footer and llms.txt. Add new profile URLs under `same_as`.
- Post frontmatter extras: `pillar: true` for pillar guides; `service_city` + `service_state` for city pages.
- `.github/workflows/indexnow.yml` — pings Bing via IndexNow with changed URLs after each push.
- `seo/ai-visibility-playbook.md` — the AI visibility process the scheduled tasks follow.
- `content-log.md` — running log of articles written or refreshed by Claude.

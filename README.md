# Egor Markowskij / Sudoceo

Source for [sudoceo.com](https://sudoceo.com), built with Astro, Tailwind CSS and TypeScript, tested with Playwright.

![The sudoceo.com homepage](docs/homepage.png)

## Operator notes

A static personal website. Home, Work, Writing, About, and Contact share a responsive editorial design, accessible navigation, and persistent dark mode. No CMS, analytics, contact database, or browser AI calls. Licensed under Apache License 2.0.

### Local development

Use Node 22.12 or newer.

```sh
npm ci
ASTRO_TELEMETRY_DISABLED=1 npm run dev
npm test
ASTRO_TELEMETRY_DISABLED=1 npm run build
npm run preview
```

Copy `.env.example` to `.env` if you want to override the public identity settings. Canonical URL defaults to `https://sudoceo.com`. Dependencies are locked in `package-lock.json`. No secrets belong in a `PUBLIC_` variable.

For browser checks: `npx playwright install chromium`, then `npm run test:e2e`. Tests cover routes, keyboard navigation, mobile overflow, theme persistence, WCAG checks, SEO metadata, RSS, and draft exclusion. CI repeats these checks on pushes and pull requests.

### Content and approval

Write `.md` or `.mdx` files in `content/articles/`. The included MDX introduction is an **unpublished editable example**, not a published article. Minimum frontmatter:

```yaml
title: "Your title"
description: "A short, accurate summary."
pubDate: 2026-10-09
status: draft
origin: manual
tags: [engineering]
```

Drafts have **no public route** and never appear in Writing, RSS, or the sitemap. To publish after Egor's approval, check every claim, code block, link, and (for MDX) executable component, then set `status: published` and add `reviewedBy: "Egor Markowskij"` and `reviewedAt: YYYY-MM-DD`. Both review and publication dates must be due. Future dates need a new build when due; no scheduler is installed. Missing approval metadata fails the build for published content.

The metadata records approval; it cannot authenticate a human. Configure GitHub branch protection/rulesets to require owner/CODEOWNERS review, and do not give automated writers merge permission. CODEOWNERS is included, but review enforcement must be enabled in the repository settings and may depend on your GitHub plan. The owner may publish their own manually reviewed changes.

### AI drafts from GitHub

A manual script and manually triggered GitHub workflow collect commits by one author from an explicitly selected **public** repository, then ask Cloudflare Workers AI for an article draft. Private sources are rejected. GitHub messages are treated as untrusted input. Source URLs are preserved. The generator always writes `status: draft`, never adds review approval, never commits, merges, or deploys, and refuses overwriting existing files.

Set `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` (Workers AI access) in your local environment. Optionally set `GITHUB_TOKEN` for rate limits. Node can load your ignored `.env`:

```sh
node --env-file=.env scripts/github-draft.mjs sudoceohq/argocd sudoceohq 2026-10-01
```

On GitHub, use **Actions → Draft from GitHub activity → Run workflow**. Add repository secrets `CLOUDFLARE_ACCOUNT_ID` and `WORKERS_AI_API_TOKEN` first. Download the `unpublished-drafts` artifact and inspect it locally. No schedule or automatic publication is configured. Running generation sends public commit messages to Cloudflare and may incur inference charges. Generation has only been tested with mocked API responses unless explicitly reported otherwise.

The source window is bounded to 500 commits and 45 KB; select a shorter period if exceeded. Commit messages describe intent, not proven deployment outcomes. Human review remains necessary for factual correctness, attribution, and safe content.

### Deployment

Live site: **https://sudoceo.com**. Cloudflare Pages project: `sudoceo`; fallback URL: https://sudoceo.pages.dev.

The Pages project has no Git source integration and does not deploy on push. GitHub remains the source of truth. Production updates are Direct Upload of locally tested `dist/` assets after review. Cloudflare Git installation previously returned error `8000011`, which is why Direct Upload is the release path. The apex domain is a proxied CNAME to `sudoceo.pages.dev`; existing email records were preserved.

For a subsequent approved release, authenticate the official Wrangler CLI, then:

```sh
ASTRO_TELEMETRY_DISABLED=1 npm run build
npm test
npm run test:e2e
npx wrangler pages deploy dist --project-name sudoceo --branch main
```

Review the changes and article approvals before deploying. The site is static; no server adapter or paid runtime is needed. `SITE_URL` defaults to `https://sudoceo.com`. Upload only `dist/`, never the repository or ignored research/preview folders. `_headers` supplies browser security headers; the custom 404 prevents an SPA fallback.

Official guidance: [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/).

### Verification

CI runs unit tests, `astro check` plus the production build, and Playwright on pull requests and on `main`. Drafts stay off public routes, RSS, and the sitemap. Workers AI credentials and repository review enforcement remain to be configured; no live AI generation was run.

### Design and factual sources

The design follows the supplied written “Modern Executive” direction: oversized black type, off-white canvas, asymmetric grids, editorial numbering, and restrained red. No reference image was available to inspect. Professional history, education, course certificates, languages, and OCR contribution descriptions were verified against the supplied LinkedIn profile. Project summaries were corroborated in LibraCircu, ThriftyStack, the two OCR repositories, and the public Kleam repository. Private source repositories are not linked, and configuration does not imply a verified production deployment. The ThriftyStack entry links to https://github.com/ThriftyStack/platform. The old `sudoceohq/argocd` URL redirects there. Kleam links to https://github.com/sudoceohq/kleam.

Public contact: `egor.a.markowskij@sudoceo.com`. Adjust copy in `src/pages/` and identity settings in `src/lib/site.ts`.

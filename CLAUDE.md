# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@DESIGN.md

## Commands

Node version is pinned in `.nvmrc` (22+). Use `nvm use` first.

```bash
npm run dev        # dev server on :3000
npm run lint       # eslint (next core-web-vitals + typescript)
npm run typecheck  # tsc --noEmit
npm run build      # static export to out/
npm run preview    # serve out/ (same as the "portfolio-static" entry in .claude/launch.json, port 4173)
```

There is no test suite.
CI (`.github/workflows/deploy-pages.yml`) runs only `npm run build` on push to `main`, then deploys `out/` to GitHub Pages.
Lint and typecheck are not enforced in CI, so run them locally before opening a PR.
`next build` fetches Google Fonts, so a local build can fail offline even when the code is fine.

## Architecture

Static-export Next.js 16 App Router site (`output: "export"`, `trailingSlash: true`) with React 19 and MUI 7.
There is no backend, API route or database.
Pages under `src/app/` are thin wrappers that render a view from `src/components/` (`HomeView`, `BlogView`, `ProjectArticle`, ...).

**All content lives in `src/data/*.ts`, not in components.**
Changing copy or numbers means editing data, and the views render it:

- `portfolio.ts`: `profile`, `experienceTimeline`, `education`, `certifications`, `projects`, `footerNotes`.
- `wins.ts`, `expertise.ts`, `roleStories.ts`, `writing.ts`: the wins, skills, per-role stories and published posts.
- `glossary.ts`: terms referenced from copy with `[[term-id]]` markers (for example `[[github-pages]]`).
  `RichText.tsx` resolves the markers, so use them instead of hand-writing links.

Dynamic routes (`experience/[slug]`, `projects/[slug]`) use `generateStaticParams` over the data arrays.
Adding an entry to `experienceTimeline` or `projects` creates its page automatically.
Unknown slugs call `notFound()`.

### Base path (GitHub Pages)

The site is served under `/<repo-name>` in production.
`next.config.ts` derives `basePath` from `GITHUB_REPOSITORY` when running in Actions, or from `NEXT_PUBLIC_BASE_PATH`.
Any static asset URL from `public/` (images, the resume PDF, logos) must go through `withBasePath()` in `src/lib/assetPath.ts`, or it will 404 in production while working in dev.
`images.unoptimized` is on, so `next/image` does no resizing.

## Conventions that are easy to miss

- **Private repos must not be linked.** `PortfolioProject.repoUrl` is optional.
  Omit it for private repos, so no link leads to a 404 (see AgentPortal).
- **Numbers come from the private career repo** (`WINS.md`, `BULLET-BANK.md`), not from this one.
  When a metric changes there, update `wins.ts`, `portfolio.ts` and the resume together.
- **Resume PDF** is `public/Kunal-Ninawe-Resume.pdf`.
  It is built elsewhere (the job-search-engine repo's `base-v8` role, `Base-v8/generated/`) and copied in.
  Do not edit it by hand, and keep its bullets aligned with the OpenCFO entry in `portfolio.ts`.
- This repo is **public**: no private career material, interview notes or unreleased numbers.
- `README.md` says `ExperienceSection.tsx` holds `REQUESTED_MILESTONES` / `EXPERIENCE_SEGMENT_TOKENS` that must match `experienceTimeline`.
  That file no longer exists, so the README is stale on this point and the timeline is driven by `experienceTimeline` alone.
- TypeScript is `strict`, and the `@/*` alias maps to `src/*`.

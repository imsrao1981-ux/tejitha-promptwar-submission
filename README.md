# Northstar — Your Career, Connected

Northstar is a responsive Career OS hackathon MVP for college students. It connects one student profile to career discovery, an editable roadmap, learning resources, projects, opportunities, professional identity, sample internships and jobs, and a profile-aware career guide.

## Run locally

Use Node.js 20+ and the pinned pnpm version.

```bash
corepack enable
pnpm install --frozen-lockfile
pnpm dev:static
```

The development app listens on port 3000 by default. In the Manus workspace, the managed development command runs the preview server; do not start a duplicate process on the same port.

```bash
pnpm check
pnpm test
pnpm build:static
```

The static production output is `dist/public`. Serve that directory through an HTTPS-capable static host with an SPA fallback to `index.html`. The static build also creates an offline asset manifest and versioned service worker. After a successful initial production visit and cache installation, the app can reopen offline. Development Preview intentionally does not register a service worker to prevent stale source during edits. First-time use still requires downloading the app.

## Demo walkthrough

On first visit, choose **Explore a sample student journey**, or create your own profile. The demo profile is an illustrative second-year student named Aarav, not a real user. The dashboard shows actual roadmap completion, projects, self-reported skills, and saved items.

Visit **Discover** to select a career path. Review the milestones in **My roadmap**, edit a step, and mark it complete; the overview updates from the same state. Browse grounded documentation resources in **Learn & upskill**. Create or edit a project in **Build & showcase**. Save sample opportunities, draft your professional introduction, and track a sample application. Ask the **Career guide** what to do this week to get a practical answer grounded in the current profile and unfinished milestones.

## Honest demo boundaries

No API key, account, database, or backend is required. The career guide uses deterministic, profile-aware local logic, not a live Gemini or external AI call. The interface labels it as a demo guide. Student data and chat text are not sent to an AI service.

Job and opportunity cards are fictional examples, clearly marked as samples; they are not live vacancies or active event announcements. Learning links point to documentation and learning sites, but availability and content may change. Career suggestions are exploratory guidance, not a diagnosis or a promise of employment.

The student's state is saved in this browser's `localStorage`; it survives refresh but does not sync between devices. Clearing browser data removes it. Use **Workspace & privacy → Export workspace** for a JSON backup. The current MVP exports backups but does not import them. Loading the sample journey replaces current local state after an in-app confirmation. If storage is unavailable, the app shows a warning and remains usable for the session.

## Project structure

`client/src/pages/Northstar.tsx` contains the responsive shell and overview. `client/src/components/Onboarding.tsx` contains profile setup. `CareerModules.tsx` contains connected module interactions. `client/src/lib/career.ts` provides typed domain data, recommendations, roadmaps, honest identity drafts, and demo-guide logic. `useCareerStore.ts` validates and persists the state. `career.test.ts` covers the domain logic.

The starter's unused Express/tRPC/Drizzle helpers remain available in the repository, but they are not needed or invoked by this static demo. Do not place API keys in browser source. A future live Gemini integration would need a secure backend or platform secrets mechanism, and explicit disclosure of data sent externally.

## Assets

DM Sans is bundled locally under the SIL Open Font License; its license is at `client/public/fonts/OFL.txt`. Source: https://github.com/google/fonts/tree/main/ofl/dmsans. Interface icons use Lucide React. The app mark adapts the interface's sparkle motif. No stock photographs are needed for this dashboard.

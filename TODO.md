# Northstar Career OS — Delivery Outcomes

- [x] **Student onboarding and dashboard.** Onboard students with an editable profile and show a personalized dashboard with their career direction, progress, and next action. Seed a demo profile so judges can explore without entering personal information. Keep the flow usable without API keys or network access.
- [x] **Career discovery.** Discover career paths with explanations of suggested roles, relevant skills, and areas to explore. Recommendations are guidance, not a definitive aptitude diagnosis, and may be selected or changed.
- [x] **Editable roadmap and progress.** Create an editable career roadmap with milestones, timeframes, dependencies, and completion tracking. Use actual completed items for progress and reflect updates on the dashboard.
- [x] **Learning and resources.** Recommend learning actions and resources tied to roadmap skill gaps. Do not invent or misrepresent resources; distinguish demo/sample content.
- [x] **Projects and showcase.** Create and update project portfolio cards linked to skills and career goals, with problem, status, skills, and optional demo/repository links.
- [x] **Opportunities beyond jobs.** Explore sample opportunities beyond jobs, such as events, competitions, communities, or volunteering, with clear sample labels and save controls.
- [x] **Professional identity.** Draft and edit a headline, bio, and portfolio introduction using only student-provided details. Keep generated drafts editable and do not invent achievements, credentials, or experience.
- [x] **Internships and jobs.** Browse and filter internship/job examples, save listings, and track application status. Clearly label simulated listings and never present them as live vacancies.
- [x] **AI career guide.** Provide profile-aware demo responses, suggested actions, and links into relevant modules. Clearly communicate demo/fallback behavior and keep the app useful without a key or network access.
- [x] **Connected responsive app and persistence.** Connect profile data and progress across all eight modules. Persist profile, completed milestones, projects, and saved items in local browser storage; support desktop and mobile navigation; include useful loading, empty, and error states where relevant.

## Delivery evidence

TypeScript checks passed. All 25 unit tests passed, including five regression cases covering untouched onboarding persistence, migration of the old zero-hours default, preservation of manually written identity text, safe hour normalization, and persistent sequential dependencies. The static production build passed and generated a versioned offline cache manifest containing 10 actual build assets. The managed preview serves app HTML, the route manifest, and the local font successfully.

A read-only integration review traced the shared profile and state across all modules. Its three confirmed findings were fixed and covered by the affected checks. No browser automation or screenshot inspection was used. The career guide is intentionally a labeled deterministic local demo; live Gemini integration and live listings are outside this confirmed MVP scope.

# MiniMe Lab — 30-day Web-First Prototype Recovery

**Decision locked:** 1 January 2027  
**Prototype window:** 2 January–31 January 2027  
**Repository:** `logan9e7/MiniMe-Lab`  
**Working branch:** `prototype/web-first-recovery-2027-01`

## Product decisions

- **Audience:** broad and inclusive audience interested in biology and reproductive health.
- **Primary platform:** responsive web.
- **Scope:** prototype and improve all existing modules; do not rebuild from scratch.
- **Discipline:** prototype, experiment, test, learn and iterate. A prototype is not a clinical product or production-readiness claim.
- **Design:** preserve the Playful Biology visual language, mascots and accessible, nonjudgmental tone while removing the outdated women-first positioning.
- **Technology:** retain Next.js 15 / React 19 static export, FastAPI modular monolith and existing data-source adapters unless an evidence-backed audit requires change. Avoid new infrastructure and paid AI dependencies.

## Audience and safety boundary

General biology education should be accessible to a broad audience with age-appropriate explanations. Personal reproductive-health tracking, pregnancy records and sensitive-data features remain restricted to adults (18+) until child-safety, consent, privacy and applicable legal requirements have been reviewed. Do not collect a child's reproductive-health information.

The product is educational, not a clinician, diagnostic service, contraception method, fertility guarantee or substitute for medical care. Clearly distinguish illustrative models, population statistics and validated clinical guidance. Every medical claim requires a named source and editorial review.

## Existing implementation to preserve

- Web frontend: `frontend/` — Next.js 15, React 19, static export.
- API: `backend/` — FastAPI modular monolith.
- Data and schema: `supabase/` — optional account/cloud data; verify before use.
- Existing web routes: Home, Labs, Science, Period Diary, Pregnancy, Safe Sex, Health Library, Companion, Privacy and Editorial.
- Existing capabilities: period diary and encrypted export, pregnancy tracker, health topics, safe-sex education, genetics/twins labs, science discovery and companion retrieval.
- Existing automated tests and GitHub Actions workflows.
- Existing Playful Biology tokens and mascot concepts.

## Recovery findings at kickoff

- Main HEAD: `2e2c6ea53a2a6af4efdc83454d13957f6bdfefd8` (19 Nov 2026).
- Branch `main` is retained unchanged; work occurs on the branch named above.
- Latest scheduled production smoke run #74 (31 Dec 2026) failed because the homepage assertion expected `How do families begin?` and `Virtual adoption journey`. Current homepage component `LandingHero` instead renders `Big questions.`, `Tiny beginnings.` and `Explore the fun labs`. The labs-page CI assertions separately cover the family-discovery content.
- In the 31 Dec run, privacy, editorial and all six API checks passed; homepage text assertion failed.
- Current privacy and diary copy disclose that browser-local web diary storage is not encrypted. The companion page contains a contradictory privacy sentence; reconcile it with actual implementation before expanding sensitive-data use.
- Existing design-system document says women-first / 18+ and describes a different mobile navigation. This document supersedes those audience/platform statements; tokens and accessibility principles remain reusable.

## 30-day work plan

### Days 1–3: repository recovery
- [ ] Correct the production homepage smoke assertion.
- [ ] Run CI on this branch via a draft PR; record build, unit-test and export results.
- [ ] Verify live production smoke checks after a deployment of the corrected script.
- [ ] Reconcile root README, route map, product docs and current implementation.
- [ ] Audit browser storage, network requests, API payloads, privacy policy and data deletion.
- [ ] Verify source registry, clinical claims and content age boundaries.

### Days 4–8: web UX prototype
- [ ] Audit all routes on desktop and mobile widths.
- [ ] Define shared responsive navigation and page hierarchy.
- [ ] Establish shared components, typography, tokens, loading/empty/error states.
- [ ] Test keyboard access, reduced motion, contrast and screen-reader labels.
- [ ] Prototype all existing modules in the current web shell.

### Days 9–15: personal tools
- [ ] Review period diary validation, local storage, backup/restore and calculations.
- [ ] Review pregnancy tracker storage, date calculations and safety copy.
- [ ] Ensure personal data is not sent to analytics or companion retrieval.
- [ ] Verify clear-data and export flows.
- [ ] Document limitations of unencrypted browser storage; do not claim encryption.

### Days 16–21: science and learning
- [ ] Review Genetics, Twins, Science, Labs and Health Library content.
- [ ] Add/verify provenance, source dates and uncertainty statements.
- [ ] Keep population statistics separate from personal probabilities.
- [ ] Verify companion retrieves sources and abstains when evidence is insufficient.
- [ ] Improve lesson interactions and learning progress without medical inference.

### Days 22–26: integration and QA
- [ ] Test every route and primary interaction.
- [ ] Test responsive layouts, keyboard, touch and reduced motion.
- [ ] Test backend failure, provider timeout and empty states.
- [ ] Run dependency, security, privacy and accessibility checks.
- [ ] Test backup/restore and data deletion.

### Days 27–30: prototype demonstration
- [ ] Produce a clean web build and release candidate.
- [ ] Conduct moderated testing with 15–20 consenting adults.
- [ ] Record task completion, confusion, trust, return intent and defects.
- [ ] Publish evidence report and prioritized next backlog.
- [ ] Decide whether to continue, narrow or stop features based on feedback.

## First release gates

- CI build, type checks and tests pass on the release commit.
- Every primary route renders without critical console/network errors.
- No sensitive personal diary data is sent to the API unintentionally.
- Privacy copy matches actual storage and network behavior.
- No unresolved critical/high security or data-loss defect.
- Medical/science content is source-backed and clearly educational.
- Responsive and accessibility smoke tests pass.
- No merge to `main` or production deployment without review.

## Working agreements

1. Keep `main` unchanged until a reviewed PR is ready.
2. Product work must specify user, problem, expected behavior and acceptance criteria.
3. Engineering work must include tests and a reproducible verification note.
4. Do not add a feature solely because it is technically interesting.
5. Every session updates: last commit, files changed, tests run, results, defects and next three tasks.
6. Prototype scope can evolve from evidence, but scope changes must be written down.

## Session 1 tasks

- [x] Create isolated recovery branch.
- [x] Create central GitHub tracking issue.
- [x] Identify and correct stale homepage smoke assertion in recovery branch.
- [ ] Run CI on draft PR and inspect failures.
- [ ] Reconcile design system and README with locked web-first direction.
- [ ] Start privacy/storage consistency audit.

# French Learning Knowledge Hub — Planning Document

**Project type:** Personal knowledge-management website and portfolio project  
**Audience:** Primarily the owner/author; optionally public visitors who want to explore curated French-learning material  
**Primary outcome:** A fast, accessible website for storing, connecting, finding, and reviewing French-learning knowledge, while demonstrating applied computer-science skills in a real, maintainable product.

## 1. Product vision

Build a personal “second brain” for learning French. The site will turn scattered notes, grammar explanations, vocabulary, links, examples, and practice records into a structured learning system.

It should have two connected experiences:

1. **Private workspace** — authenticated area for creating and organizing notes, tracking study activity, and managing content.
2. **Public portfolio** — selected polished notes and an engineering case study that show product thinking, full-stack development, database design, testing, accessibility, and deployment practice.

The first release should favor a reliable notes-and-search system over a large collection of learning features. Spaced-repetition flashcards, offline support, and AI-assisted features can be added after the core is solid.

## 2. Goals and non-goals

### Goals

- Capture French-learning notes quickly from any modern device.
- Organize content by type, CEFR level, topic, tags, and cross-links.
- Search notes by title, body, examples, vocabulary, and tags.
- Present selected content publicly with a professional, readable design.
- Make the project demonstrably secure, responsive, accessible, tested, and deployable.
- Produce portfolio evidence: architecture notes, database diagram, screenshots, test reports, and a short technical case study.

### Non-goals for version 1

- Replacing a full language-learning platform such as a live tutoring service.
- Building a social network or multi-author publishing system.
- Building an AI chatbot before the note model, permissions, and search are dependable.
- Supporting every language. The data model can remain extensible, but French is the product focus.

## 3. Users and core scenarios

| User | Need | Example task |
|---|---|---|
| Owner (editor) | Save knowledge with low friction | Create a grammar note for the passé composé and tag it `A2`, `grammar`, and `past tense`. |
| Owner (reviewer) | Revisit and connect knowledge | Search for *depuis*, open related notes, and add a usage example. |
| Portfolio visitor | Assess engineering ability | Read an accessible public note and view the architecture/case-study page. |
| Learner visitor (optional) | Read curated material | Browse public vocabulary, grammar, and resource pages without an account. |

## 4. Information architecture

### Public routes

- `/` — value proposition, featured knowledge, current learning focus, and project highlights.
- `/library` — filterable list of public notes.
- `/library/[slug]` — public knowledge page with related notes.
- `/about` — author and learning approach.
- `/case-study` — problem, design choices, architecture, trade-offs, testing, and results.

### Private routes

- `/dashboard` — recent edits, study streak, and quick capture.
- `/notes` — searchable, filterable management view.
- `/notes/new` and `/notes/[id]/edit` — note editor.
- `/vocabulary` — vocabulary list and examples.
- `/review` — future flashcard / spaced-repetition queue.
- `/settings` — account and visibility preferences.

### Content types

- **Grammar note:** rule, structure, examples, common mistakes, linked topics.
- **Vocabulary entry:** word/phrase, translation, part of speech, gender, pronunciation, example sentences, tags.
- **Culture/resource note:** source link, summary, personal annotation, difficulty, and relevance.
- **Study log:** date, minutes, activity, reflection, and optional linked note.

## 5. Recommended technology stack

### Application layer

| Concern | Choice | Why it fits this project |
|---|---|---|
| Web framework | **Next.js with React and TypeScript** | Supports server-rendered public content, interactive editor/dashboard views, routing, and server-side logic in one project. Its App Router is the current React-oriented routing model. |
| Styling and UI | **Tailwind CSS** plus a small reusable component set | Enables a responsive design system without a large custom CSS surface. Build components such as `NoteCard`, `Tag`, `SearchBar`, and form fields rather than relying on a generic template. |
| Forms and validation | **React Hook Form + Zod** | Provides efficient forms and shared, type-safe validation on client and server boundaries. |
| Rich text / Markdown | **Markdown first; MDX or a block editor later** | Markdown is portable, versionable, and simple for initial note capture. Store raw content and render it safely. Upgrade only if the authoring workflow truly needs it. |
| Data fetching/state | **Server Components for reads; TanStack Query only where client caching is needed** | Keeps most data loading simple and limits client state complexity. |
| Charts | **Recharts** (later) | Useful for displaying study minutes, tag distribution, and review progress in the private dashboard. |

### Backend and data layer

| Concern | Choice | Why it fits this project |
|---|---|---|
| Managed backend | **Supabase** | Supplies PostgreSQL, authentication, file storage, and server-side functions in a cohesive stack. It exposes a real PostgreSQL database rather than hiding data behind a proprietary abstraction. |
| Database | **PostgreSQL** | Relational content—notes, tags, vocabulary, links, and users—benefits from foreign keys, transactions, indexes, and full-text search. These are valuable, portfolio-relevant database concepts. |
| Database access | **Supabase JavaScript client** with typed database definitions | Works naturally with Supabase Auth and Row Level Security; generated types prevent many schema/data mismatches. |
| Authentication | **Supabase Auth** | Use email magic link or Google OAuth for the owner. Keep public content readable without login. |
| Authorization | **PostgreSQL Row Level Security (RLS)** | Make every private row owner-scoped. Public notes require an explicit `is_public` policy, rather than trusting only hidden UI controls. |
| File storage | **Supabase Storage** | Store optional note images, PDFs, or audio clips separately from relational data, with restrictive object-level policies. |
| Server-only operations | **Next.js Server Actions / Route Handlers; Supabase Edge Functions only when needed** | Use Next.js for normal mutations. Use an Edge Function for webhooks, scheduled processing, or a future AI integration; do not expose privileged keys to the browser. |

### Quality, operations, and portfolio tooling

| Concern | Choice | Why it fits this project |
|---|---|---|
| Unit/component tests | **Vitest + React Testing Library** | Fast feedback for validation, utilities, and important UI behavior. |
| End-to-end tests | **Playwright** | Tests real user journeys: sign-in, create/edit a note, search, visibility controls, and public rendering. |
| Linting/formatting | **ESLint + Prettier** | Enforces consistent, readable code and catches common problems automatically. |
| Accessibility checks | **axe-core with Playwright** and manual keyboard testing | Makes accessibility a measurable requirement, not only a design intention. |
| CI | **GitHub Actions** | Runs formatting, type checking, tests, and production build on each pull request. |
| Hosting | **Vercel** | Straightforward Next.js deployment with preview deployments for pull requests. |
| Monitoring | **Vercel Analytics / Speed Insights**; **Sentry** if error tracking becomes useful | Measures real performance and captures production failures without adding complexity to the MVP. |
| Source control | **GitHub** | Stores code, documents decisions, tracks tasks through Issues, and supports a public portfolio link. |

## 6. Architecture

```mermaid
flowchart LR
  U["Visitor or owner"] --> W["Next.js application on Vercel"]
  W --> P["Public pages: server-rendered notes"]
  W --> D["Private dashboard and editor"]
  D --> A["Supabase Auth"]
  W --> API["Server Actions / Route Handlers"]
  API --> DB["Supabase PostgreSQL"]
  API --> ST["Supabase Storage"]
  DB --> RLS["Row Level Security policies"]
  CI["GitHub Actions"] --> T["Lint, types, tests, build"]
  T --> W
```

### Key design decisions

- Render public library pages on the server for fast initial loading and search-engine discoverability.
- Keep private note mutations behind authenticated server endpoints. Validate input before writes.
- Apply RLS in the database even if server code performs authorization. This is defense in depth.
- Keep the domain model separate from UI components: database types → repository/service functions → validated actions → components.
- Use feature flags or an `enabled_features` configuration for experimental features such as AI, avoiding unfinished controls in the public experience.

## 7. Initial data model

The schema below is normalized enough for a useful relational project without becoming over-engineered.

| Table | Important fields | Purpose |
|---|---|---|
| `profiles` | `id`, `display_name`, `role`, `created_at` | Extends the authenticated user. In v1, only the owner has editor permissions. |
| `notes` | `id`, `owner_id`, `title`, `slug`, `content_markdown`, `summary`, `note_type`, `cefr_level`, `is_public`, `created_at`, `updated_at` | Core knowledge unit. |
| `tags` | `id`, `name`, `slug`, `description` | Reusable labels such as `subjunctive`, `travel`, or `A2`. |
| `note_tags` | `note_id`, `tag_id` | Many-to-many relationship between notes and tags. |
| `note_links` | `source_note_id`, `target_note_id`, `relation_type` | Explicit knowledge graph links such as `prerequisite`, `example-of`, and `related`. |
| `vocabulary_entries` | `id`, `note_id`, `term`, `translation`, `part_of_speech`, `gender`, `ipa`, `example_fr`, `example_en` | Structured information that is awkward to query from prose alone. |
| `resources` | `id`, `owner_id`, `title`, `url`, `resource_type`, `language_level`, `summary`, `is_public` | External learning resources with annotations. |
| `study_sessions` | `id`, `owner_id`, `started_at`, `duration_minutes`, `activity_type`, `reflection`, `note_id` | Raw data for learning analytics. |
| `flashcards` (phase 2) | `id`, `owner_id`, `front`, `back`, `due_at`, `interval_days`, `ease_factor` | Supports spaced repetition after note capture is stable. |

### Important constraints and indexes

- `notes.slug` is unique for public URLs.
- `note_tags` and `note_links` use composite unique constraints to prevent duplicate edges.
- Foreign keys use deliberate delete behavior: deleting a note should remove its tag/link joins but not silently delete unrelated tags.
- Index `notes(owner_id, updated_at DESC)` for the dashboard.
- Add PostgreSQL full-text search index over `title`, `summary`, and `content_markdown`; use a separate search vector or generated column.
- Add indexes for `is_public`, `note_type`, and `cefr_level` if library filtering becomes a measured bottleneck.

## 8. Security and privacy plan

- Enable RLS on every application table. Default policy: an authenticated user can only read/write rows where `owner_id = auth.uid()`.
- Allow anonymous reads only for records explicitly marked public and only for fields intended for publication.
- Keep service-role/API secrets in hosted environment variables; never put them in browser bundles or the Git repository.
- Validate all form input with a shared Zod schema; encode or sanitize rendered Markdown to prevent cross-site scripting.
- Rate-limit sign-in and public mutation endpoints. Add CAPTCHA only if abuse is observed.
- Use HTTPS-only production hosting, secure cookie defaults, and least-privilege storage policies.
- Add a privacy page before inviting public users. Store only the personal information required for authentication and operation.
- Back up/export the database and keep a documented recovery procedure, especially because the notes are valuable personal knowledge.

## 9. Accessibility and experience requirements

- Meet WCAG 2.2 AA intent: semantic headings, sufficient contrast, visible focus, keyboard-operable controls, descriptive labels, and accessible error messages.
- Support mobile screens first; note capture and reading should work comfortably at small widths.
- Do not use color alone for status, difficulty, or tags.
- Respect `prefers-reduced-motion`; keep animations subtle and optional.
- Make search filters usable by keyboard and communicate result changes to assistive technology.
- Use French language markup (`lang="fr"`) around French examples so screen readers can pronounce them appropriately.
- Optimize public pages for low bandwidth: responsive images, font optimization, and minimal client-side JavaScript.

## 10. Development roadmap

### Phase 0 — Definition and design (3–5 days)

- Write user stories and acceptance criteria for note creation, note discovery, and public viewing.
- Sketch low-fidelity mobile and desktop wireframes.
- Define visual identity: type scale, color palette, spacing, and components.
- Create the GitHub repository, issue board, README, license choice, and contribution/development notes.

**Deliverable:** brief product requirements document, wireframes, prioritized backlog, and initial architecture decision record (ADR).

### Phase 1 — Foundation (1 week)

- Scaffold the Next.js TypeScript project.
- Configure Tailwind, linting, formatting, strict TypeScript, environment-variable validation, and a basic CI workflow.
- Create Supabase project, migrations, seed data, generated types, and RLS policies.
- Implement a public home page and responsive application shell.

**Portfolio evidence:** repeatable local setup, database migration history, clean project structure, successful CI build.

### Phase 2 — Core knowledge management MVP (2 weeks)

- Implement owner authentication.
- Build create, read, update, and delete flows for Markdown notes.
- Add taxonomy: note type, level, tags, visibility, and related-note links.
- Build private note list with sort, filters, and full-text search.
- Build public library and public note detail pages.
- Add server and client validation, authorization tests, empty states, and error handling.

**MVP acceptance test:** the owner can sign in, create a private grammar note with tags and examples, find it by search, choose to publish it, and see the safe public version on a shareable URL.

### Phase 3 — Quality and portfolio polish (1 week)

- Add vocabulary entries and resource annotations.
- Write unit/component/end-to-end tests for the most valuable flows.
- Run automated accessibility scans and manual keyboard/screen-reader checks.
- Add loading, error, and not-found views; test mobile layouts.
- Improve metadata, Open Graph images, sitemap, and performance.
- Create the public case study and architecture diagram.

**Portfolio evidence:** test screenshots/report, Lighthouse baseline, before/after improvement note, accessible components, and architecture explanation.

### Phase 4 — Learning analytics and review (optional, 1–2 weeks)

- Add study session logging and dashboard charts.
- Add flashcards from vocabulary entries.
- Implement a basic SM-2-style scheduling algorithm, documenting its trade-offs.
- Add reminders only after consent, time-zone handling, and data ownership are designed.

### Phase 5 — Advanced enhancements (optional)

- PWA manifest and offline reading cache for saved public/private content.
- Audio pronunciation clips with appropriate licensing and storage controls.
- AI-assisted draft tags or summaries through a server-only integration with clear user disclosure and review before saving.
- Import/export Markdown and CSV, so the knowledge base remains portable.

## 11. Testing strategy

| Level | What to test | Example |
|---|---|---|
| Unit | Pure business logic and validation | Slug generation, search query parsing, CEFR validation, flashcard interval calculation. |
| Component | User interactions and accessible rendering | Tag picker exposes labels; note form displays a helpful validation error. |
| Integration | Data access and security boundaries | Anonymous user cannot retrieve a private note; owner can update only their own note. |
| End-to-end | Critical journeys in a real browser | Log in → create note → tag → search → publish → open public URL. |
| Manual | Experience details automation misses | Keyboard-only navigation, screen-reader language changes, mobile capture flow. |

CI must block merges if formatting, type checking, unit tests, end-to-end smoke tests, or production build fail. Start with a small, high-value test suite and grow it when bugs are found.

## 12. Portfolio framing: applied computer-science skills

The portfolio should make the engineering visible, not merely show screenshots. Map each implementation to an explicit skill:

| Skill area | Demonstrated through this project |
|---|---|
| Data structures and modeling | Relational schema, many-to-many tags, graph-like note links, normalization choices, constraints, and indexes. |
| Databases and query optimization | PostgreSQL full-text search, query plans for frequent searches, migrations, indexing trade-offs, backups. |
| Algorithms | Relevance ranking/search improvements; optional spaced-repetition scheduler with complexity and behavior documented. |
| Software engineering | Modular architecture, reusable components, typed boundaries, code review checklist, issue tracking, and documentation. |
| Security | Authentication, RLS authorization, least-privilege secrets, input validation, XSS prevention, and threat-model summary. |
| Web systems | SSR/CSR boundaries, caching choices, APIs, deployment, environment configuration, and performance measurements. |
| Human-computer interaction | User stories, usability feedback, responsive design, meaningful empty states, and accessibility testing. |
| Quality assurance | Unit/integration/e2e testing pyramid, CI pipeline, regression tests following bugs. |
| Data visualization | Optional study-time and vocabulary-progress charts that answer a real learner question. |

### Case-study outline

1. Problem: scattered learning material made review and retrieval difficult.
2. Constraints: solo developer, personal data, limited budget, mobile use, portfolio-quality standards.
3. Solution: explain the architecture and why PostgreSQL/RLS were selected.
4. Technical challenge: for example, secure public/private visibility or full-text search.
5. Evidence: tests, accessibility checks, performance measurements, and screenshots.
6. Trade-offs: Markdown vs rich text, managed backend vs custom API, current scope vs deferred features.
7. Reflection: what changed after using the product for several weeks.

## 13. Success measures

Set a baseline after initial use, then review monthly.

- **Capture:** create a new note in under two minutes on mobile.
- **Retrieval:** find a known note through search or filters within 30 seconds.
- **Quality:** all critical user journeys pass in CI; no known path exposes private notes to anonymous users.
- **Accessibility:** no serious automated accessibility violations on core pages; keyboard-only completion of create/search/read flow.
- **Performance:** public library and note pages meet defined Core Web Vitals targets on a representative mobile connection.
- **Learning value:** log at least two study sessions per week and publish a small, curated set of notes that demonstrate ongoing use.
- **Portfolio value:** a visitor can understand the product, architecture, and technical decisions in under five minutes.

## 14. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Scope grows into a language-learning platform | Maintain an MVP backlog; defer flashcards, AI, and offline sync until core note workflows are used. |
| Private content becomes public accidentally | RLS-first schema, explicit `is_public` state, e2e authorization test, preview before publishing. |
| Rich-text editor consumes too much time | Start with Markdown and a safe preview; adopt a block editor only after clear user need. |
| Search feels poor as content grows | Begin with PostgreSQL full-text search; measure queries and add ranking/indexes before considering an external search service. |
| Portfolio looks like a generic CRUD app | Publish the decisions, constraints, tests, data model, and evidence—not only the interface. |
| Personal knowledge is locked into one provider | Support Markdown/CSV export and retain migration files/schema documentation. |

## 15. Definition of done for the first public release

- A deployed public site has a polished landing page, library, at least 8–12 curated public notes, and a case-study page.
- The owner can authenticate and manage private and public notes securely.
- Notes support Markdown content, tags, CEFR level, type, related notes, and search.
- The database schema is versioned via migrations and protected with tested RLS policies.
- The project has a README with local setup, architecture overview, environment-variable list, and deployment instructions.
- CI runs linting, formatting, type checking, tests, and production build.
- Core flows are responsive and keyboard-accessible.
- The live site has metadata, sitemap, error handling, and a basic privacy statement.

## 16. Reference documentation

- [Next.js App Router documentation](https://nextjs.org/docs/app) — routing and full-stack React application structure.
- [Supabase database overview](https://supabase.com/docs/guides/database/overview) and [Auth architecture](https://supabase.com/docs/guides/auth/architecture) — PostgreSQL, authentication, and authorization foundations.
- [Supabase Edge Functions](https://supabase.com/docs/guides/functions) — suitable for future server-only integrations and webhooks.
- [MDN PWA reference](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Reference) — later offline and installable-app enhancements.

## Recommended starting scope

Begin with **Next.js + TypeScript + Tailwind CSS + Supabase (PostgreSQL/Auth/Storage) + Vercel + GitHub Actions + Vitest/Playwright**. This combination is practical for a solo portfolio project, demonstrates valuable computer-science skills, and leaves a clear path for deeper work in search, data modeling, security, testing, and learning algorithms.

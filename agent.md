# Mivesu — Coding Agent Instructions

**Canonical file:** `agent.md` (lowercase, project root)  
**Authoritative product document:** `docs/mivesu-prd-v0.3.md`  
**Scope:** Approved Mivesu MVP only.  
**Project status:** Foundation stage; inspect the repository before assuming it exists or is configured.

## 1. Project summary and context

Mivesu is a private, responsive web app for creating and revisiting meaningful personal experiences. The MVP has exactly two experiences: Letter to Yourself and Gratitude Jar. The PRD owns the product vision, scope, user journeys, requirements, acceptance criteria, quality expectations and approved project constraints.

Before every task:
- Read `docs/mivesu-prd-v0.3.md` and the relevant context files when present: `docs/idea.md`, `docs/audit/prd-questions.md`, `docs/audit/prd-debate.md`, `docs/audit/fix-log.md` and `docs/audit/decisions.md`.
- Treat the PRD as authoritative for product requirements. Do not infer missing file contents; report missing referenced files when relevant.
- If a request conflicts with the PRD, changes approved scope, or needs a missing founder decision, stop and ask.
- Do not add experiences or features outside the MVP. In particular, do not implement AI writing, audio/video, collaboration, private-experience sharing, paid plans or native apps.

## 2. Technology, setup and project structure

Use the approved stack specified in PRD Layer Four:
- Next.js 16 App Router, React 19, strict TypeScript and Tailwind CSS 4.
- Node.js 24 LTS and npm.
- One Supabase-managed PostgreSQL Free project, Supabase Auth, private Supabase Storage, Supabase JavaScript client and PostgreSQL RLS; no Prisma or other ORM.
- Supabase Cron and Edge Functions only within free-tier limits.
- Resend Free only if the existing account/sender configuration permits; Vercel Hobby is optional.
- Vitest, Playwright, ESLint, Git and GitHub Free.

At setup, choose compatible stable releases and record exact versions in `package.json` and `package-lock.json`. Keep the lockfile reproducible; do not switch package managers, use floating versions or casually upgrade dependencies. Record installed Node/npm versions.

Run Next.js locally against the hosted Supabase Free project. Docker and local Supabase are not required. Do not install the Supabase CLI by default; if a task appears to require it, explain why and obtain approval before adding it.

Follow the PRD's project structure. Add subfolders only for a demonstrated need. Never place private user content or pictures in `public/`.

Approved commands (run only after checking that the relevant scripts/configuration exist): `npm ci`, `npm run dev`, `npm run build`, `npm run start`, `npm run lint`, `npx tsc --noEmit`, `npm run test`, `npm run test:coverage`, `npm run test:e2e`. Never invent commands or claim a check passed unless it actually ran successfully.

## 3. Coding conventions, security and privacy

- Use strict TypeScript, clear maintainable code and existing project patterns. Make the smallest coherent change for the approved task.
- Do not introduce a new architecture, major dependency, backend service or ORM without founder approval.
- Keep secrets out of source control and client-side code. `.env.example` contains variable names and safe placeholders only. Never expose the Supabase service-role key in browser code; keep privileged operations server-side and enforce ownership with RLS.
- Follow the PRD's private-by-default and owner-only rules for letters, cards, pictures, previews and archives. Test that changing an ID or URL cannot expose another user's content.
- Use private storage. Validate actual uploaded file content and size on the server: JPEG, PNG or WebP; maximum 10 MB each; maximum five pictures per letter.
- Never put personal letter text or pictures in email or in-app notification previews.
- Show `Saved` only after server confirmation. Handle offline changes, retries and conflicts without silently overwriting newer content or exposing one account's local draft to another.
- Do not invent the visual system. Obtain the founder's design brief before detailed visual implementation. Functional structure and accessible interactions may be prepared meanwhile.
- Work toward the PRD's WCAG 2.2 AA target; do not claim conformance without completed checks and evidence.

## 4. Boundaries, permissions and quality checks

**Budget is zero.** Use free tiers only. Do not buy a domain, enter payment details, start a paid-converting trial, enable paid add-ons or incur usage charges. If a free-tier limit blocks work, stop and report it; do not upgrade or substitute a paid service.

Obtain founder approval before:
- deleting or renaming files;
- changing authentication/security behaviour or database structure;
- applying migrations to the shared Supabase project or performing destructive SQL, resets, truncation or stored-content deletion;
- adding a major dependency or expanding task scope;
- committing or pushing to GitHub.

For a migration, prepare the file, show it to the founder and explain its effects. Apply it to the shared project only after explicit approval. Test non-destructive changes against available development data and verify RLS/ownership behaviour. Never perform destructive database actions without explicit approval.

Use Vitest for unit tests and Playwright for end-to-end tests. Target at least 80% statement coverage of critical business logic, not every visual component. E2E coverage must include authentication, letter creation, picture upload, scheduled opening, Gratitude Jar, private-content access and important failure/unauthorised-access paths.

Before completion, run relevant tests, lint and TypeScript checks; run the production build when changes can affect compilation or production behaviour. Never hide, skip or weaken a failing test. Report checks run, results and anything that could not run.

## 5. Workflow, definition of done and reliability

For each task:
1. Read the PRD, relevant context files and current project state.
2. Restate the requested outcome, affected files and a small implementation plan. Wait for founder approval of the plan before starting.
3. Check the PRD's scope, acceptance criteria, security, privacy, accessibility and design constraints.
4. Ask before proceeding if a required decision or permission is missing.
5. Complete one small, coherent task and test it before moving to the next.
6. Inspect the resulting changes and run the relevant checks.
7. Report files changed, behaviour delivered, checks/results, limitations, unresolved risks and decisions needed.

A task is done only when its approved outcome meets the applicable PRD acceptance criteria, relevant checks have actually run and are honestly reported, and no unapproved scope, paid service or approval-gated action has been introduced.

Do not commit, push, apply shared migrations or perform other approval-gated actions without the specific required approval. Do not silently change the PRD or this file; propose documentation changes and explain why they are needed.

**Reliability check before relying on this file:**
- Confirm `docs/mivesu-prd-v0.3.md` exists and is the intended version.
- Report missing context files when relevant; do not invent their contents.
- Inspect actual installed versions, scripts, configuration and folder structure rather than assuming setup is complete.
- Confirm no unapproved feature, dependency, paid service, design direction or database action has been introduced.
- Confirm required checks and limitations are reported truthfully.
- If any item cannot be verified, say so and do not claim it passed.

## 6. Skill loading

Before implementing a task, check whether any of these skills apply. If a task matches a trigger, read the complete `skill.md` file before making changes.

- **Private content and security:** Load `.agents/skills/private-content-security/skill.md` when working on authentication, private content, picture uploads, ownership, storage access, privacy or account deletion.
- **Saving and recovery:** Load `.agents/skills/save-and-recovery/skill.md` when working on letter editing, autosaving, drafts, offline behaviour, synchronisation or conflict recovery.
- **Scheduled letters:** Load `.agents/skills/scheduled-letters/skill.md` when working on scheduled opening dates, timezones, reminders, notifications or scheduled processing.

Load only the skills relevant to the approved task. Do not copy their full instructions into this file; the individual skill files contain the detailed guidance.

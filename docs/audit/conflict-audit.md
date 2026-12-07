# Mivesu — PRD and Agent Instructions Conflict Audit

**Audit date:** 2 December 2026  
**Source documents:** `mivesu-prd-v0.2(8).md` (934 lines) and `AGENTS(5).md` (107 lines).  
**Outputs:** `docs/mivesu-prd-v0.3.md` and root `agent.md`.

## 1. Audit scope and ownership rule

Both uploaded files were read in full. This audit covers their five-layer organisation, product and project requirements, technical choices, security/privacy rules, agent permissions, workflow, context references and reliability checks.

**Ownership rule applied:**
- The PRD owns what Mivesu is, why it exists, who it serves, what is in scope, how user-visible behaviour should work, acceptance criteria, product quality and privacy expectations, and approved project/technical constraints.
- `agent.md` owns how the coding agent reads context, plans and executes approved tasks, handles code/secrets/permissions, tests, reports and stops when uncertain.
- A short operational reminder may remain in `agent.md` where it is needed to implement a PRD requirement safely. The detailed product rule remains in the PRD.

## 2. Complete ownership table

| Topic | PRD location | AGENTS.md location | Correct owner | What is repeated or missing? | Required action |
|---|---|---|---|---|---|
| Product name, summary and vision | Layer 1, §§1.1–1.4 | §1 | PRD | Short product summary repeated | Keep full vision/principles in PRD; keep one-line orientation in agent file |
| Problem statement | Layer 1, §1.2 | Not present | PRD | Not repeated | Retain in PRD |
| Product goals and success measures | Layer 1, §1.3 | Not present | PRD | Missing from agent file is appropriate | Retain in PRD |
| MVP scope and exclusions | Layer 1, §1.5; Layer 3, §§3.1–3.3 | §§1, 1.3 | PRD | Exclusions repeated as guardrail | Keep detailed scope/feature list in PRD; retain concise “MVP only” stop rule in agent file |
| Target users and personas | Layer 2, §§2.1–2.2 | Not present | PRD | Not repeated | Retain in PRD; agent reads it when task needs user context |
| User journeys | Layer 2, §§2.3–2.4 | Not present | PRD | Not repeated | Retain in PRD |
| User flows | Layer 2, §§2.5–2.6 | Not present | PRD | Not repeated | Retain in PRD |
| Device, browser and connectivity expectations | Layer 2, §2.7 | §3 (general accessible implementation) | PRD | Agent has no separate browser matrix | Keep targets in PRD; agent checks relevant compatibility during tasks |
| Feature requirements | Layer 3, §3.3 | Brief implementation reminders in §3 and §4 | PRD | Product detail not duplicated in agent file | Keep all feature descriptions and rules in PRD |
| Done-when/acceptance criteria | Layer 3, §3.3 tables; Layer 4/5 validation | §5 general task completion | PRD | Agent has generic definition of done, not feature criteria | Keep feature-specific acceptance criteria in PRD; agent must verify against them |
| Screen/state inventory | Layer 3, §3.4 | Not present | PRD | Not repeated | Retain in PRD |
| AI behaviour and exclusions | Layer 3, §3.5 | §1 exclusion list | PRD | Short no-AI guardrail repeated | Keep full product rule in PRD; retain no-out-of-scope implementation guardrail |
| Performance | Layer 4, §4.2 | Not explicit | PRD | Agent lacked reminder not to claim target met without evidence | PRD retains metrics; agent follows quality evidence/reporting requirement |
| Security requirements | Layer 4, §4.3 | §3, §4 | PRD for requirements; agent for execution | Similar requirements repeated | Keep outcomes in PRD; agent keeps concise secret handling, server-side privilege, RLS and approval instructions |
| Privacy requirements and retention | Layer 4, §4.4; Layer 3, §3.3 F | §3 | PRD for user-facing policy; agent for safe implementation | Private-by-default and notification rules repeated | Keep full policy and 30-day deletion rule in PRD; keep implementation reminders in agent file |
| Saving, offline and recovery behaviour | Layer 3, §3.3 C; Layer 4, §4.5; Layer 5 edge cases | §3 | PRD for states/acceptance; agent for implementation guardrail | `Saved` and conflict rules repeated | Retain complete state and recovery behaviour in PRD; agent keeps short no-false-save/no-silent-overwrite instruction |
| Picture upload and presentation | Layer 3, §3.3 C; Layer 4, §4.6 | §3 | PRD for user-facing limits and layout behaviour; agent for validation | Formats, size and count repeated | Retain all limits and acceptance criteria in PRD; agent repeats only server-validation/privacy reminder |
| Scheduling and notifications | Layer 3, §3.3 C/F; Layer 4, §4.7; Layer 5 edge cases | §4 testing list | PRD | Agent's E2E test reminder is useful | Keep schedule/timezone/retry behaviour in PRD; retain test coverage reminder in agent file |
| Accessibility | Layer 2, §2.7; Layer 4, §4.8 | §3 | PRD for target; agent for implementation/evidence | WCAG target repeated | Keep WCAG 2.2 AA target and required evidence in PRD; agent retains reminder not to claim conformance without evidence |
| Cost and free-tier limits | Layer 4, §§4.9–4.10.2 | §4 | PRD for approved project constraint; agent for operational stop rule | Zero-budget rule repeated | Keep the full constraint/provider assumptions in PRD; agent keeps actionable no-charge/stop/report rule |
| Technical stack and versions | Layer 4, §§4.10–4.10.1 | §2 | PRD owns approved decision; agent consumes it | Stack repeated almost verbatim | Keep complete rationale/table in PRD; keep concise execution list in agent file as an operational reference |
| Database and authentication | Layer 3, §3.3 A/F; Layer 4, §§4.3, 4.10, 4.10.3 | §§2–4 | PRD for required product capabilities and approved services; agent for secure implementation | Supabase/Auth/RLS repeated | PRD owns selected service and required user behaviour; agent retains RLS/service-role handling |
| Storage and file-upload rules | Layer 3, §3.3 C/F; Layer 4, §§4.3, 4.6 | §§2–3 | PRD for product limits; agent for validation and private storage practices | Repeated formats, size, count and private access | Keep exact user-visible limits in PRD; keep server validation and private-bucket reminder in agent file |
| Design direction | Layer 1, §1.4; Layer 3, §3.3 C; Layer 4, §4.10.8 | §3 | PRD for product character; agent for behaviour when brief is missing | Same “do not invent” rule repeated appropriately | Keep product character and unresolved founder design input in PRD; keep instruction to request brief before detailed visual work in agent file |
| Coding conventions | No dedicated section; implementation quality implied in Layer 4 | §3 | agent.md | No PRD coding style rule | Keep actionable coding practices in agent file; do not create stylistic requirements in PRD |
| Folder structure | Layer 4, §4.10.4 | §2 | PRD owns agreed project structure; agent follows it | Structure referenced in both | Keep canonical structure in PRD; agent refers to it and avoids unnecessary folders |
| Setup/install commands | Layer 4, §§4.10.1, 4.10.5 | §2 | PRD owns approved command set; agent owns safe execution | Commands repeated | Keep canonical commands in PRD; agent checks scripts/configuration before running |
| Testing tools and coverage | Layer 4, §4.10.6 | §4 | PRD owns test policy/targets; agent owns test execution/reporting | Tools and 80% target repeated | Keep target and required journeys in PRD; agent retains run/never-fake/report procedure |
| Database migrations | Layer 4, §4.10.3 | §4 | PRD owns governance decision; agent owns review/apply procedure | Approval requirement repeated | Keep explicit founder-approval constraint in PRD; agent details prepare, show, explain, wait, then apply |
| Git/GitHub permissions | Layer 4, §4.10.7 | §4–5 | PRD owns permission boundary; agent owns operational compliance | No commit/push without approval repeated | Keep declarative governance in PRD; agent requires specific approval and never commits secrets |
| Budget and free-tier restrictions | Layer 4, §§4.9–4.10.2 | §4 | PRD | Repeated | PRD retains detailed free-tier/provider rules; agent retains stop-before-charge instruction |
| Task planning and approval | Layer 4, §4.10.7 (permission boundaries) | §§4–5 | agent.md, subject to PRD governance | PRD did not state plan approval before each task | Keep task plan approval and small-task cadence in agent file |
| Workflow | Layer 4, §§4.10.3, 4.10.7 (agent-directed procedure) | §5 | agent.md | Agent workflow belongs here; PRD had procedural phrasing | Convert PRD to declarative constraints; keep procedure in agent file |
| Definition of done | Feature Done-when tables throughout Layer 3; quality validation Layer 4/5 | §5 | Split: PRD feature acceptance; agent task completion | Different levels, not a contradiction | Preserve both: feature-specific acceptance in PRD; task-level done checklist in agent file |
| Reporting | Validation notes in Layer 4/5 | §2, §4–5 | agent.md | Agent says report missing checks and limitations | Keep reporting format in agent file; PRD retains evidence requirements |
| Context-file references | Layer 4, §4.11 | §1, §5 | PRD owns context inventory; agent owns reading procedure | PRD lists PRD v0.2; agent also points to v0.2; both refer to other audit files | Update PRD pointer to v0.3; agent reads relevant context files and reports missing files |
| Reliability checks | PRD final reliability table | Agent reliability check | Each file checks its own purpose | Similar label but distinct purpose | Keep product/PRD quality check in PRD; agent check verifies files, setup, permissions and truthful reporting |
| Filename/version | Layer 4, §§4.10.4, 4.11 | Header and §2 line 33; §5 reliability | Documentation decision; canonical `agent.md` | Direct contradiction | Use lowercase `agent.md` at root and point to `docs/mivesu-prd-v0.3.md` everywhere |

## 3. Conflicts

### C1 — Canonical agent filename (High)

**PRD evidence**
- PRD §4.10.4, line 627: `` `agent.md` # Coding-agent behaviour and workflow ``
- PRD §4.11, line 693: `` `agent.md` will define coding-agent behaviour and point to this PRD. ``

**Agent evidence**
- Agent §2, line 33: “The PRD names the agent file `agent.md`, while this assignment requests `AGENTS.md`. Keep this file named `AGENTS.md` for now and flag the naming difference for reconciliation at project setup.”

**Why it conflicts:** The project structure and context section specify lowercase `agent.md`, but the agent file instructs the opposite. The uploaded assignment's required filename is lowercase `agent.md`; the claim that the assignment requests `AGENTS.md` is inaccurate.

**Possible consequence:** The agent may create two competing instruction files or fail to load the expected root file.

**Resolution applied:** Canonical filename is lowercase `agent.md` in the project root. The revised PRD and revised agent file use that name consistently.

### C2 — PRD contains agent procedure in a product/project document (Medium)

**PRD evidence**
- PRD §4.10.3, lines 602–605: “The coding agent may prepare migration files for review.” / “Before applying a migration to the shared Supabase project, the agent must show the migration, explain its effect and receive the founder's explicit approval.”
- PRD §4.10.7, lines 667–670: “The agent may inspect the repository and make changes within the approved task.” / “The agent must ask before deleting or renaming files…”

**Agent evidence**
- Agent §4, lines 66–75: “Ask the founder before…” / “For migrations, prepare the file, show it to the founder and explain its effect.”

**Why it conflicts:** The permission decisions themselves agree, but the PRD describes the agent's step-by-step behaviour, duplicating the operational procedure assigned to the agent instructions.

**Possible consequence:** Later edits could update one procedure but not the other, creating inconsistent approval behaviour.

**Resolution applied:** PRD v0.3 retains the approved governance constraints as declarative project rules. `agent.md` owns the procedural steps for requesting approval, preparing and presenting migrations, and reporting.

### C3 — PRD and agent file point to a superseded PRD filename (High)

**PRD evidence**
- PRD §4.11, line 691: `` `docs/mivesu-prd-v0.2.md` — this revised product requirements document. ``

**Agent evidence**
- Agent header, line 4: “Source of truth: `docs/mivesu-prd-v0.2.md`”
- Agent §1, line 11 and reliability check line 101 also name v0.2.

**Why it conflicts:** Once v0.3 is adopted, the old pointer no longer identifies the current authoritative PRD.

**Possible consequence:** An agent may follow stale requirements or treat v0.2 and v0.3 as competing sources.

**Resolution applied:** Both revised files point to `docs/mivesu-prd-v0.3.md`. The v0.2 source remains historical and is not the active source of truth.

## 4. Duplication

### D1 — Product summary and MVP description

- PRD §1.1, lines 18–29: “Mivesu is a digital space where people create, personalise, preserve and revisit meaningful experiences for themselves.” / “The MVP contains exactly two experiences…”
- Agent §1, line 9: “Mivesu is a private, responsive web app for creating, preserving and revisiting meaningful personal experiences. The MVP contains exactly two experiences…”

**Action:** Full vision and product definition remain in the PRD. `agent.md` keeps a short orientation summary only.

### D2 — MVP exclusions

- PRD §1.5, line 83 and §3.1, lines 242–256 enumerate excluded capabilities.
- Agent §1, line 13 repeats AI, audio/video, collaboration, sharing, paid plans and native apps.

**Action:** Full exclusion list remains in PRD. Agent retains a compact no-out-of-scope guardrail because it prevents scope expansion during implementation.

### D3 — Stack and tools

- PRD §4.10, lines 556–576 lists the approved framework, runtime, Supabase, services and testing tools.
- Agent §2, lines 19–25 repeats the same stack.

**Action:** Full approved choice table remains in PRD. Agent retains a short stack checklist so it can act without reinterpreting the stack. It is a controlled operational summary, not a second decision source.

### D4 — Image restrictions

- PRD §3.3 C, line 298 and §4.6, lines 493–503 specify JPEG/PNG/WebP, 10 MB and five pictures.
- Agent §3, line 56 repeats these limits and server-side validation.

**Action:** Exact product limits remain in PRD. Agent retains the short server-side validation instruction and repeats the numeric limits to make implementation enforcement unambiguous.

### D5 — Privacy, ownership and notification content

- PRD §3.3 F, lines 340–345 and §4.4, lines 462–470 define private-by-default content, owner-only access and notification privacy.
- Agent §3, lines 54–57 repeats owner checks, private storage and no private content in previews.

**Action:** Full product policy remains in PRD. Agent retains the implementation controls (RLS, server-side privileged operations, private buckets and safe notification previews).

### D6 — Saving and recovery

- PRD §3.3 C, lines 306–307 and §4.5, lines 479–489 define save states, server confirmation and conflict recovery.
- Agent §3, line 58 repeats `Saved` confirmation and no silent overwrite.

**Action:** Detailed user-facing states and acceptance test remain in PRD. Agent retains the essential implementation safety rule.

### D7 — Accessibility

- PRD §4.8, lines 521–534 defines WCAG 2.2 AA and required checks.
- Agent §3, line 60 says to work toward the target and not claim conformance without evidence.

**Action:** Keep the target and evidence requirements in PRD; retain the concise implementation/reporting reminder in `agent.md`.

### D8 — Free-tier boundary

- PRD §4.9, lines 538–550 and §4.10.2, lines 589–596 set the zero-budget/free-tier boundary.
- Agent §4, line 64 repeats the no-charge rule.

**Action:** PRD owns the complete cost assumptions and provider limits; agent keeps the actionable stop-and-report instruction.

### D9 — Testing policy

- PRD §4.10.6, lines 657–663 sets Vitest, Playwright, 80% critical-logic coverage and required test journeys.
- Agent §4, line 77 repeats the tools and target.

**Action:** PRD owns the detailed test policy; agent retains execution and truthful-reporting instructions.

### D10 — Migration and Git approvals

- PRD §4.10.3, lines 602–606 and §4.10.7, lines 667–670 set founder approval boundaries.
- Agent §4, lines 66–75 and §5, line 95 repeat those controls.

**Action:** PRD retains the governing decision; agent retains the actual approval workflow. This duplication is intentional and safety-critical.

## 5. Gaps and incomplete instructions

1. **No direct conflict-handling priority beyond “stop and ask”.** The source agent file says to stop when instructions conflict, but does not explicitly state that the PRD is authoritative for product requirements and `agent.md` is authoritative for agent procedure. **Fix:** Revised agent file states that ownership rule and says to stop when a request conflicts with the PRD or needs a missing decision.
2. **No task-plan approval step in the source PRD.** The founder-approved instruction to approve a plan before each task is not clearly expressed in the source agent file's numbered workflow. It says “Restate the requested outcome” but does not explicitly wait for plan approval. **Fix:** Revised `agent.md` requires a small plan and founder approval before work begins.
3. **Supabase CLI approval appears only in the agent file.** Source agent §2, line 29 says not to install the CLI by default and to obtain approval if required. The PRD does not make a CLI a required dependency or name it as an approved tool. This is not a contradiction, but it is an additional operational restriction. **Fix:** Retain it as a conservative agent-level dependency/permission rule; do not add the CLI to the stack.
4. **Context file list may include files not yet present.** PRD §4.11 lists `docs/idea.md`, `prd-questions.md`, `prd-debate.md` and `fix-log.md`; source agent §1 points to the same files. Their current existence is not established by these two attachments. **Fix:** Agent checks relevant files when present and reports missing files rather than inventing contents. No missing content is reconstructed.
5. **Founder design brief is intentionally outstanding.** PRD §5.5 says visual palette, typography, illustration style, component aesthetic and UI references have not been supplied. Source agent §3 correctly prohibits inventing the visual system. **Fix:** Retain this as a founder-supplied design dependency; no design choices were invented.
6. **Provider and legal verification remain release dependencies.** PRD §§4.4, 4.10.2, 4.10.9 and 5.2 identify provider quotas, email configuration, deletion/backup retention and legal requirements to verify. **Fix:** Preserve these as verification tasks; do not claim they are resolved by documentation harmonisation.
7. **Exact dependency versions cannot be predetermined in the documents.** PRD §4.10.1 requires compatible stable releases and a committed lockfile. **Fix:** Preserve the rule to resolve and record actual versions at setup rather than inventing version pins in advance.

## 6. Bloat and wording improvements

- The source `AGENTS.md` is 107 lines, already under the 150-line limit. Its main bloat is not excessive length but duplicated product detail and repeated permission language.
- The source PRD is intentionally detailed (934 lines) because it contains journeys, feature acceptance criteria, screen/state inventory, privacy, technical constraints, risks and edge cases. It should not be shortened to match the agent file.
- PRD §4.10.3 and §4.10.7 contained agent-directed procedural wording. These have been rewritten as declarative governance constraints; agent steps now live in `agent.md`.
- The agent's one-line naming discrepancy note was inaccurate and has been removed.
- The agent's product summary and exclusions have been shortened to orientation and guardrails; detailed definitions remain in the PRD.
- The approved stack is still listed in both files, but `agent.md` presents it as a concise execution checklist and explicitly defers to the PRD for authoritative details.
- The source agent file uses repeated “ask before”/“explicit approval” language in §§4–5. The revised version consolidates the list and retains explicit migration and Git controls where the procedure matters.

## 7. Filename and reference consistency

**Canonical filename: `agent.md` (lowercase), in the project root.**

Evidence:
- PRD §4.10.4, line 627 lists `agent.md`.
- PRD §4.11, line 693 says `agent.md` defines agent behaviour.
- Source `AGENTS.md` §2, line 33 claims the assignment asks for `AGENTS.md`; that claim conflicts with the assignment's lowercase `agent.md` requirement.

**Canonical PRD path:** `docs/mivesu-prd-v0.3.md`.

The revised PRD context-file list and revised agent header, task-reading instruction and reliability check use that path. The v0.2 document is the historical source used for this audit, not the active product specification.

## 8. Risk-ranked issue and fix table

| ID | Risk | Issue | Evidence from documents | Recommended fix | File affected |
|---|---|---|---|---|---|
| R1 | High | Wrong agent filename instruction can create competing instruction files | PRD §4.10.4/§4.11 says `agent.md`; AGENT §2 line 33 says keep `AGENTS.md` | Adopt lowercase root `agent.md`; remove false assignment claim | `agent.md`, PRD |
| R2 | High | Stale v0.2 source-of-truth pointers after adopting v0.3 | Agent header/§1/reliability check point to `docs/mivesu-prd-v0.2.md`; PRD §4.11 lists v0.2 | Update all active pointers to `docs/mivesu-prd-v0.3.md` | `agent.md`, PRD |
| R3 | High | Operational approval procedure is duplicated between documents | PRD §§4.10.3/4.10.7 and Agent §§4–5 | Keep governance decision in PRD; procedural handling in agent file | PRD, `agent.md` |
| R4 | High | Privacy, file access and server-side validation need operational enforcement | PRD §§4.3–4.6; Agent §3 | Keep product outcomes in PRD and explicit RLS/private storage/server validation checks in agent file | `agent.md` |
| R5 | Medium | Plan approval before each task is not explicit in the source workflow | Agent §5, lines 85–90 | Require plan playback and founder approval before starting each task | `agent.md` |
| R6 | Medium | Supabase CLI restriction is not listed in approved stack | Agent §2, line 29; PRD §4.10 | Keep CLI out of default stack; require approval before adding it | `agent.md` |
| R7 | Medium | Missing context files could be treated as available | PRD §4.11 and Agent §1 | Check relevant files when present; report missing references, never infer contents | `agent.md` |
| R8 | Medium | Provider/legal/release verification could be mistaken for completed decisions | PRD §§4.4, 4.10.2, 4.10.9, 5.2 | Keep these clearly labelled as verification dependencies, not new founder decisions | PRD, `agent.md` |
| R9 | Low | PRD contains step-by-step agent wording | PRD §§4.10.3 and 4.10.7 | Rewrite as declarative project governance; keep agent procedure in `agent.md` | PRD |
| R10 | Low | Stack, limits, privacy and testing are repeated at different detail levels | PRD §§3–4; Agent §§2–4 | Retain detailed requirements in PRD and only short operational reminders in `agent.md` | Both |
| R11 | Low | Source agent file includes inaccurate filename reconciliation note | Agent §2, line 33 | Remove it and use the single canonical filename | `agent.md` |

## 9. Final consistency check

| Check | Result | Evidence / note |
|---|---|---|
| PRD and agent file agree on approved stack | Pass | Same approved stack retained; no technology substitutions |
| PRD owns product requirements | Pass | Five PRD layers and feature acceptance criteria retained |
| Agent file owns agent behaviour | Pass | Planning, permissions, coding, tests and reporting are in `agent.md` |
| No unresolved contradiction between revised files | Pass | Filename, PRD version, stack and governance boundaries aligned |
| Repetition limited to useful reminders | Pass | Agent keeps concise security, privacy, budget and test reminders |
| Important PRD requirements respected by agent file | Pass | Agent points to PRD and names critical implementation safeguards |
| No unapproved product requirement added | Pass | No new user-facing feature or scope added |
| PRD path/version references correct | Pass | `docs/mivesu-prd-v0.3.md` |
| Canonical agent filename consistent | Pass | Root `agent.md` |
| Agent file under 150 lines | Pass | 86 lines |
| PRD retains five layers and acceptance criteria | Pass | Existing five layers and feature tables retained |
| Approved founder decisions preserved | Pass | Stack, zero budget, MVP, approval gates and testing target retained |
| No paid service/dependency/scope expansion | Pass | No new service or feature introduced |

### Items still requiring verification or founder input

- The founder's visual design brief is still required before detailed visual-system implementation.
- Actual Supabase, Resend and Vercel free-tier quotas and capabilities must be checked in the founder's accounts.
- Email delivery must not be represented as live unless sender/account configuration is confirmed.
- Account deletion, backup/provider retention and applicable legal wording must be verified before public release.
- Representative device/network evidence, privacy testing, accessibility checks and performance results remain release validation work.
- Exact package versions are to be recorded at setup in the lockfile; they are not invented in this audit.

## 10. Final audit verdict

**Verdict: Harmonised for documentation handoff, subject to the verification items above.**

The principal direct contradiction—the agent filename—has been resolved in favour of lowercase root `agent.md`, consistent with the PRD structure and assignment requirement. Active references now point to `docs/mivesu-prd-v0.3.md`. The PRD retains product vision, scope, journeys, feature behaviour, acceptance criteria, privacy/security expectations, quality targets, risks and approved technical constraints. The agent file owns the operational workflow, permissions, coding practices, testing and reporting.

No application code was written, no dependencies were installed, no database was changed and no commit or push was performed.

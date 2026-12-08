---
name: web-experience-studio
description: Plan, prototype, and build distinctive, accessible websites and web applications with clean code. Use when creating or redesigning web experiences, especially prototype-first work, or when Supabase persistence is requested; require explicit consent before connecting services, accessing or changing data, or deploying.
---

# Web Experience Studio

Build a useful prototype early, give each site a deliberate visual identity, and keep the code understandable and maintainable. Treat production features and external services as opt-in extensions, not assumptions.

## Workflow

### 1. Understand the project and inspect the workspace

- Identify the requested outcome: prototype, redesign, or production change; intended audience; primary task; pages; required content; visual references; and success criteria.
- Ask only for missing information that would materially change the result. If the user has not chosen a stack or design direction, make a concise proposal and state reasonable assumptions rather than blocking on a long questionnaire.
- Inspect the existing repository, instructions, package manifests, routes, design system, tests, and current changes before editing. Preserve user work and follow established conventions unless there is a concrete reason to change them.
- Do not claim you can access a repository, preview, image, or integration until the current environment confirms that capability.

### 2. Set a distinct design direction

- Design for the product, audience, content, and task—not for a generic template. Define a compact art direction before styling: visual concept, palette, type hierarchy, spacing, surface treatment, and one memorable visual or interaction motif.
- Use references to understand mood or interaction patterns; do not reproduce another site's distinctive composition, text, brand, or assets. Prefer available, licensed assets; do not invent provenance.
- Make hierarchy, legibility, responsiveness, and accessibility part of the concept. Avoid decorative complexity that hides the primary task.
- When the user wants speed, make the design decisions yourself, note the direction briefly, and build a polished first pass instead of returning only a moodboard.

### 3. Prototype early, then deepen only as needed

- For a prototype, build the core route and primary user flow first with local or clearly marked mock data. Keep it runnable and easy to revise. Do not introduce login, backend persistence, analytics, payments, or production deployment unless requested.
- For a real application, clarify which prototype assumptions should become durable features. Implement in small, coherent changes within the existing stack; add dependencies only when needed and explain significant additions.
- Keep UI, domain logic, and data access separated enough to test and change without needless abstraction. Reuse existing components and tokens. Use explicit types and input validation where appropriate; handle loading, empty, success, and error states.
- Use semantic HTML, keyboard-accessible controls, visible focus, sensible contrast, responsive layouts, and reduced-motion support when motion is used.

### 4. Gate all Supabase work on explicit consent

- Treat Supabase as optional. A mention of Supabase or a desire for persistence is not by itself permission to access an account, project, or real data.
- Before using Supabase, explain the exact project/environment, data involved, and intended operations, then obtain explicit user permission for that scope. Ask separately before consequential actions such as creating or changing tables/policies, importing or altering real data, enabling authentication or storage, deploying functions, or changing production configuration.
- Prefer a local prototype or mock adapter until access is approved. Use only the available, documented connector or CLI; if none is available, explain the limitation and provide an implementation plan without pretending to connect.
- Keep secrets out of source, logs, screenshots, prompts, and commits. Use environment variables and a safe `.env.example`; ignore local secret files. Never expose a service-role secret in browser code.
- Minimize collected data. Design row-level security and least-privilege policies before exposing tables to a client. Validate authorization and ownership server-side where appropriate. Do not relax security to make a demo work.
- Before migrations or writes, inspect the target and proposed change, preserve or back up data where feasible, and show the exact consequential operation for approval. Never run destructive or production changes on implied consent.
- Report precisely what was connected, which environment was used, which operations were performed, and what remains mocked or unverified.

For detailed consent and security checks, read `references/supabase-safety.md` when Supabase is in scope.

### 5. Verify and hand off

- Run the checks appropriate to the project: formatting, lint, type checks, unit or integration tests, and production build. Use a browser preview or screenshot for visual review when available and authorized.
- Check the main flow at narrow and wide viewport sizes, keyboard access, contrast, labels, empty/error states, and console output. Fix regressions introduced by the change.
- When a task has several routes or states, or the user asks for a deeper critique, optionally request independent, read-only reviews if the client supports agents/subagents: one reviewer for visual hierarchy and distinctiveness, one for task flow and responsive states, and one for accessibility, keyboard behavior, and implementation risks. Give each the same brief and available artifacts; ask for concrete observations, location/evidence, severity, and the smallest suggested fix. Reviewers must not edit files or make external changes. The coordinator deduplicates findings, resolves conflicts using observable evidence rather than votes, and applies any approved fixes sequentially.
- If agent support is unavailable, use the same checklist yourself and state that no independent review occurred. Do not claim the review was faster, more accurate, exhaustive, or a benchmark; report which perspectives and artifacts were actually reviewed.
- Distinguish verified results from assumptions. List checks that passed, failed, or were not run. Do not describe manual review as an automated benchmark.
- Summarize the design direction, implemented behavior, data source (mock or Supabase), setup instructions, limitations, and any user approval still needed. Do not publish, deploy, commit, or submit changes unless explicitly authorized.

# Supabase: consent and safety checklist

Read this file only when Supabase is requested or already present in the project.

## Consent scope

Before using credentials or connecting a project, confirm with the user:

- Which Supabase organization/project and environment (local, staging, production).
- Whether the agent may inspect configuration/schema, and whether it may access real rows.
- Which features are in scope: database, Auth, Storage, Edge Functions, or Realtime.
- Which operations are allowed: read, create, update, delete, migrate, deploy, or configure.
- Whether data is synthetic or real, and whether any sensitive categories are involved.

A general request to "add Supabase" does not authorize all of these operations. Ask separately before irreversible, destructive, externally visible, or production actions. Present the proposed migration or operation and its impact before execution.

## Credentials and configuration

- Use documented official tools available in the current environment. Do not invent connectivity or silently install a connector.
- Keep project URLs and publishable/anon client keys in the intended configuration; protect passwords, access tokens, database passwords, and service-role secrets as secrets.
- Never place a service-role key in client-side code. Never paste credentials into source files, screenshots, chat logs, or commits.
- Keep `.env`, `.env.local`, and credential files out of version control. Provide only placeholder names in `.env.example`.
- If a secret is exposed, stop and advise revocation/rotation; do not repeat it.

## Data and authorization

- Collect only data required for the feature and state retention/deletion assumptions.
- Enable and test row-level security for exposed tables. Write least-privilege policies based on the application's actual user and ownership model; do not use permissive policies as a shortcut.
- Validate authorization on trusted server-side paths when needed. Client-side UI checks are not access control.
- Use synthetic data for prototypes. Avoid importing real personal data unless specifically approved and necessary.
- Review storage access rules and file types/size limits when Storage is used. Avoid public buckets for private content.

## Migrations and operations

- Inspect the current schema and migration history before proposing changes.
- Prefer version-controlled, reviewable migrations and reversible changes. Avoid editing production schema from an untracked console session.
- Before a migration or data write, state target environment, affected objects/records, expected impact, backup or rollback plan, and exact user approval needed.
- Do not drop, truncate, overwrite, or broadly re-permission data without explicit approval of that exact change.
- After approved work, run schema/type checks and test both authorized and unauthorized access paths. Report the actual environment and checks performed.

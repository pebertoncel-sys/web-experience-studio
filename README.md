# Web Experience Studio

An open-source Claude Code skill for prototype-first website and web-app work. It helps an agent shape a distinct visual direction, build accessible responsive experiences, keep code maintainable, and verify the result. Supabase is optional and requires explicit user approval before account access or consequential operations.

This is an independent community project, not an official product or endorsement of Anthropic or Supabase.

## What it does

- Starts with the core page and user flow so prototypes become runnable quickly.
- Encourages a visual concept tailored to the product rather than a generic template.
- Applies maintainable implementation practices and basic accessibility checks.
- Keeps persistence mocked/local until the user authorizes Supabase access and specifies the scope.
- Requires honest reporting of tests, limitations, and anything still mocked.

## Install in Claude Code

Copy the `web-experience-studio/` directory into your project at `.claude/skills/web-experience-studio/`, or into the Claude Code personal skills directory at `~/.claude/skills/web-experience-studio/`. Keep `SKILL.md` and its `references/` directory together. Then invoke `/web-experience-studio` or ask Claude Code to use the skill for a website task.

Claude Code supports the Agent Skills format, but local invocation has not been tested as part of this repository's manual review. Other agents may require different installation steps or may not automatically discover skills; do not assume cross-agent compatibility without testing.

## Safety boundary

The skill does not connect to Supabase by default. It directs the agent to request explicit, scoped consent before accessing an account/project or handling real data, and to ask again before migrations, writes, production configuration, or deployments. It does not replace security review or project-specific authorization policies.

## Evaluation

[`tests/evaluation-cases.md`](tests/evaluation-cases.md) contains manual scenarios and expected behaviors. They are test plans, not results or an automated benchmark.

## License

This project is released under the MIT License. See [`LICENSE`](LICENSE).

## Status

Early-stage project. The skill has been drafted and structurally validated; its workflows have not yet been evaluated in real projects or tested for native discovery across Claude Code versions.

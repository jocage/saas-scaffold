# Contributing to saas-scaffold

Thanks for your interest in contributing! This is an AI agent skill — a set of markdown
instructions that help coding agents scaffold SaaS projects. Contributions that make the
generated code better, add new stack options, or fix bugs are welcome.

## How it works

This is not a traditional code generator. It's a set of markdown files that AI coding
agents (Claude Code, Cursor, etc.) read and follow as instructions.

- `SKILL.md` — the main entry point the agent reads first (~250 lines)
- `references/` — detailed patterns the agent loads based on user's config choices

When a user says "create a new SaaS app", the agent:
1. Reads `SKILL.md` for the config questions and workflow
2. Loads the relevant reference files based on answers
3. Generates actual code files following those patterns

## What to contribute

### Adding a new stack option

For example, adding a new billing provider, auth strategy, or database driver:

1. Add a row to the relevant config table in `SKILL.md` (e.g., section 1.5 for billing)
2. Create or update the corresponding reference file (e.g., `references/core/billing-patterns.md`)
3. Add the package to the version lookup table in Step 2
4. Update `references/core/readme-template.md` with any new env vars or setup steps
5. If there's an official agent skill for the provider, add it to `references/providers/provider-skills.md`

### Updating versions

The version snapshots in `SKILL.md` Step 2 are approximate. The skill tells the agent
to search npm for actual latest versions before generating, so these don't need to be
exact — but keeping them roughly current helps the agent start from a reasonable baseline.

### Improving generated code patterns

The reference files in `references/` contain the exact code patterns the agent will
generate. To improve them:

1. Find the relevant file (e.g., `references/api/api-trpc.md`)
2. Update the code examples
3. Make sure the code is complete and copy-pasteable — agents follow these literally
4. Test that the pattern actually works with the current library versions

### Adding optional extras

New extras (section 1.13) like analytics, monitoring, or other integrations:

1. Add a row to the extras table in `SKILL.md`
2. Create a reference file in the appropriate subdirectory
3. Include package names, config, and a minimal working example

## Guidelines

### Keep reference files focused

Each reference file should cover one concern. Don't put tRPC setup in the billing file.
The agent loads files selectively — splitting things up saves tokens.

### Token awareness

The agent has limited context. Keep files concise:
- `SKILL.md` should stay under 300 lines (~2.5K tokens)
- Individual reference files should stay under 200 lines (~1.5K tokens)
- Use code examples, not prose explanations

### Code examples must work

The agent copies these patterns almost verbatim. Every code block should:
- Import everything it needs
- Use the correct library API (check the latest docs)
- Follow the project conventions (double quotes, no trailing commas, `import type`)

### Use `{{placeholders}}` for dynamic values

Templates use `{{project-name}}`, `{{AppName}}`, `{{pm}}`, etc. These get replaced
by the agent with actual values from the user's config.

## Development workflow

1. Fork and clone the repo
2. Make your changes
3. Test by installing the skill locally and asking an agent to scaffold a project:
   ```bash
   npx skills add ./saas-scaffold
   ```
4. Verify the generated project runs:
   ```bash
   cd generated-project
   pnpm install
   pnpm dev
   ```
5. Open a PR with a description of what changed and why

## Reporting issues

If a generated project has a bug, please include:
- Your config choices (which options you selected)
- The agent you used (Claude Code, Cursor, etc.)
- The error message or unexpected behavior
- The relevant generated file(s)

## Code of Conduct

Be kind. This is a collaborative project. Treat everyone with respect.

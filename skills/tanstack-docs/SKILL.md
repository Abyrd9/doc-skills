---
name: tanstack-docs
description: TanStack guidance for any TanStack library, ecosystem add-on, or app scaffolding work. Load first-party skills shipped with the installed package through TanStack Intent first, then use TanStack CLI JSON docs search for gaps; do not configure the removed `@tanstack/cli mcp` server.
---

# TanStack Docs

Use first-party skills shipped with the installed package as the default source for TanStack work. Use TanStack CLI docs search for exact APIs or packages that do not ship a matching skill.

## Workflow

1. Inspect installed `@tanstack/*` packages and run `bunx @tanstack/intent@latest list --json`.
2. If the installed package ships a matching skill and project policy permits it, load it with `bunx @tanstack/intent@latest load <package>#<skill>` before proposing code.
3. For app scaffolding, adding add-ons, choosing integrations, querying docs or metadata, or maintaining custom add-ons and templates, load the matching first-party skill shipped in the active `@tanstack/cli` package before using the command table below. When no project exists yet, read the same skill from the official TanStack CLI repository at the CLI version being used.
4. If no matching package skill exists or an exact API claim remains, choose the matching TanStack CLI JSON command below.
5. Provide TanStack-native patterns and commands first.
6. Completion: guidance is grounded in the matching first-party skill and any needed CLI JSON output, or the answer states why neither could be loaded and keeps the recommendation provisional.

## Detect TanStack context

Treat these as triggers:

- User mentions `tanstack`, `react-query`, `@tanstack/*`, or any named TanStack library.
- The task asks for route/data-loading/state-table patterns that likely map to TanStack libraries.
- The task asks for scaffolding or add-ons in TanStack projects.

## Intent and CLI behavior

- For TanStack AI package selection or setup, use the official [`tanstack-ai` discovery skill](https://github.com/TanStack/ai/tree/main/skills/tanstack-ai). For migration from another SDK or a TanStack AI 0.x upgrade, use [`tanstack-ai-migration`](https://github.com/TanStack/ai/tree/main/skills/tanstack-ai-migration). Follow their [handoff to version-matched package skills](https://tanstack.com/ai/latest/docs/getting-started/agent-skills) for API work.
- Intent scans static skill files without importing package code. Respect `package.json#intent.skills` and `intent.exclude`; do not widen the allowlist without the user's approval.
- Prefer package-local skills because they version with the installed library.
- Use `bunx @tanstack/intent@latest list --json` for discovery and `bunx @tanstack/intent@latest load <package>#<skill>` for the selected skill.

- [`@tanstack/cli` task skills](https://github.com/TanStack/cli/tree/main/packages/cli/skills) cover creating apps, adding add-ons, choosing integrations, querying docs and metadata, and maintaining custom add-ons or templates. Load only the task that matches; keep this general workflow for library API questions.

- Do not add or rely on MCP client config that runs `@tanstack/cli mcp`; the TanStack CLI MCP server has been removed.
- Use `bunx @tanstack/cli ... --json` commands to list libraries, search docs, fetch docs pages, inspect add-ons, and query ecosystem metadata.
- Use add-on discovery commands when users ask for project setup or starter options.
- If CLI output is ambiguous, present the best match and call out uncertainty.

## Command mapping

| Need | Command |
|---|---|
| List add-ons | `bunx @tanstack/cli create --list-add-ons --framework React --json` |
| Inspect an add-on | `bunx @tanstack/cli create --addon-details <add-on> --framework React --json` |
| Create an app | `bunx @tanstack/cli create <app-name> --framework React --add-ons <add-ons>` |
| List libraries | `bunx @tanstack/cli libraries --json` |
| Fetch docs page | `bunx @tanstack/cli doc <library> <path> --docs-version <version> --json` when a published archive matches the installed version; omit `--docs-version` for latest |
| Search docs | `bunx @tanstack/cli search-docs "<query>" --library <library> --framework react --json` |
| Query ecosystem | `bunx @tanstack/cli ecosystem --category <category> --json` |

## Output rules

- Recommend current TanStack APIs and version-appropriate patterns.
- Avoid generic React advice when a TanStack-native approach exists.
- Include concrete commands and code-level direction when setup or migration is requested.

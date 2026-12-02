# Andrew Byrd's Documentation Skills

Agent skills that consult current official documentation before answering questions or changing code. They are designed to reduce stale framework and API advice.

For code planning and review skills, see [Abyrd9/skills](https://github.com/Abyrd9/skills).

## Install

```sh
npx skills add Abyrd9/doc-skills
```

Install one skill with `--skill`:

```sh
npx skills add Abyrd9/doc-skills --skill react-docs
```

## Runtime and Platform Skills

- **`bun-docs`** — Looks up current Bun runtime, package manager, test runner, and API documentation.
- **`capacitor-docs`** — Routes app and plugin work to the matching Capacitor major, including the v8 archive and v9 upgrade guides.
- **`electron-docs`** — Covers Electron architecture, secure IPC, packaging, signing, updates, and distribution.
- **`react-native-docs`** — Uses version-matched React Native documentation for core APIs, styles, accessibility, testing, and upgrades.
- **`rust-docs`** — Routes language, standard library, Cargo, compiler, unsafe-code, and crate questions to version-matched official Rust docs.

## Library and Framework Skills

- **`drizzle-docs`** — Covers Drizzle ORM schemas, queries, migrations, dialects, relations, and transactions.
- **`effect-docs`** — Uses installed Effect package guidance and current official docs for exact APIs and versions.
- **`lexical-docs`** — Covers Lexical editors, React bindings, commands, nodes, transforms, selection, and serialization.
- **`lucia-docs`** — Uses Lucia's current session guide and Auth Book, with official archives for old Lucia versions.
- **`react-docs`** — Looks up current React guidance for components, Hooks, state, Effects, Suspense, Server Components, and the React Compiler.
- **`rune-docs`** — Uses revision-matched docs and examples for Anomaly's Rune UI framework, including how to pin and update dependencies.
- **`tanstack-docs`** — Finds current docs and routes TanStack AI and CLI tasks to first-party skills.

## First-party replacements

- Expo and EAS work should use [Expo's official `expo-overview` router, task skills, and documentation tools](https://github.com/expo/skills).
- OpenAI Realtime work is covered by Codex's bundled `openai-docs` skill.
- Effect setup and v3-to-v4 migrations use [Effect's official skills](https://github.com/Effect-TS/skills); general API work remains in `effect-docs`.
- XState work should use [Stately's official `xstate-v5` skill](https://github.com/statelyai/skills/tree/main/skills/xstate-v5).
- LangChain and LangGraph work should use [LangChain's official skills and live documentation plugins](https://github.com/langchain-ai/langchain-plugins).
- Pierre code-rendering work should use the official [`diffs`](https://github.com/pierrecomputer/pierre/tree/main/skills/diffs) and [`highlights`](https://github.com/pierrecomputer/pierre/tree/main/skills/highlights) skills.

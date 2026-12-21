# UsAI

Deterministic CLI for reusable AI-assisted development workflows.

`usai` works with portable markdown/yaml/json assets: prompt templates, optional question schemas, rulesets and future agent export adapters. The CLI does not call AI models.

## Current Status

`usai` is pre-release. The current implementation includes the repository baseline, `usai init`, and `usai prompt` (Simple and Structured Mode templates; Extended Mode is planned for a later V1 subphase).

Available commands:

```bash
usai init
usai prompt <template>
```

Planned V1 commands:

```bash
usai rules sources list
usai rules list
usai rules search <query>
usai rules install <rule-name> --size <nano|mini|full> --target <target>
usai rules update
```

## Installation

The package is not published yet. For local development:

```bash
node --version # requires Node.js 22.12+, Node.js 24 LTS recommended
pnpm install
pnpm build
node dist/cli/index.js --help
```

## Quick Start

Initialize UsAI files in a project:

```bash
node dist/cli/index.js init
```

This creates project-local configuration, prompt template folders, the `docs/ai-workflows` workflow area, ruleset folders, ADR folder, `docs/devs/README.md` and root `AGENTS.md`.

Generate a prompt from a template:

```bash
node dist/cli/index.js prompt application-usecase --answers answers.yaml --no-interactive --output final.md
```

## Documentation

- [User Guide](docs/user-guide/README.md)
- [Installation](docs/user-guide/installation.md)
- [Quick Start](docs/user-guide/quick-start.md)
- [Commands](docs/user-guide/commands/README.md)
- [Prompt Command](docs/user-guide/commands/prompt.md)
- [Prompt Templates](docs/user-guide/prompt-templates.md)
- [Project Layout](docs/user-guide/project-layout.md)
- [Versioning Policy](docs/release/versioning.md)
- [Changelog](CHANGELOG.md)

## Development

```bash
pnpm install
pnpm build
pnpm lint
pnpm format
pnpm test
```

## License

[MIT](LICENSE)

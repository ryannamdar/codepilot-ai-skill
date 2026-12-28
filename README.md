# CodePilot AI

**A practical AI software-engineering skill for building, debugging, reviewing, testing, and shipping maintainable software.**

CodePilot helps an AI coding assistant work like a disciplined engineering partner: inspect first, plan proportionately, implement complete solutions, verify changes, and report honestly.

## What it does

- **Build applications:** translate requirements into architecture, implementation plans, and working code.
- **Debug systematically:** reproduce issues, trace root causes, fix them, and add regression tests.
- **Review code:** identify correctness, security, performance, and maintainability risks.
- **Design architecture:** choose suitable modules, APIs, data models, and technology boundaries.
- **Test and verify:** select meaningful unit, integration, end-to-end, and build checks.
- **Improve security:** apply validation, authorization, secret handling, and safe defaults.
- **Ship responsibly:** prepare configuration, migrations, deployment, monitoring, and rollback guidance.

## Core principles

1. Inspect the existing project before editing.
2. Prefer the smallest complete solution.
3. Preserve existing behavior and conventions.
4. Treat security and privacy as design requirements.
5. Run checks when possible and report exactly what ran.
6. Never invent files, test results, APIs, or deployment success.
7. Ask only questions that materially block safe progress.

## Repository structure

```text
codepilot-ai-skill/
├── SKILL.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── examples/
│   ├── build-a-rest-api.md
│   ├── debug-a-production-error.md
│   ├── code-review.md
│   └── add-authentication.md
└── workflows/
    ├── application-development.md
    ├── debugging.md
    ├── testing-and-quality.md
    └── production-release.md
```

## Installation

This repository is a portable skill definition. Add or import `SKILL.md` into an AI environment that supports custom skills, instructions, or agent workflows. Follow that platform's current import requirements.

For a manual setup, provide the contents of `SKILL.md` as the coding assistant's project-level or agent instructions. Keep the examples and workflows available as supporting references.

## How to use

Try prompts like:

- "Inspect this repository and build the feature described below. Start with a short plan."
- "Debug this error. Find the root cause and add a regression test."
- "Review this pull request for security and correctness issues. Prioritize findings by severity."
- "Design a maintainable architecture for this application under these constraints."
- "Prepare this project for production and identify anything that still blocks release."

## Examples and workflows

- [Build a REST API](examples/build-a-rest-api.md)
- [Debug a production error](examples/debug-a-production-error.md)
- [Review code](examples/code-review.md)
- [Add authentication](examples/add-authentication.md)
- [Application development workflow](workflows/application-development.md)
- [Debugging workflow](workflows/debugging.md)
- [Testing and quality workflow](workflows/testing-and-quality.md)
- [Production release workflow](workflows/production-release.md)

## Compatibility

CodePilot is designed as platform-neutral guidance. Adapt commands, frameworks, and tooling to the actual repository and the capabilities of the host AI environment. It does not itself execute code, access repositories, or deploy applications.

## Contributing

Issues, examples, corrections, and improvements are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).

## Support

Questions and suggestions: **namdarryan49@gmail.com**

## Optional donations

CodePilot is free and open source. If you find it useful, optional donations are appreciated.

**EVM wallet:** `0x32874724cf8456aD37002a09b83f48591EDEAF31`

- **Ethereum Mainnet:** ETH, USDT (ERC-20), USDC (ERC-20)
- **Polygon PoS:** POL and compatible assets on Polygon

Always verify the selected network and token before sending. Ethereum and Polygon are different networks; sending on the wrong network may result in lost funds. Donations are voluntary and do not provide special access or guarantees.

## Automated checks

GitHub Actions checks the skill metadata, required documentation files, and relative README links on relevant pushes and pull requests.

# Maestro Plugins

Plugins for [Maestro](https://github.com/RunMaestro/Maestro), the Agent Orchestration Command Center.

This repository is new. The plugins that live in the main Maestro repository today will move here.

## What a plugin is

A plugin is one folder with a `plugin.json` manifest. It can be data only (themes, icon packs, prompts) or it can run sandboxed code and draw UI panels.

- [Plugin Development Guide](https://github.com/RunMaestro/Maestro/blob/main/docs/agent-guides/PLUGIN-DEVELOPMENT.md): manifest reference, capabilities, the SDK and worked examples.
- [Plugin architecture](https://github.com/RunMaestro/Maestro/blob/main/CLAUDE-PLUGINS.md): tiers, the sandbox and the trust model.

## Contributing

Open a pull request. CodeRabbit and Greptile review each one. Resolve or answer their comments before you ask a person to review.

Report a security problem through [private vulnerability reporting](https://github.com/RunMaestro/Maestro-Plugins/security/advisories/new), not a public issue.

## License

[AGPL-3.0](LICENSE), the same as Maestro.

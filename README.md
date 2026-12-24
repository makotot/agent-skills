# agent-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

A collection of skills for [Claude Code](https://code.claude.com/docs).

## Skills

| Skill | Description |
| --- | --- |
| [better-code-comments](skills/better-code-comments/SKILL.md) | Improves the readability of code comments touched by the current git diff, without changing code |
| [fit-to-reader](skills/fit-to-reader/SKILL.md) | Reorganizes complex or long output to fit how you read, using less prose and more diagrams, tables, and lists |

## Installation

In Claude Code, add the marketplace and install the plugin:

```
/plugin marketplace add makotot/agent-skills
/plugin install agent-skills@makotot
```

## Usage

Skills are prefixed with the plugin name:

```
/agent-skills:better-code-comments
```

The short form `/better-code-comments` also works unless another command uses that name.

You can also ask in your own words, such as "clean up the comments in my changes".

## Development

Load a local clone for the current session only, without installing it:

```sh
claude --plugin-dir /path/to/agent-skills
```

## License

[MIT](LICENSE)

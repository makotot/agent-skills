# AGENTS.md

This repository is both a Claude Code plugin and its marketplace.

## Adding or changing a skill

- Put each skill in `skills/<name>/SKILL.md`, written in English. Use a specific name: users can invoke it without the plugin prefix.
- In `description`, say what the skill does and when to use it.
- Keep `SKILL.md` concise. State each rule once.
- Add new skills to the table in `README.md`.

## Plugin manifests

- Keep the plugin description identical in `plugin.json` and `marketplace.json`, and do not mention individual skills.
- Leave `version` unset in both manifests. Users then track commits on `main`, so merge only finished work.
- Run `claude plugin validate .` before committing. The missing `version` and icon warnings are expected.

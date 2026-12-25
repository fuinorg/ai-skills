# ai-skills

Shared rules and skills for AI coding agents, used across the [fuinorg](https://github.com/fuinorg) projects.

- **[AGENTS.md](AGENTS.md)** holds the short rules that bind every step.
- **[.agents/skills](.agents/skills)** holds one skill for each kind of work, loaded only when it is needed.

| Skill | What it covers |
|---|---|
| [fuin-bugfixing](.agents/skills/fuin-bugfixing/SKILL.md) | Reproduce, find the cause, fix it small, prove it |
| [fuin-code](.agents/skills/fuin-code/SKILL.md) | Comments, input, downloads, errors, shell scripts |
| [fuin-java](.agents/skills/fuin-java/SKILL.md) | Java, Maven, modules, dependencies, releases |
| [fuin-dart](.agents/skills/fuin-dart/SKILL.md) | Dart, the analyzer, packages, publishing on pub.dev |
| [fuin-flutter](.agents/skills/fuin-flutter/SKILL.md) | Flutter apps, widgets, their tests, desktop builds |
| [fuin-github-actions](.agents/skills/fuin-github-actions/SKILL.md) | Pinned actions, permissions, secrets, failed runs |
| [fuin-testing](.agents/skills/fuin-testing/SKILL.md) | What to test, at which level, and when to trust a test |
| [fuin-commits](.agents/skills/fuin-commits/SKILL.md) | Commits, messages, changelog, rebasing, pushing |
| [fuin-writing](.agents/skills/fuin-writing/SKILL.md) | READMEs, documentation, decisions |
| [fuin-review](.agents/skills/fuin-review/SKILL.md) | The reading before a change is called ready |

## Use it in a project

1. Copy the directories `fuin-*` from `.agents/skills/` into the project's `.agents/skills/`.
2. Put the shared part of `AGENTS.md` into the project's `AGENTS.md`, above the project's own rules under "This project".
   Keep the rules that are already there.
3. For Claude Code, add a `CLAUDE.md` that holds only the line `@AGENTS.md`, and a link to the skills:

   ```bash
   mkdir -p .claude && ln -s ../.agents/skills .claude/skills
   ```

4. If the project's `.gitignore` ignores dot files, add these lines, then check with `git status` that the skills and the
   link show up:

   ```gitignore
   !.agents
   !.claude
   .claude/*
   !.claude/skills
   ```

## License

[Apache License 2.0](LICENSE)

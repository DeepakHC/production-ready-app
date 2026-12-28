# production-ready-app

A Claude skill for building apps that are ready for real users, or auditing apps that already exist.

It treats production readiness as a checklist to consider, not a list of things to install. Items are chosen by stage: from the first commit, before beta, before public launch, and only when evidence calls for it.

## Modes

- **Build**: applies the right items while a new app or major feature is being written.
- **Audit**: inspects an existing app without changing it, ranks what is missing, and waits for approval before fixing anything.

## Install

For Claude Code, copy the skill into your personal skills folder:

```bash
git clone https://github.com/DeepakHC/production-ready-app.git
mkdir -p ~/.claude/skills
cp -r production-ready-app/skills/production-ready-app ~/.claude/skills/
```

To use it in one project only, copy it into that project's `.claude/skills/` folder instead.

## Use

Ask in plain words:

- "Audit this app for production readiness"
- "Build a booking app with login and payments"

## Status

New and not yet tested on a wide range of projects. Issues and suggestions are welcome.

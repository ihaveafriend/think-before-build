# think-before-build

Current version: **v1.0.0** (2026-11-27)

[中文说明](README.md) · [Changelog](CHANGELOG.md) · [Release v1.0.0](https://github.com/ihaveafriend/think-before-build/releases/tag/v1.0.0)

## What it is

A skill file (`SKILL.md`) for AI assistants. The idea is simple: before acting, decide whether the request is a small task or a project.

- **Small tasks** (find an image, look something up, fix a typo): just do them and return the result. Don't ask for confirmation.
- **Projects** (an app, an automation, a tooling decision): ask why first, restate the requirements, and start only after the user agrees.

## The problem it solves

AI assistants often reply "got it" and start working the moment they hear a request. They search and write before the need is clear. The work goes off track, and time is spent redoing it.

This is not a model-intelligence problem. It is a missing rule: think before you build.

## The rules, briefly

1. Classify every request. If unsure, treat it as a project.
2. For a project, ask why it is needed (the real pain), then ask 3–5 questions that most affect the outcome.
3. Restate the need in your own words: the goal, what to do, what not to do, and what "done" looks like.
4. Start only after a clear yes ("yes", "ok", "go"). If the user corrects you, revise and restate.
5. If the plan changes in a big way after work starts (a different method, spending money, touching production), stop and discuss first.
6. Don't: reply "got it, I'll start now" the moment a project is mentioned; start searching or coding before confirmation; or keep asking about small tasks.

See [`SKILL.md`](SKILL.md) for the full recipe (the skill body is in Chinese, the language it was written in).

## How to use it

Either:

1. Put `SKILL.md` from this repo into the skills directory of **Cursor**, **Claude Code**, or any other AI assistant that supports `SKILL.md`.
2. Or paste the body of `SKILL.md` into the assistant's system prompt.

After that, the assistant should do small tasks immediately, and confirm project requirements before starting.

## What's in the repo

| File | What it is |
| --- | --- |
| `SKILL.md` | The skill itself (v1.0) |
| `README.md` | Chinese readme |
| `README.en.md` | English readme |
| `CHANGELOG.md` | Version history |
| `LICENSE` | MIT |

## License

[MIT License](LICENSE)

# Agent Skills

Four reusable skills for coding agents. The Git workflows follow the target repository's branch history, release configuration, and contribution rules. The diagram skill builds on [Archify](https://github.com/tt-a1i/archify).

## Choose a skill

| Skill | When to use it |
| --- | --- |
| [`pr`](pr/SKILL.md) | Commit or push changes, open or update a pull request, inspect reviews and checks, or merge an approved change. |
| [`version-release`](version-release/SKILL.md) | Prepare, publish, resume, or inspect a release from the active development line. |
| [`hotfix`](hotfix/SKILL.md) | Patch a verified production version and carry the fix back to the branches that need it. |
| [`architecture-diagrams`](architecture-diagrams/SKILL.md) | Turn project evidence into feature overviews, architecture diagrams, workflows, and roadmaps. |

## Install

Each top-level skill directory contains a `SKILL.md` entry point. Copy the entire directory into a skills location your agent reads. Keep any `references/` and `agents/` subdirectories alongside `SKILL.md`.

For an agent that reads `.agents/skills/` in a project, run these commands from this repository's root after replacing the example path.

```sh
project=/path/to/your/project
mkdir -p "$project/.agents/skills"
cp -R pr version-release hotfix architecture-diagrams "$project/.agents/skills/"
```

You can copy just the skills you need. Install [Archify](https://github.com/tt-a1i/archify) separately for diagram generation, validation, and export. Remote Git operations require access to the target repository and its hosting service.

## Example prompts

- **Pull request** — “Open a PR for this feature. Check which development line it came from and summarize the tests.”
- **Release** — “Release the next patch on this development line. Verify the published tag and artifacts.”
- **Hotfix** — “Identify the deployed version and prepare a fix for the failed import. Stop before publishing.”
- **Diagram** — “Create a feature overview from the product navigation and user guide. Deliver editable source and a static image for the README.”

## Release behavior

For a standard release, `version-release` checks past release merges and tags to identify the source, production target, and any merge-back branch. It validates locally and avoids pushing a temporary branch just to trigger CI. A release request includes publication and required follow-up. Ask for preparation only to stop before publication.

For an urgent production fix, `hotfix` traces the deployed artifact to its source commit before preparing the patch. This matters when the newest tag belongs to another release line or has yet to reach production.

## License

[Apache License 2.0](LICENSE)

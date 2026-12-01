# Changelog

## 1.0.1

- The plugin now lives in `plugin/`, with the skill in `plugin/skills/sysdesign/`. Installs contain only what the skill runs; examples, docs, tests and CI stay in the repository.
- Personal-skill install changed: clone the repo, then copy `plugin/skills/sysdesign` into `~/.claude/skills/`. The `/plugin` install is unchanged.

## 1.0.0

- Skill packaged as a Claude Code plugin and marketplace.
- System, object and mechanism views; five worked examples.
- Walkthroughs with a labelled token moving along each lit arrow, and a picture of the whole walkthrough under the diagram.
- Architecture boxes with icons and wrapped labels; validation of icons, carry, `expects` and pictures.
- Test harness (`node --test`), CI, and a live examples gallery on GitHub Pages.

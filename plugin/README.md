# sysdesign plugin

The installable part of [sysdesign](https://github.com/sa1dasari/sysdesign): one skill, `skills/sysdesign/`, that turns a system design topic into one self-contained, interactive HTML page and opens it in your browser. You get architecture walkthroughs that light up step by step, changes you can try, live charts, and class and sequence diagrams generated from real code.

**[Try the live examples](https://sa1dasari.github.io/sysdesign/)**, no install needed.

## Install

In Claude Code:

```text
/plugin install sysdesign --marketplace sa1dasari/sysdesign
```

On older Claude Code versions, add the marketplace first, then install:

```text
/plugin marketplace add sa1dasari/sysdesign
/plugin install sysdesign@sysdesign-marketplace
```

Other agents that read `SKILL.md` (Codex, Cursor, Copilot and others), via the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add sa1dasari/sysdesign --skill sysdesign
```

Or by hand as a personal skill (repeat the copy after a `git pull` to update):

```bash
git clone https://github.com/sa1dasari/sysdesign
cp -r sysdesign/plugin/skills/sysdesign ~/.claude/skills/
```

## Requirements

- Claude Code (or another agent that supports `SKILL.md`) on a machine that can run Node. It does not run in a plain chat window.
- Node 20.10 or newer. No packages to install.
- Optional: Chrome or Chromium, used to check the page before it opens (found on `PATH`, or set `CHROME=/path/to/chrome`).

## Usage

Ask about any topic. No flag is needed: Claude picks the views the topic needs.

```text
/sysdesign how does a social media news feed work
/sysdesign design a rate limiter
/sysdesign --lld parking lot
/sysdesign --concept bloom filter
```

A flag only says which view should lead: `--lld` for the object design, `--concept` for an algorithm or protocol. Installed as a plugin, the command may appear as `/sysdesign:sysdesign`.

What you get is one `.html` file with up to three views: a **system view** (diagram, walkthroughs, changes to try, capacity math), an **object view** (class diagram, sequence diagram, state machine) and a **mechanism view** (charts that put the naive approach next to the real one, measured by running a reference implementation). See the [examples](https://github.com/sa1dasari/sysdesign/tree/master/examples) for a news feed, parking lot, consistent hashing, rate limiter and Netflix recommendations.

## What it does on your machine

Everything the skill runs is local: `scripts/` builds the page from a spec Claude writes, checks it in a headless Chrome if one is installed, and opens it with your system's default browser. Nothing is downloaded, no environment variables or credentials are read, and no hooks or servers are added.

## Limits

The simulator is a steady-state model: it shows which tier saturates first and what users would notice, not production numbers. Claude writes each spec, so a page can contain a wrong claim about a real product; the checks catch broken pages and contradicting numbers, not factual errors. Verify sources.

Examples, docs and tests live in the [repository](https://github.com/sa1dasari/sysdesign), outside this folder. MIT licensed.

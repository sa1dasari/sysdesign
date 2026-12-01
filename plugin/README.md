# sysdesign plugin

The installable part of [sysdesign](https://github.com/sa1dasari/sysdesign): one skill, `skills/sysdesign/`, that turns a system design topic into one self-contained HTML page and opens it in your browser.

Everything the skill runs is local: `scripts/` builds the page from a spec Claude writes, checks it in a headless Chrome if one is installed, and opens it with your system's default browser. Nothing is downloaded, no environment variables or credentials are read, and no hooks or servers are added.

Install:

```text
/plugin install sysdesign --marketplace sa1dasari/sysdesign
```

Examples, docs and tests live in the repository, outside this folder.

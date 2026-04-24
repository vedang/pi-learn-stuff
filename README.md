# pi-learn-stuff

<p align="center">
  <img src="images/banner.png" alt="pi-learn-stuff hero banner" width="100%">
</p>

A pi extension that adds a concise lessons block to assistant responses and provides commands for selectively persisting reusable lessons into `AGENTS.md`.

## Install

```bash
# Install globally
pi install git:github.com/vedang/pi-learn-stuff

# Or install for just the current project
pi install -l git:github.com/vedang/pi-learn-stuff
```

## What it provides

- learn-stuff response-mode guidance injected into the system prompt
- parsing helpers for extracting lessons from assistant output
- selective lesson persistence with deduplication into nearby `AGENTS.md` files

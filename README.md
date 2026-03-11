# pi-learn-stuff

A pi extension that adds a concise lessons block to assistant responses and provides commands for selectively persisting reusable lessons into `AGENTS.md`.

## Install

```bash
pi install git:github.com/vedang/pi-learn-stuff
```

## What it provides

- learn-stuff response-mode guidance injected into the system prompt
- parsing helpers for extracting lessons from assistant output
- selective lesson persistence with deduplication into nearby `AGENTS.md` files

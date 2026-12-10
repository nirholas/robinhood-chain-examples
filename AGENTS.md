# AGENTS.md

Operating notes for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Everything here is derived from the files in the tree, so trust it over guesses, and update it when the facts change.

## What this repository is

robinhood-chain-examples is a gallery of runnable examples for Robinhood Chain (an EVM chain on Arbitrum Orbit; mainnet chain ID 4663, testnet 46630, native token ETH). Ten examples are runnable (01 to 08, 12, 14). Examples 09, 10, 11 and 13 are placeholder notes with no code yet.

- Homepage: https://nirholas.github.io/robinhood-chain-examples/
- Source: https://github.com/nirholas/robinhood-chain-examples
- Language: JavaScript (ES modules); example 08 is React
- License: proprietary, all rights reserved (see `LICENSE`). Do not edit it.
- The root `package.json` is private tooling for the docs site. It is not published to npm.

## Repository layout

- `examples/NN-name/`: one standalone project each, with its own `package.json` (engines `^22.20.0 || >=24.5.0`) and `README.md`. Install and run inside the example directory.
- `docs/`: the GitHub Pages site, generated. Do not hand-edit anything under `docs/` except `docs/embed` sources; change the generator or the example README instead.
- `tools/build-docs.mjs`: renders each example README to `docs/examples/NN-name/index.html`, builds the gallery home page (head tags, JSON-LD), `docs/sitemap.xml` and copies `llms.txt` to `docs/llms.txt`.
- `tools/manifest.mjs`: the list of examples (title, concept, difficulty, `needs` for placeholders). Keep it in step with the table in `README.md`.
- `README.md`, `llms.txt`, `llms-full.txt` (the README inlined for LLMs).

## Setup and commands

```bash
npm install            # root: marked and highlight.js, for the docs build only
npm run docs:build     # regenerate docs/ after changing a README, tools/ or an example 07 page
```

Run an example: `cd examples/02-stock-price-sdk && npm install && node index.js AAPL TSLA NVDA`. Examples read the public RPC `https://rpc.mainnet.chain.robinhood.com` and need no API key. Only example 04 (executing a swap) and the Telegram bot (12) take a key or token from the environment. There is no test or lint script.

## Conventions

- `.env` files are gitignored; never commit credentials, and read configuration from environment variables.
- After editing any `README.md` under `examples/` or `tools/`, run `npm run docs:build` and commit the regenerated `docs/` with it.
- Do not add GitHub Actions workflows; Pages is served from `main` `/docs`.
- Commit messages follow Conventional Commits (`type(scope): summary`), matching the existing history.
- Keep `README.md` accurate: if a change alters behaviour, commands or configuration, update the docs in the same commit.
- Do not leave TODO comments, stub functions, placeholder data or commented-out code behind.

## Where to raise things

- Bugs and feature requests: https://github.com/nirholas/robinhood-chain-examples/issues
- Questions and ideas: https://github.com/nirholas/robinhood-chain-examples/discussions
- Security issues: report privately at https://github.com/nirholas/robinhood-chain-examples/security/advisories/new, never in a public issue.

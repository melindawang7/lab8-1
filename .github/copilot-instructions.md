# Copilot instructions for express-demo

Purpose: Quickly orient AI coding agents to this tiny Express demo so they can be immediately productive.

Key points
- Project type: minimal Express app. Primary files: `server.js` and `package.json`.
- Dependency: `express` (version ^5.2.1) is installed in `package.json`.
- Environment: a `.env` file is present at the project root — assume runtime config may live there.

Architecture & important facts
- This is a single-process HTTP server demo (no separate front-end or microservices). The server entry is `server.js`.
- `package.json` currently sets `"type": "commonjs"` but `server.js` begins with an `import` statement (ESM). That mismatch is important: either change `package.json` to `"type": "module"`, rename sources to `.mjs`, or convert `import` to CommonJS `require` before running or editing the code.
- `package.json` points `main` to `index.js` even though `server.js` is present and `index.js` is not in the repo — confirm with the repo owner before renaming or deleting files.

Developer workflows (discoverable)
- Run locally: Node is used. There are no scripts defined to start the app. The most likely commands an engineer will try:
  - `node server.js` (works if code and package.json agree on ESM/CommonJS)
  - `node --experimental-modules server.js` is NOT necessary on modern Node if `type: "module"` is set; prefer changing `package.json` to match source style.
- Tests: none defined (`npm test` is a placeholder). Do not add or assume test frameworks without confirmation.

Project-specific conventions and patterns
- Keep edits minimal and explicit: because this is a tiny demo, agents should avoid broad refactors (no changing project layout, removing `package.json` keys, or adding heavy frameworks) unless asked.
- When adding or changing startup behavior, update `package.json` scripts (e.g., add a `start` script) and mention that change in your PR summary.

Integration points & external dependencies
- Only external dependency discovered: `express`. No DB, external APIs, or build toolchain detected.
- Check `.env` for config keys before adding code that reads process.env. Do not assume specific env variable names; prefer to read/introduce them with reasonable defaults and document them.

Examples for common tasks
- To make server imports and package settings consistent (do this only with user confirmation):
  - Option A (preferred if code uses ESM): change `package.json` to `"type": "module"`, then run `node server.js`.
  - Option B (preferred if you want CommonJS): replace ESM `import express from 'express'` with `const express = require('express')` and keep `type: "commonjs"`.
- To add a convenient start script, add to `package.json` under `scripts`:
  - `"start": "node server.js"`

What to avoid
- Don't add components or heavy dependencies without checking with the maintainer — this repo is a learning/demo project.
- Don't assume tests exist or CI is configured.

Where to look next (files to inspect)
- `server.js` — server entry and where request handlers will live.
- `package.json` — dependency list, `type`, and scripts.
- `.env` — environment configuration.

If anything here is unclear or you'd like me to update the repo to fix the ESM/CommonJS mismatch (or add a `start` script), tell me which change you prefer and I'll make it and run a quick smoke test.

---
name: parity
description: Run one round of the feature-parity loop for Quant Terminal - index the compared projects, pick gaps, build them, record them and confirm. Use when asked to close parity gaps, compare with similar projects, re-index, or add features "the others have".
---

# Parity round

Follow `docs/parity/PROCESS.md`. In short:

1. `npm run parity -- index --update` (needs `data/parity/repos.json`; if it is missing, ask for the project list instead of guessing).
2. `npm run parity -- status` and `npm run parity -- gaps`. Present the top gaps to the user with how many projects offer each, and agree on a batch (default: the most common gaps that need no new data source).
3. Per feature: `npm run parity -- extract <id>`, read `data/parity/work/<id>/PACKET.md`, then build it the codebase's way (pure logic in `core/` with tests, rendering in `web/src/chart/`, theme tokens, CHANGELOG line). Only projects marked "code may be adapted" may be read for code; for the others read their docs only.
4. `npm run parity -- adopt <id> --files <our files>` (add `--ported <project-id>` when code was adapted).
5. `npm run parity -- index --no-fetch`, `npm test`, `npm run typecheck`, and `npm run parity -- check-names`, which must pass.
6. Report: gaps closed, coverage before and after, what is left.

Rules that always hold:
- No names of the compared projects, the reference platform or its products in code, Markdown, comments, UI text or commit messages.
- A scan hit is a lead, not proof: check the code. A miss in our own code means better catalog patterns or an `adopt` entry, not a rebuild.

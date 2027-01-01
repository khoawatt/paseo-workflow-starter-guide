# Paseo Workflow Starter Guide

A small static website that teaches new developers how to start using `paseo-workflow`.

- Built with only HTML, CSS, and vanilla JavaScript. No build step or dependencies are required.
- Files: `index.html`, `styles.css`, and `app.js`.
- Open locally: run `python3 -m http.server 8000`, then visit <http://localhost:8000>.
- Source of truth: https://github.com/khoawatt/paseo-workflow (README, `AGENTS.md`, `docs/SETUP.md`, `docs/CONFIGURATION.md`, `docs/VALIDATION.md`, `docs/TROUBLESHOOTING.md`, `docs/OPENCODE_COMPATIBILITY.md`, and Bootstrap V1 spec).
- The upstream bootstrap is implemented and shipped (`install.sh`, `verify.sh`, `tests/test.sh`, `install-project.sh`). This guide documents that shipped flow but does not itself constitute operational validation.
- Full validation gate: Preflight and smoke tests A–G, the bootstrap regression suite (`bash tests/test.sh`), live idempotency checks, and secret-safety checks must all pass with observable evidence.

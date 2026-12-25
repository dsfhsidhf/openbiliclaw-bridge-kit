# Third-party notices

This repository is an **unofficial** companion guide/kit for
**OpenBiliClaw** — <https://github.com/whiteguo233/OpenBiliClaw>.

OpenBiliClaw is copyright © 2026 OpenBiliClaw Contributors and is distributed
under the **MIT License** (see the verbatim `LICENSE-UPSTREAM` in this repo).

Sources used:

- Public upstream docs and source (read for the architecture breakdown and
  Agent Bridge guide): `docs/architecture-overview.md`, `docs/architecture.md`,
  `docs/modules/*`, `docs/openclaw-quickstart.md`, `docs/agent-integration.md`,
  `docs/technical-debt.md`, `pyproject.toml`, `config.example.toml`.
- Screenshots in `screenshots/` (copied unmodified from the upstream repo, MIT):
  - `01-openbiliclaw-in-10-seconds.png` ← upstream `docs/images/hero-demo.png`
  - `02-recommendation.png` ← upstream `docs/images/screenshot-recommend.png`
  - `03-chat.png` ← upstream `docs/images/screenshot-chat.png`
  - `04-desktop-home.png` ← upstream `docs/images/desktop-home.png`
- The upstream `skills/openbiliclaw-adapter/SKILL.md` is NOT copied here; the
  guide links to it instead.
- The `scripts/obc-bridge` / `scripts/obc-status` launchers in this kit are
  original (MIT, this repo); they call the upstream Python module
  `openbiliclaw.integrations.openclaw.cli` without modifying it.

The local snapshot described here is OpenBiliClaw v0.3.237 (2026-11-12).
Check the upstream repository for the current version and docs.

Upstream license text: see `LICENSE-UPSTREAM`.

# Attribution

## Upstream work

- Project: Anthropic Skills, `slack-gif-creator`
- Upstream author: Anthropic
- Copyright notice: Copyright 2026 Anthropic, PBC.
- Source: https://github.com/anthropics/skills/tree/e4bb5d960d87126ff3b3a8af1a104b7db67560ba/skills/slack-gif-creator
- Repository: https://github.com/anthropics/skills
- Exact commit: `e4bb5d960d87126ff3b3a8af1a104b7db67560ba`
- License: Apache License 2.0. The complete upstream license is preserved in `LICENSE.txt`.

No upstream NOTICE file was present at the specified commit, so no NOTICE file has been added.

## Changes in this Kimi Work port

- Generated the skill-only plugin scaffold with Kimi's official `create_plugin.py` through the workspace's `scaffold_selected.py`, limited to `slack-gif-creator`.
- Replaced the generated `SKILL.md` stub with an adapted version of the upstream GIF workflow for Kimi Work and Kimi Code.
- Kept only the supported `name` and `description` frontmatter fields. The upstream `license` frontmatter field was removed, while the full license remains at the repository root and alongside `SKILL.md` for standalone installations.
- Added local runtime instructions, skill-local attribution and license copies, relative file references, `python3` invocation, output handling, validation guidance, and an explicit prohibition on automatic dependency installation.
- Preserved the Slack sizing guidance, drawing advice, animation techniques, optimization workflow, and utility examples.
- Copied all four files under `core/` and `requirements.txt` from the specified upstream commit without modifying their contents.
- Added this attribution file, `README.md`, the generated plugin manifest, and a complete Simplified Chinese localization.
- No Slack integration, hooks, setup script, installer, credentials, generated artwork, or external service dependency was added.

The bundled upstream Python helpers and requirements file remain under the upstream Apache-2.0 terms. Kimi-specific documentation and packaging changes are identified here as modifications to the upstream distribution.

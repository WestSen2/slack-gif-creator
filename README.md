# Slack GIF Creator

A skill-only Kimi Work plugin for creating polished animated GIFs for Slack. It combines Slack-oriented sizing and optimization guidance with reusable Python helpers for drawing frames, easing motion, assembling GIFs, and validating output.

The skill runs locally. It does not connect to Slack or require Slack credentials.

## Contents

- `skills/slack-gif-creator/SKILL.md`: Kimi Work and Kimi Code workflow
- `skills/slack-gif-creator/core/`: upstream drawing, easing, GIF building, and validation helpers
- `skills/slack-gif-creator/requirements.txt`: upstream Python requirements
- `skills/slack-gif-creator/ATTRIBUTION.md` and `skills/slack-gif-creator/LICENSE.txt`: notices retained in standalone installations
- `locales/zh-CN.json`: Simplified Chinese localization
- `ATTRIBUTION.md`: exact source, commit, and porting changes
- `LICENSE.txt`: complete Apache License 2.0 text

## Requirements

- Python 3.10 or newer
- Pillow 10.0 or newer
- imageio 2.31 or newer
- imageio-ffmpeg 0.4.9 or newer
- NumPy 1.24 or newer

`GIFBuilder` imports Pillow, imageio, and NumPy. Having Pillow alone is enough for some drawing and validation operations, but not for building a GIF through `GIFBuilder`.

## Manual installation for Kimi Code

From this repository root, copy the skill into Kimi Code's user skill directory:

```bash
mkdir -p ~/.kimi-code/skills
cp -R skills/slack-gif-creator ~/.kimi-code/skills/
```

The resulting skill file should be:

```text
~/.kimi-code/skills/slack-gif-creator/SKILL.md
```

Kimi Code also supports `~/.agents/skills/` for portable user skills and `.kimi-code/skills/` or `.agents/skills/` for project skills. Invoke the installed skill manually with `/skill:slack-gif-creator`.

For Kimi Work, use the plugin source as a skill-only plugin through the local plugin workflow. Installation, registration, and publishing are not performed by this repository's files.

## Optional dependency setup

Dependencies are not installed automatically. If the Python environment that runs the skill does not already contain them, the user can install them manually:

```bash
cd ~/.kimi-code/skills/slack-gif-creator
python3 -m pip install -r requirements.txt
```

Use the same Python 3 environment for installation and rendering. If using a virtual environment, activate it before running both the installation command and the skill's `python3` commands. Review your environment's package management policy before installing anything.

Check availability without installing packages:

```bash
python3 -c "import PIL, imageio, numpy"
```

## Usage examples

After installation, ask Kimi naturally:

- "Make a 128 by 128 Slack emoji GIF of a pulsing gold star and keep it under 3 seconds."
- "Animate this uploaded logo with a gentle bounce and save a Slack-friendly GIF."
- "Create a looping reaction GIF with smooth easing, then validate its dimensions and duration."
- "Reduce this GIF's file size while keeping the subject readable."

The agent writes task-specific Pillow code, uses the bundled helpers where useful, runs scripts with `python3`, and returns the generated GIF with validation details.

## Limitations

- No dependencies are installed by the plugin. Missing imageio or NumPy prevents `GIFBuilder` from running even if Pillow is available.
- The plugin creates local files only. It cannot upload GIFs, add workspace emoji, manage Slack settings, or authenticate with Slack.
- Slack recommendations in the upstream skill may not match every current client, workspace policy, or future Slack limit. Test the final file in the intended Slack context.
- `validate_gif()` bases its pass result on dimensions. File size produces advisory output rather than a hard failure.
- Duration and fps validation estimates timing from GIF metadata and may be inaccurate when individual frames have different delays.
- The package includes no premade artwork, animation templates, or reliable cross-platform emoji font rendering. `draw_text()` uses Pillow's default font.
- Complex animation still requires task-specific drawing and timing code; the helpers do not turn a text prompt into artwork by themselves.

## License and attribution

Copyright 2026 Anthropic, PBC. The upstream skill is licensed under Apache License 2.0. See `LICENSE.txt` and `ATTRIBUTION.md` for the full license, exact upstream commit, and concrete changes made for Kimi Work and Kimi Code.

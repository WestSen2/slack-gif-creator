---
name: slack-gif-creator
description: Create animated GIFs optimized for Slack with reusable drawing, easing, composition, and validation tools. Use for custom Slack emoji, reaction GIFs, looping animations, and requests to animate an uploaded image for Slack.
---

# Slack GIF Creator

Create polished animated GIFs locally with Pillow and the bundled Python helpers. This skill works in Kimi Work and Kimi Code without a Slack API connection.

Adapted from Anthropic's Apache-2.0 skill. See `ATTRIBUTION.md` and `LICENSE.txt` in this skill directory. These notices travel with standalone installations.

## Runtime workflow

1. Resolve this skill's directory. All bundled references below are relative to that directory.
2. Check the Python dependencies before rendering:

   ```bash
   python3 -c "import PIL, imageio, numpy"
   ```

3. If anything is missing, do not install packages automatically. Tell the user which import failed and that the dependencies listed in `requirements.txt` must be installed manually in the chosen Python environment before rendering. Ask before changing an environment.
4. Run rendering commands from this skill's directory so imports such as `core.gif_builder` resolve. Invoke every Python script with `python3`. For a standalone script located elsewhere, add this skill directory to Python's module search path rather than copying or editing `core/`.
5. Save the finished GIF in the user's workspace or requested output directory. Do not leave temporary frames or render scripts in the skill package.
6. Validate the result with `core/validators.py`, then report its path, dimensions, frame count, duration, and file size.

## Slack sizing guidance

These are practical recommendations inherited from the upstream skill, not a guarantee of acceptance by every Slack workspace.

| Use | Recommended canvas | Timing and palette |
| --- | --- | --- |
| Custom emoji | 128 x 128 pixels | 10 to 30 fps, 48 to 128 colors, under 3 seconds |
| Message GIF | 480 x 480 pixels | 10 to 30 fps, 48 to 128 colors |

Lower frame rates, fewer colors, shorter durations, and smaller dimensions generally reduce file size.

## Core rendering workflow

Use `GIFBuilder` to assemble RGB frames and write an infinitely looping GIF. This example creates a small pulsing star and validates it:

```bash
python3 - <<'PY'
import math

from core.easing import interpolate
from core.frame_composer import create_gradient_background, draw_star
from core.gif_builder import GIFBuilder
from core.validators import validate_gif

output_path = "output.gif"
builder = GIFBuilder(width=128, height=128, fps=10)

for i in range(12):
    t = i / 11
    pulse = 0.5 - 0.5 * math.cos(t * 2 * math.pi)
    radius = int(interpolate(22, 34, pulse, easing="ease_in_out"))
    frame = create_gradient_background(
        128, 128, top_color=(31, 41, 82), bottom_color=(89, 54, 145)
    )
    draw_star(
        frame,
        center=(64, 64),
        size=radius + 5,
        fill_color=(86, 65, 145),
    )
    draw_star(
        frame,
        center=(64, 64),
        size=radius,
        fill_color=(255, 205, 70),
        outline_color=(255, 244, 188),
        outline_width=2,
    )
    builder.add_frame(frame)

builder.save(
    output_path,
    num_colors=48,
    optimize_for_emoji=True,
    remove_duplicates=True,
)
passes, info = validate_gif(output_path, is_emoji=True, verbose=True)
if not passes:
    raise SystemExit(1)
PY
```

When delivering outside the skill directory, change `output_path` to the requested destination.

## Drawing graphics

### Work with user images

Determine whether the user wants the uploaded image animated directly or used only as visual inspiration. Load local images with Pillow:

```python
from PIL import Image

uploaded = Image.open("input.png")
```

Use the image directly for requests such as "animate this". For requests such as "make something like this", treat it as a reference for composition, palette, or style.

### Draw from scratch

Use Pillow primitives for original artwork:

```python
from PIL import ImageDraw

draw = ImageDraw.Draw(frame)
draw.ellipse([x1, y1, x2, y2], fill=(255, 190, 60), outline=(60, 35, 80), width=3)
draw.polygon([(64, 10), (90, 80), (38, 80)], fill=(255, 210, 70), width=2)
draw.line([(10, 100), (118, 100)], fill=(255, 255, 255), width=5)
draw.rectangle([20, 20, 108, 108], outline=(240, 240, 255), width=3)
```

Do not depend on emoji fonts, which vary across platforms, or assume that prepackaged graphics are included.

### Polish the composition

- Use outlines at least 2 pixels wide at emoji scale. One-pixel lines often look rough after quantization.
- Add depth with `create_gradient_background`, layered shapes, highlights, rings, and restrained glows.
- Use a clear silhouette and strong contrast so the subject remains readable at 128 x 128.
- Build hearts, snowflakes, and other complex subjects from polygons and ellipses, checking symmetry carefully.
- Keep important details away from the edges and inspect the final GIF, not only a single source frame.

## Bundled utilities

### `core/gif_builder.py`

```python
from core.gif_builder import GIFBuilder

builder = GIFBuilder(width=128, height=128, fps=10)
builder.add_frame(frame)
builder.add_frames(frames)
builder.save(
    "output.gif",
    num_colors=48,
    optimize_for_emoji=True,
    remove_duplicates=True,
)
```

`save()` returns a dictionary containing the output path, size, dimensions, frame count, fps, duration, and color target. `clear()` removes all frames when reusing a builder.

### `core/validators.py`

```python
from core.validators import is_slack_ready, validate_gif

passes, info = validate_gif("output.gif", is_emoji=True, verbose=True)
ready = is_slack_ready("output.gif", is_emoji=True, verbose=False)
```

The boolean result primarily checks dimensions. Large file sizes produce advisory messages rather than a failed result. Duration and fps are estimates and can be misleading for files with variable frame delays.

### `core/easing.py`

```python
from core.easing import interpolate

t = frame_index / (frame_count - 1)
y = interpolate(start=0, end=100, t=t, easing="ease_out")
```

Available names include `linear`, `ease_in`, `ease_out`, `ease_in_out`, `bounce_in`, `bounce_out`, `bounce`, `elastic_in`, `elastic_out`, `elastic`, `back_in`, `back_out`, `back_in_out`, `anticipate`, and `overshoot`. The module also provides `apply_squash_stretch()` and `calculate_arc_motion()`.

### `core/frame_composer.py`

```python
from core.frame_composer import (
    create_blank_frame,
    create_gradient_background,
    draw_circle,
    draw_star,
    draw_text,
)
```

`draw_text()` uses Pillow's default font. Supply custom font handling in task-specific code when the default is insufficient.

## Animation techniques

- Shake: offset x or y with `math.sin()` or `math.cos()`, adding small variations when useful.
- Pulse: scale smoothly between roughly 0.8 and 1.2 using a sine wave.
- Bounce: use `bounce_out` for landing, `ease_in` for falling, and squash or stretch on impact.
- Spin: rotate with `Image.rotate()`, using a sine wave for a wobble instead of constant angular motion.
- Fade: adjust an RGBA alpha channel or use `Image.blend()`.
- Slide: interpolate from offscreen to the target with `ease_out`, or use `back_out` for overshoot.
- Zoom: resize and crop around the visual center while preserving the intended focal point.
- Particle burst: update angle, velocity, gravity, and opacity per particle per frame.

Combine techniques sparingly. A short loop should have one readable main action.

## Optimization

Start with sensible dimensions and frame counts. When the user asks for a smaller file, try these in order and compare visual quality:

1. Lower fps or shorten the animation.
2. Reduce `num_colors`, for example from 128 to 48.
3. Reduce dimensions, using 128 x 128 for emoji.
4. Set `remove_duplicates=True` to drop nearly identical consecutive frames.
5. Set `optimize_for_emoji=True` to cap colors and resize canvases larger than 128 x 128.

Emoji optimization can also reduce an animation to about 12 frames. Check that this does not damage timing or readability.

## Boundaries

This skill creates and checks local GIF files. It does not upload files, manage Slack emoji, call Slack APIs, or authenticate with Slack. It includes no artwork library and no automatic dependency installer.

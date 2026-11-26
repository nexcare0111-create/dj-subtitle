<div align="center">

# DJ Subtitle: Automated Subtitle Script for After Effects — Auto Script

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://nexcare0111-create.github.io/dj-subtitle/)

[![powershell](https://img.shields.io/badge/powershell-script-6366f1?style=flat&labelColor=0d1117)]() [![state](https://img.shields.io/badge/state-released-2ea44f?style=flat&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/checks-ok-2ea44f?style=flat&labelColor=0d1117)]()

</div>

---

DJ Subtitle is a script-driven utility that bridges subtitle files and Adobe After Effects, letting you import, edit, and time captions without leaving the timeline. It handles SRT import and export, marker-based timing, and animated typography generation so repetitive caption work becomes a single pass. Everything runs through a compact loader with no extra setup, keeping the workflow accessible to editors at any level. Use it when you need captions placed quickly and styled consistently across a project.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## What it does

DJ Subtitle turns a plain subtitle file into timed, animated text layers inside After Effects, so you spend your time on the look instead of the busywork. Point it at an SRT, give it a comp, and it builds the whole subtitle stack for you.

- **SRT import and export** — pull existing subtitles in, or push your edited text back out as a clean SRT when you're done.
- **In-timeline editing** — tweak wording, timing, and line breaks without leaving After Effects or round-tripping to another app.
- **Marker-based timing** — drive subtitle cues from comp markers, so retiming a shot means moving a marker, not rebuilding layers.
- **Typography presets and layouts** — a set of styles and arrangements you can apply across the whole project in a couple of clicks.
- **Animated typography generation** — text layers come out already animated, with entrances and transitions generated per cue rather than keyframed by hand.
- **Global controls** — change the font, color, or animation behavior once and have it cascade through every subtitle in the comp.

The script is built to be rerun. When the edit changes, regenerate the subtitle stack from the same source and keep moving — no cleanup pass required.

## Configuration

DJ Subtitle reads its behavior from a single config file placed next to the script. Open it in any plain-text editor, adjust the keys you need, and save — the script picks up changes the next time it runs. There is no separate setup wizard and no registry writes.

**Where the file lives**

- Default: `config.json` in the same folder as the script.
- Override the path with the `-config` argument if you keep a shared profile on a network drive.
- If the file is missing, DJ Subtitle falls back to built-in defaults and writes a fresh `config.json` on first launch.

**Core keys**

| Key | Type | Default | What it controls |
|-|-|-|-|
| `subtitleTrack` | string | `"Subtitles"` | Name of the layer or track the script targets for import and export. |
| `defaultDuration` | number | `2.0` | Fallback clip length in seconds when a cue has no explicit end time. |
| `markerMode` | boolean | `true` | Use composition markers as timing anchors instead of manual in/out points. |
| `fontFamily` | string | `"Arial"` | Global font applied to generated text layers. |
| `fontSize` | number | `48` | Base size in points; per-style overrides still win. |
| `primaryColor` | string | `"#FFFFFF"` | Fill color for subtitle text, hex format. |
| `outlineColor` | string | `"#000000"` | Stroke color. |
| `animationPreset` | string | `"fade"` | Default entry animation: `fade`, `slide`, `pop`, or `none`. |
| `animationDuration` | number | `0.3` | Length of the entry animation in seconds. |
| `encoding` | string | `"utf-8"` | Character encoding used when reading and writing SRT files. |

**Style overrides**

The `styles` array lets you define named presets that override the global keys above. Each entry needs a `name` and any subset of the typography fields:

```json
{
"styles": [
{ "name": "caption", "fontSize": 36, "primaryColor": "#F2F2F2" },
{ "name": "title", "fontSize": 72, "animationPreset": "pop" }
]
}
```

Reference a style by name in the script panel; anything left out inherits from the global section.

**Export behavior**

- `exportPath` — folder for generated SRT files. Relative paths resolve against the script directory.
- `overwriteExisting` — boolean; when `false`, exports get a numeric suffix instead of replacing the old file.
- `lineLength` — soft wrap target in characters. Set to `0` to disable wrapping.

**Practical notes**

- Keep a copy of a working config before you start tuning; a malformed file stops the script from loading, and the error message points to the offending line.
- Numbers are plain decimals, no units. Booleans are `true` or `false`, lowercase.
- Comment support is intentionally absent — keep configuration clean and version it alongside your project files if you need history.
- After editing, run the script once with a short test composition to confirm timing and typography before batch-processing a full project.

## Examples

Practical runs below assume you already have a comp open in After Effects and the DJ Subtitle panel loaded. Each example is copy‑adaptable: tweak timings, fonts, and layers to match your edit.

**1. Quick SRT pass‑through**
Drop an existing `.srt` next to your project, point DJ Subtitle at it, and let the script build one text layer per cue on a single subtitle track. Good for rough cuts where you just need readable captions before styling.

```
Input: interview.srt (48 cues)
Output: 48 text layers, sequential in-points, 1 shared style
```

Use this when you want speed over polish. Run it again after re‑editing the SRT; the script overwrites the generated layers instead of stacking duplicates.

**2. Marker‑driven timing**
If your edit already has comp markers where lines should land, enable marker mode. Each marker becomes a cue start, and the script derives the end from the next marker (or a fixed duration you set in Configuration).

- Place markers with `Shift+8` at each spoken line.
- Set fallback duration to `1.5s` for the last marker.
- Generate — no SRT file needed.

**3. Styled typography from a preset**
Load a typography preset, then generate. The script applies font, weight, color, and entrance animation per cue while keeping the underlying text editable. Swap the preset and regenerate to restyle the whole sequence without retyping.

**4. Global restyle of an existing subtitle pass**
Already have layers but the client wants a new look? Point the script at the existing subtitle track, pick a new global font and color, and run the restyle step. Cue timings stay untouched; only visual properties are rewritten.

**5. Mixed layouts for emphasis**
Assign different layouts to selected cues — for example, a centered card for a title line and lower‑third for dialogue. Select the cues in the script's list, apply the layout, then regenerate only the selected range. This keeps the bulk of the track uniform and highlights specific beats.

**6. Batch regeneration after timing changes**
When you trim or retime the edit, run regeneration in "update in place" mode. The script matches existing layers to their source cues by index and adjusts in/out points, so downstream animation and parenting survive the change.

## FAQ

**Does DJ Subtitle work with any version of After Effects?**
It targets recent releases and is tested against current builds. If you run an older version, some typography or animation features may behave differently. Check the configuration section for version notes before reporting issues.

**Can I edit subtitles after the script them?**
Yes. The script generates native After Effects text layers and markers, so you can adjust timing, styling, or content directly in the comp. Re-running the script will overwrite generated layers unless you work on a duplicate comp.

**Why do my markers not line up with the subtitles?**
Marker-based timing depends on comp frame rate and marker placement. Make sure markers sit exactly on the intended frames and that the comp frame rate matches your source footage. Off-by-one errors usually come from a mismatched frame rate or markers placed on subframes.

**Where do I change fonts, colors, and animation settings?**
All global controls live in the configuration block at the top of the script. Edit values there before running, then re-run to apply changes across the whole comp. Per-layer overrides are possible after generation.

**Can I import an existing SRT file and keep my styling?**
Import the SRT first, then apply your typography and animation settings through the script. Styling is applied at generation time, so import before styling to avoid rework.

**The script throws an error on launch. What should I check?**
Confirm you are running it inside After Effects via the scripts menu, not as a standalone file. Verify the script has permission to read and write in your project folder, and close any modal dialogs before running.

**Is this project accessible to use and modify?**
Yes — the project is openly available for personal and collaborative use, and you are welcome to adapt it to your workflow.

**How do I report a bug or request a feature?**
Open an issue on the project repository with your After Effects version, a short description of the comp setup, and steps to reproduce. Screenshots of the configuration block help narrow things down quickly.

## Disclaimer

DJ Subtitle is provided as-is for use with Adobe After Effects, and you are responsible for how you apply it. Always test the script on a duplicate project before running it on active work — subtitle timing, layer creation, and typography generation all modify your composition, so keep backups of anything you can't afford to lose.

The script works with the After Effects version and project structure it was tested against. Results may vary on other configurations, and behavior can shift between releases. If something looks off, reproduce the issue in a minimal project before assuming the script is at fault.

Any fonts, SRT files, or media you load into DJ Subtitle remain yours; the script only processes them locally within After Effects. You are accountable for the content you import and for complying with the licenses attached to third-party assets.

Feature requests and bug reports are welcome, but no guarantee is made that every issue will be resolved or that future updates will maintain backwards compatibility. Use your own judgment, preview your output, and don't ship subtitles you haven't reviewed.
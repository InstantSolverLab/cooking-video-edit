# Cooking Video Edit

A Claude skill that edits a cooking, baking or recipe video. You give Claude the video; it reviews the whole thing, plans the edit with you, then renders a new copy and writes the recipe up for you.

- **Measurement labels** — when the cook says "two cups of all-purpose flour", a clean label slides in: **2 cups all-purpose flour · ≈ 480 ml**. Temperatures get both °F and °C.
- **Timer skips** — at "bake for 40 minutes", a countdown clock spins down and the video jump-cuts to the finished result, without cutting any of the recipe's speech.
- **Recipe card** — every ingredient and step is pulled from the video into a printable one-page card (HTML + PDF) and a YouTube-ready description with chapters, plus captions re-timed to the edited video.
- **Said vs shown check** — anything said on camera that doesn't match what the camera shows (an amount, an ingredient, a temperature, the order of steps) is flagged with evidence frames, never quietly fixed.

The original file is never modified.

---

## How it works

Claude follows five phases, written out in [`SKILL.md`](SKILL.md):

1. **Gather** — reads the whole transcript (its own transcription, or your captions file), looks at contact sheets of every part of the video, and reads on-screen text such as packaging, oven displays and timers. The tool pulls out every amount, temperature and timer cue — as hints that Claude checks against the picture, because transcribers mishear things like teaspoon/tablespoon and fifteen/fifty.
2. **Cue sheet, then stop** — shows you every proposed label, every timer skip (where it cuts, how much it removes, what speech would be lost, what it lands on), the draft recipe card and every conflict. Nothing is rendered until you answer.
3. **Plan, check, preview** — writes the edit plan and checks it for cuts through a word, amounts that would be cut out, and labels that are too short, crowded or under the timer. Preview stills show every label and both sides of every jump cut.
4. **Render and verify** — renders the video, then verifies the frame count, that sampled frames on both sides of every cut match the source plus the planned overlays, and that the audio lines up across each cut.
5. **Recipe card** — builds the card, description and conflict report. Anything never stated is written as "amount not stated", not guessed. Once you settle the conflicts, Claude rebuilds a clean card.

---

## Install

### Claude (claude.ai / desktop app)

Download this repository, zip the `cooking-video-edit` folder containing `SKILL.md`, and upload it as a skill in Claude's settings (skills must be enabled for your account or organization).

### Claude Code

```bash
git clone https://github.com/instantsolverlab/cooking-video-edit.git ~/.claude/skills/cooking-video-edit
```

### Requirements

- `ffmpeg` and `ffprobe`
- Python 3 with `numpy`, `opencv-python` and `Pillow`
- Optional:
  - `faster-whisper` for transcription. If it isn't available, give Claude a captions file (`.srt` / `.vtt`) for the video instead — YouTube Studio, CapCut, Premiere and Descript can all export one.
  - `tesseract` to read on-screen text.
  - Chrome/Chromium or `weasyprint` for the PDF version of the recipe card.

---

## Using it

Attach a cooking video (and its captions file, if you have one) and ask, for example:

> Add measurement labels, skip the waiting time with a timer, and make a recipe card.

> Just make a recipe card and YouTube description from this video.

> Put a countdown on the simmering step and cut to when it's done.

Claude comes back with a cue sheet like this before rendering anything:

```
### Timer skips
| ID | Cue                                   | Timer           | Cut             | Removes                     | Lands on                  |
| T1 | 1:30 "bake … for 40 to 45 minutes"    | 40:00 countdown | 1:37.0 → 1:40.0 | 0:03 phone-timer shot,      | the cake coming out       |
|    |                                       |                 |                 | no speech removed           | of the oven               |

### Conflicts
| ID | When | Said                              | Shown                                  | Card would use       |
| C1 | 1:05 | "alternating with the 1 cup milk" | all the flour first, then all the milk | as said (you decide) |
```

You choose which labels and skips to keep, the label style and position, what the clock says when it finishes, whether a chime plays, and which version goes on the card for each conflict.

---

## Output

| File | What it is |
|---|---|
| `<name>_edited.mp4` | The edited video (H.264/AAC, CRF 18) |
| `<name>_edited.srt` | Captions re-timed to the edited video |
| `recipe_card.html` / `.pdf` | One-page printable recipe card |
| `description.txt` | Ingredients, method and YouTube chapters |
| `conflicts.md` | Each said-vs-shown conflict with times and evidence frames |

---

## Running the tool by hand

The tool, `cook.py`, is embedded at the end of `SKILL.md`. Extract it with:

```bash
python3 - SKILL.md cook.py <<'EOF'
import re, sys
fence = '`' * 3
md = open(sys.argv[1], encoding='utf-8').read()
m = re.search(r'<!-- cook\.py:begin -->\s*' + fence + r'python\n(.*?)\n' + fence + r'\s*<!-- cook\.py:end -->', md, re.S)
open(sys.argv[2], 'w', encoding='utf-8').write(m.group(1) + '\n')
EOF
```

Commands:

```bash
python3 cook.py probe      IN
python3 cook.py transcribe IN WORK [--captions F.srt]
python3 cook.py scan       IN WORK                  # contact sheets + exact hard-cut times
python3 cook.py ocr        WORK                     # on-screen text (optional)
python3 cook.py extract    WORK                     # amounts, temperatures, timers -> cues.json
python3 cook.py frames     IN OUTDIR --start A --end B [--fps N]
python3 cook.py check      PLAN.json --work WORK
python3 cook.py preview    PLAN.json WORK
python3 cook.py render     PLAN.json --work WORK
python3 cook.py verify     PLAN.json WORK
python3 cook.py card       RECIPE.json OUTDIR --plan PLAN.json [--pdf] [--clean]
```

A minimal plan:

```json
{
 "input": "cake.mp4",
 "output": "cake_edited.mp4",
 "theme": {"style": "light", "accent": "#E2703A", "scale": 1.0},
 "label_position": "top-left",
 "labels": [
  {"id": "M1", "start": 3.7, "end": 6.1, "text": "2 cups all-purpose flour", "sub": "≈ 480 ml"},
  {"id": "TEMP", "start": 23.8, "end": 27.15, "text": "Preheat 350°F", "sub": "175°C", "position": "top-right"}
 ],
 "timers": [
  {"id": "T1", "cue": 90.29, "cut": [96.997, 99.967], "duration": 2400, "title": "Bake · 350°F",
   "done_text": "40 min later", "position": "top-right", "chime": true}
 ]
}
```

All times are seconds in the **source** video; the tool maps them to the edited timeline itself. `cut` is `[cut_out, cut_in]`, and `duration` is the real-world time the clock shows. For a timer with no cut (the video already jumps ahead), give `"seam"` instead of `"cut"`.

---

## Limits

- Claude can't hear the audio. Amounts come from the transcript, so a misheard number is possible; that's why every amount is checked against the picture and conflicts are asked about rather than resolved.
- The conflict check is only as good as what's visible. A dial hidden by a hand or an ingredient added off camera can't be confirmed, and the report says so.
- Labels and timers are burned into the picture. Changing one means rendering again from the source, which is quick.
- The video is re-encoded once. 10-bit or HDR sources come out as 8-bit SDR. Existing subtitle tracks and chapters aren't carried over (new captions are written instead).

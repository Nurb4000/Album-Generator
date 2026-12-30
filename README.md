# Album Generator

One-stop web UI that generates a **complete album**: song planning, music synthesis,
and cover art — bundled into a single zip you download.

> **Music backends:** this app targets two music backends: **acestep.cpp**
> (ACE-Step 1.5) and **acemusic.cpp** (ACE Music V1 Flash). Pick one in the
> **Music Backend** dropdown before each run. See
> [Music backend selection](#music-backend-selection) for the differences.

Describe a style, pick a track count and target length, hit **Generate Album**, and
the app runs the whole pipeline for you:

```
1. Plan      -> LLM writes unique song titles, lyrics/captions per track,
                 an album name (album_name.txt), and a cover-art prompt
                 (album_cover.txt)
2. Music     -> for each track, render with the selected backend:
                 - acestep.cpp: ace-lm generates audio codes (merged back into
                   the track's local json), then ace-synth renders the audio
                 - acemusic.cpp: am-synth renders from the track's request json
                   (plan + music codes + audio in one pass)
3. Cover     -> sd-cli renders the album cover at 768x768 -> cover.jpg
4. Bundle    -> WAV files are converted to FLAC (with metadata tags), then
                 everything zipped as <Album Name>.zip; download manually via
                 the Download ZIP button (re-downloadable). Files stay on the
                 server until the next run starts, which wipes them.
```

Live progress is shown in the UI (current stage, percent, and which track is
rendering), so you always know it is working. Once a track finishes generating,
a native HTML5 audio player appears inline so you can preview it directly in
the browser before downloading the full album.

Optionally upload a **Reference Track** to steer the album's timbre and character
toward an existing song — see [Reference track](#reference-track-optional) below.
Reference tracks are only available with the acestep.cpp backend; the
acemusic.cpp backend does not support timbre references.

## Music backend selection

The **Music Backend** dropdown on the form chooses which generator renders the
tracks. The default comes from `MUSIC_BACKEND` in `.env`.

| Backend | Binaries | Notes |
|---|---|---|
| `musicgen` | `ace-lm`, `ace-synth` (acestep.cpp, ACE-Step 1.5) | Default. Supports an optional reference track. Uses the acestep.cpp planner prompt and the full ACE-Step track json. |
| `acemusic` | `am-synth` (ACE Music V1 Flash / acemusic.cpp) | No reference track, no negative prompt, no separate LM enhancement step. The planner uses an ACE Music specific prompt. Each track is capped at 600 seconds. |

Differences for the `acemusic` backend:

- The planner writes ACE Music style prompts: a short sound-description caption
  (about 200-450 characters) and lyrics with `[Section - Arrangement Note]` tags (including instrumentals, which get structure but no sung words).
  Instrumental tracks also include structured section tags (no sung words).
- Each track json is an acemusic request (`caption`, `lyrics` with section structure, `bpm`, `duration`,
  `keyscale`, `timesignature`, `language`, `sampler`, `steps`, `streaming`,
  `redo`, `output_format`). am-synth overwrites it with its replay json (plan,
  score, music codes, seeds).
- Audio is rendered as `wav32` WAV, then converted to FLAC by the normal
  bundling step.
- No `ace-lm` pre-pass and no reference audio: the reference track controls are
  disabled in the UI while this backend is selected.
- `duration` is clamped to the backend limit of 600 seconds per track.
- **Backend Options** in the UI control synthesis flags for each run. They
  apply to both backends:
  - **Disable flash attention** (`--no-fa`): passed to `am-synth` and `ace-synth`.
    Use it if a track fails with a GPU memory error or crash. The math is the
    same; it is slower.
  - **Clamp FP16** (`--clamp-fp16`): passed to `am-synth` and `ace-synth`.
  - **Low VRAM mode** (`--low-vram`): passed to `am-synth` only. AceStep 1.5
    (`ace-synth`) has no such option, so the checkbox is disabled for that backend.
  - **Disable CUDA graphs** and **Force F32 cublas compute**: affect only the
    ACE Music (`am-synth`) backend — the AceStep 1.5 backend uses a different
    synthesizer, so these checkboxes are disabled for it. Use them if ACE Music
    crashes intermittently with a `cublasGemmEx ... failed to launch on the GPU`
    error (seen on Jetson Orin). They route the matmuls through more stable code
    paths and take somewhat longer.
  The `.env` settings `ACEMUSIC_NO_FA`, `ACEMUSIC_LOW_VRAM`,
  `ACEMUSIC_CLAMP_FP16`, `ACEMUSIC_DISABLE_CUDA_GRAPHS`, and
  `ACEMUSIC_CUBLAS_COMPUTE_F32` set the default checkbox states. The two CUDA
  defaults apply to the ACE Music backend only.
- Each `am-synth` run writes stdout and stderr to a live log at
  `output/logs/am-synth-NN-<slug>.log`. If a track fails, the error includes the
  log path and the last part of the log.
- `MUSIC_BACKEND` sets the default selection; the dropdown still lets each run
  pick either backend.

## Reference track (optional)

Upload an optional **Reference Track** in the form and each song is generated with
ACE-Step's **timbre reference** conditioning so the album borrows the reference's
sonic character. Leave it empty for fully original music.

- **Mode:** tracks are synthesized in ACE-Step **`text2music`** mode with the
  reference passed as `--ref-audio` (a timbre reference), **not** `cover` mode.
- **Duration stays under your control.** Each track still lands near your target
  length. Cover mode would derive the output duration from the source audio;
  reference mode does not.
- **Reference Strength** maps to ACE-Step's `audio_cover_strength`: `1.0` (default)
  follows the planned arrangement closely; lower values let the model interpret more
  freely by swapping the source-context latents for silence partway through diffusion.
- The planner also switches to a reference-guided prompt so each track is framed as a
  distinct interpretation sharing the reference's character.

## Changelog

### Optional ACE Music (acemusic.cpp) backend
- Added a **Music Backend** dropdown: `musicgen` (acestep.cpp / ACE-Step 1.5,
  default) or `acemusic` (acemusic.cpp / ACE Music V1 Flash via `am-synth`).
- Added a dedicated ACE Music planner prompt (short sound-description captions,
  `[Section - Arrangement Note]` lyric tags, empty lyrics for instrumentals,
  4,096-character caption+lyrics budget). Its songwriting rules are in the
  `# ACE Music V1 Flash` section of `Song Writing Guide.md`. acestep.cpp prompts
  use the guide without that section.
- Added `acemusic` generation path: writes per-track acemusic request json, runs
  `am-synth --lm --dit --decoder --request --out`, and reuses the existing
  WAV-to-FLAC bundle step.
- Added Backend Options checkboxes in the UI for `--no-fa`, `--clamp-fp16`
  (both backends), and `--low-vram` (ACE Music only); each run can override the
  `.env` defaults.
- Reference track controls are disabled for `acemusic`; the server rejects a
  reference track for that backend.
- Failed tracks show expandable error details in the GUI, and the final error
  banner shows the full error text for each failed track.
- Each `am-synth` run logs stdout/stderr to `output/logs/am-synth-NN-<slug>.log`
  for troubleshooting slow or stuck runs.
- Added `.env` settings: `MUSIC_BACKEND`, `MUSICGEN_ACE_DIR`, optional
  `ACEMUSIC_LM` / `ACEMUSIC_DIT` / `ACEMUSIC_DECODER`, and
  `ACEMUSIC_SAMPLER`, `ACEMUSIC_STEPS`, `ACEMUSIC_STREAMING`,
  `ACEMUSIC_REDO`, `ACEMUSIC_LOW_VRAM`, `ACEMUSIC_NO_FA`,
  `ACEMUSIC_CLAMP_FP16`.

### CUDA launch-stability knobs for ACE Music
- Added two **Backend Options** checkboxes that affect only the `acemusic`
  (`am-synth`) backend — the AceStep 1.5 backend uses a different synthesizer, so
  they are disabled for it: **Disable CUDA graphs**
  (`GGML_CUDA_DISABLE_GRAPHS=1`) and **Force F32 cublas compute**
  (`GGML_CUDA_CUBLAS_COMPUTE_TYPE=f32`). They route the attention/logits matmuls
  through more stable code paths to stop the intermittent
  `cublasGemmEx ... failed to launch on the GPU` crashes seen on Jetson Orin
  (compute capability 8.7). They take somewhat longer than the default tensor-op
  path. The `.env` settings `ACEMUSIC_DISABLE_CUDA_GRAPHS` and
  `ACEMUSIC_CUBLAS_COMPUTE_F32` set their default states.

### Sequential song planning (anti-repetition)
- Tracks are now planned **one at a time** instead of a single "write all tracks" request.
- Each new track's prompt includes the titles, metadata, and full lyrics of every track
  already written, with explicit instructions that none of it may be reused or paraphrased.
- A **duplicate-line detector** compares each new track's sung lines against all prior
  tracks; on a match it feeds the offending lines back to the model and forces a rewrite
  (up to 3 attempts per track).
- Added an "Album-Wide Uniqueness" section to both planner system prompts, and the planner
  now reports per-track progress in the UI.

### Optional reference track (timbre reference)
- Added an optional **Reference Track** upload that conditions the album on a song's
  timbre/character.
- Tracks are now generated with ACE-Step `text2music` + `--ref-audio` (timbre
  reference) instead of `cover` mode, so the **target track length is respected**.
  Cover mode derived duration from the source audio, which ignored the UI length.
- The UI's "Cover Strength" is now "Reference Strength" and maps to
  `audio_cover_strength` (controls how closely tracks follow the planned arrangement).

### File naming format (track files)
- Track JSON and audio files now use the format: `NN - Song Title.json` / `NN - Song Title.flac`
  where `NN` is the zero-padded track number.
- Words in titles are separated by spaces (not underscores).
- Both JSON and WAV/FLAC files share the same naming convention, including the track number prefix.

### Audio preview in the UI
- Each track now has a native HTML5 `<audio>` player that appears once generation completes.
- Players use the browser's built-in controls (play/pause, seek, volume).
- Served via `/preview/audio/<filename>` — no server-side streaming libraries required.

### FLAC conversion & metadata tagging
- WAV renderings are converted to FLAC using `ffmpeg` before bundling.
- FLAC files are tagged with:
  - `title`   = track name
  - `album`   = album name
  - `tracknumber` = track position (e.g. "1", "2", ...)
  - Coverart added to FLAC metadata
- WAV files are NOT included in the final zip — only FLAC, JSON, TXT, and JPG.

### Negative prompt
- A default negative prompt is applied during synthesis to discourage:
  bad audio quality, robotic vocals, autotune, distortion, spoken word,
  overly loud backing vocals, MIDI artifacts, mechanical piano, glitchy drums,
  overcompression, muddy mix/bass, heavy reverb, crowd noise, background noise,
  unwanted silence, chaotic arrangement, predictable loops, and repetitiveness.

## Dependencies

This app drives external backends by shelling out to their binaries:

| Backend | Project | Binaries used | Purpose |
|---|---|---|---|
| Music (acestep.cpp) | [acestep.cpp](https://github.com/ServeurpersoCom/acestep.cpp) | `bin/ace-lm`, `bin/ace-synth` + GGUF models | LLM enhancement (audio codes) and music synthesis |
| Music (acemusic.cpp) | [acemusic.cpp](https://github.com/ServeurpersoCom/acemusic.cpp) | `bin/am-synth` + GGUF models (LM, DiT, decoder) | Plan + music codes + music synthesis in one pass |
| Images | [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) | `bin/sd-cli` + models | Album cover generation |

All backend folders are expected to have this layout (the same convention used
by the individual GUIs):

```
<backend dir>/
    bin/        <- compiled binaries
    models/     <- GGUF / safetensors model files
```

Defaults point at `/opt/musicgen`, `/opt/musicgen-acemusic` and `/opt/sd-gui`
(see `.env` below).

**System dependency:** `ffmpeg` must be installed and available on `$PATH` for
WAV-to-FLAC conversion during the bundling step.

## Install & Run

```bash
pip install -r requirements.txt   # flask, requests, pillow, python-dotenv, mutagen
python3 app.py                    # serves on 0.0.0.0:3002
```

## Configuration (.env)

All settings live in the `.env` file next to `app.py`. Values shown are the
defaults. Variables exported in your shell override the file.

```ini
LLM_URL=http://10.0.1.27:8080/       # OpenAI-compatible LLM for planning songs/names/prompts
MUSIC_BACKEND=musicgen               # default music backend: musicgen (acestep.cpp) | acemusic
MUSICGEN_DIR=/opt/musicgen           # acestep.cpp deployment (bin/ + models/)
MUSICGEN_ACE_DIR=/opt/musicgen-acemusic  # acemusic.cpp deployment (bin/ + models/)
SDGUI_DIR=/opt/sd-gui                # stable-diffusion.cpp deployment (bin/ + models/)
HOST=0.0.0.0
PORT=3002

TARGET_DURATION_DEFAULT=180          # default "target track length" in the UI
DURATION_JITTER=0.08                 # +/- variation around the target (per track)

SYNTH_MODEL=acestep-v15-xl-turbo-Q8_0.gguf
LM_MODEL=acestep-5Hz-lm-4B-Q8_0.gguf
INFERENCE_STEPS=10

COVER_WIDTH=768
COVER_HEIGHT=768
COVER_STEPS=10
COVER_MODEL=z_image_turbo-Q8_0.gguf
COVER_LLM=qwen_3_4b-Q8_0.gguf
COVER_VAE=ae.safetensors

# ACE Music (acemusic.cpp) backend. Model paths default to
# <MUSICGEN_ACE_DIR>/models/<name>; override with absolute paths or names
# relative to that models/ folder.
ACEMUSIC_LM=ACE-Music-V1-Flash-lm-Q8_0.gguf
ACEMUSIC_DIT=ACE-Music-V1-Flash-dit-Q8_0.gguf
ACEMUSIC_DECODER=ACE-Music-V1-Flash-decoder-F32.gguf
ACEMUSIC_SAMPLER=ab3                 # ab3 | euler
ACEMUSIC_STEPS=-1                    # -1 = sampler default
ACEMUSIC_STREAMING=true
ACEMUSIC_REDO=16                     # 12 | 16 | 32
ACEMUSIC_LOW_VRAM=false              # default for the Low VRAM checkbox (ACE Music only)
ACEMUSIC_NO_FA=false                 # default for the Disable flash attention checkbox (both backends)
ACEMUSIC_CLAMP_FP16=false            # default for the Clamp FP16 checkbox (both backends)
ACEMUSIC_DISABLE_CUDA_GRAPHS=false   # default for the Disable CUDA graphs checkbox (ACE Music only)
ACEMUSIC_CUBLAS_COMPUTE_F32=false    # default for the Force F32 cublas compute checkbox (ACE Music only)
```

## Generation settings

For the **acestep.cpp** (`musicgen`) backend, track JSONs are created with fixed
production-friendly defaults:

- `seed: 0` 
- `inference_steps: 10`
- synth model: `acestep-v15-xl-turbo-Q8_0.gguf` (turbo = fast)
- durations land within ~+/-10% of your target length so the album has natural
  variety without drifting far from what you asked for

For the **acemusic.cpp** backend, each track JSON contains the planned `caption`,
`lyrics` (structured section tags, including for instrumentals), `bpm`, `duration`, `keyscale`,
`timesignature`, `language`, plus the configured `sampler`/`steps`/`streaming`/
`redo` and `output_format: wav32`. Durations are clamped to 600 seconds.

Cover art uses z-image-turbo at 768x768, no lora.

## Output

A single `<Album Name>.zip` containing:

```
album_name.txt            the album name
album_cover.txt           the Stable Diffusion prompt used for the cover
cover.jpg                 768x768 album art
NN - Song Title.json      final request json per track
                          (acestep.cpp: ACE-Step request with audio_codes;
                           acemusic.cpp: am-synth replay json with plan, score,
                           music codes and seeds)
NN - Song Title.flac      converted audio with metadata tags
                          (title, album, track number)
```

The zip downloads automatically when the album finishes; temp files on the
server are deleted right after. If a download fails, nothing is deleted — just
click **Download ZIP** again.

ACE Music `am-synth` logs stay in `output/logs/` during the run and are not
included in the zip. They are cleared when the next album starts.

## Related projects

- [acestep.cpp](https://github.com/ServeurpersoCom/acestep.cpp) — music backend
- [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) — image backend
- [acestep.cpp-simple-GUI](https://github.com/Nurb4000/acestep.cpp-simple-GUI) — manual single-song GUI (the music side of this pipeline, interactive)
- [StableDiffusion.CPP-GUI](https://github.com/Nurb4000/StableDiffusion.CPP-GUI) — manual image-generation GUI


<img width="608" height="944" alt="image" src="https://github.com/user-attachments/assets/23b0459b-a1f8-45ea-b84d-d1ecde805697" />



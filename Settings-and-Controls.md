# Settings and controls

LTX uses Forge Neo's own controls, plus a small **LTX Video** panel that appears when an LTX checkpoint is selected.

## Forge's own controls

| Control | With LTX |
| --- | --- |
| **Frames** (in place of Batch Size) | The length of the video. It follows the pattern 8 × n + 1: 49, 97, 121, 241... At 24 FPS, 121 frames are 5 seconds. The length in seconds is shown next to it. |
| **Width / Height** | Multiples of 32, or of 64 with **Two stages**. 1280×704 and 704×1280 are good sizes. |
| **Sampling method** | **Euler a** for every LTX checkpoint. |
| **Schedule type** | **LTX Distilled** for distilled checkpoints and for the distilled LoRA; **LTX** for dev checkpoints. |
| **Sampling steps** | 8 for distilled, 20 for dev. |
| **CFG Scale** | 1 for distilled - the negative prompt is not used at CFG 1. 3 to 4 for dev. |
| **Batch count** | 1. |
| **LTX Video UI preset** | Sets the sampler, schedule, steps and CFG of the distilled recipe. Called **ltx** on an older Forge Neo; on a newer one you can change it in the **Preset Editor** (Settings > System). |

When you select an LTX checkpoint, the extension sets the sampler, schedule, steps and CFG for it: distilled or dev is told by the file name (`dev` in the name). The console warns when the CFG does not suit the checkpoint.

## The LTX Video panel

| Control | What it does |
| --- | --- |
| **Output** | **Video**, or **Still image** for a single picture made by the model. |
| **Include generated audio** | Keeps or drops the sound in the MP4. LTX makes the sound either way. |
| **FPS** | The frame rate the model is told and the MP4 plays at. 24 for LTX-2.5 and LTX-2, 25 for LTX-2.3. |
| **Two stages** | Makes the video at half the size, enlarges it x2 and refines it - see [Two Stages](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Two-Stages). |
| **Latent upscaler** | The upscaler file for two stages, from `models/latent_upscale_models`. **Automatic** picks the one for your LTX version. 🔄 refreshes the list. |
| **Frame strength** (First and last frame) | How closely the video holds the first or last picture. The default follows the official recipe: 0.7 for LTX-2.5 and 2.3, 1.0 for LTX-2. |
| **Image compression** (First and last frame) | A light compression of the picture before it is used, as the official workflows do - a perfectly clean picture tends to freeze the video. 18 for LTX-2.5 and 2.3, 33 for LTX-2. |
| **Components** | The text encoder, VAEs and version the extension found. |

## Settings page

**Settings → LTX Video → LTX FFmpeg executable** - the path to `ffmpeg` when it is not on the `PATH`.

## Forge features that work with LTX

- **LoRAs** with the usual `<lora:name:weight>` syntax - the distilled LoRAs were tested; INT8 models keep their fast INT8 math with a LoRA on.
- **Never OOM Integrated** - for the model and for the video decode.
- **Live preview** - the middle frame of the clip while it is generated.
- **img2img** - the input picture is the first frame ([First and Last Frame](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/First-and-Last-Frame)).
- **ImageStitch Integrated** - its first picture is the last frame.

Hires. fix, Restore faces, inpainting, variation seeds and other scripts are not used with LTX: the extension stops with a clear message if one is on.

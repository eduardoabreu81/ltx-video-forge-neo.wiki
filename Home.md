# LTX Video for Forge Neo

Generate **videos with sound** with [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5), LTX-2.3 and LTX-2 by Lightricks inside [Forge Neo](https://github.com/Haoming02/sd-webui-forge-classic/tree/neo). You use the same checkpoint selector, prompt box and **Generate** button as for any other model; LTX makes the picture and the sound together and Forge saves them as one MP4.

[![A cyclist in a yellow raincoat rides down a rainy Tokyo street at night](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-two-stages.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-two-stages.mp4)

*A rainy night in Tokyo* - LTX-2.5 with [two stages](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Two-Stages), 5 seconds at 1280×704. Click for the MP4 with sound.

| | | |
| --- | --- | --- |
| [![Arctic hunter, the official example prompt](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/arctic-template.gif)](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Examples#arctic-hunter-the-official-example) | [![A barista slides a latte toward the camera](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/cafe-long-prompt.gif)](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Writing-Prompts) | [![A red car leaves a farmhouse](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-last.gif)](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/First-and-Last-Frame) |

> [!IMPORTANT]
> **Work in progress - preview, version 0.2.0.** Checked on one card only, an NVIDIA A40 (48 GB) with plenty of system RAM. Several parts of the official LTX workflows are not here yet - the prompt enhancer, the diffusion video decoder, GGUF files, reference and control features - and smaller cards have not been tested. See the [Roadmap](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Roadmap).

## What it does

- **Text to video with sound**, at 24 or 25 frames per second: footsteps, rain, an engine, music, a line of dialogue.
- **First and last frame:** start a clip from a picture, end it on another, or both ([First and Last Frame](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/First-and-Last-Frame)).
- **Two stages:** generate at half the size, upscale x2 and refine, as the official workflows do ([Two Stages](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Two-Stages)).
- **Three LTX versions:** LTX-2.5, LTX-2.3 and LTX-2, distilled and dev checkpoints, LoRAs ([Models](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Models)).
- **Native Forge:** Forge Neo's own loader, samplers, memory management, LoRAs, live preview and Never OOM. No separate program, no new tab, no extra Python packages, no Forge file changed.

## Where to start

| | |
| --- | --- |
| New here | [Getting Started](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Getting-Started), then [Writing Prompts](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Writing-Prompts) - the prompt matters more than any setting |
| Which files | [Models](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Models) |
| What each control does | [Settings and Controls](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Settings-and-Controls) |
| See what it can do | [Examples](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Examples) |
| Something went wrong | [Troubleshooting](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Troubleshooting) |
| What changed in each version | [Changelog](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Changelog) |

## What to expect

On an A40, a 5-second 1280×704 LTX-2.5 clip with two stages takes about 30 seconds once the models are loaded, and about a minute for the first one. Forge keeps the model files in system RAM - about 41-45 GiB with the LTX-2.5 files - so RAM matters as much as the graphics card.

[Repository and README](https://github.com/eduardoabreu81/ltx-video-forge-neo) · [Report a problem or suggest a feature](https://github.com/eduardoabreu81/ltx-video-forge-neo/issues)

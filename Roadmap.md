# Roadmap and current limits

**Work in progress.** This is a first preview: it works, but it is not complete support for every LTX file or ComfyUI workflow, and it has been tested on one card. The plans below are not promises or dates.

## Works now (0.2.0)

Everything here was generated on an NVIDIA A40 (48 GB) with plenty of system RAM.

- **Text to video with sound** with LTX-2.5, LTX-2.3 and LTX-2, on Forge Neo's own loader, samplers and memory management
- **First and last frame**: img2img picture as the first frame, ImageStitch Integrated picture as the last, or both
- **Two stages** with the latent upscaler of each version
- **Distilled and dev** checkpoints, the **distilled LoRAs** and other LoRAs
- **Community files** in INT8 and W4A8 formats
- **Still image** and **video without sound**
- **Never OOM Integrated**, weights kept file-backed in RAM, safe model switching
- The **LTX Video** UI preset (**ltx** on an older Forge Neo), the **LTX Distilled** and **LTX** schedules, **Frames** in place of Batch Size

## Next

- **Prompt enhancer** - rewrite a short prompt into the long description LTX was trained on, as the official workflow does ([Writing Prompts](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Writing-Prompts))
- **Diffusion video decoder** of LTX-2.5 - sharper faces and text, as in the official workflow
- **Smaller cards** - testing on 24 GB and 16 GB cards, and the files that fit them
- **GGUF** checkpoints

## Later

- **Reference audio** (the ID-LoRA of LTX-2.3) - a person speaking with the voice of a recording
- **IC-LoRAs** - pose, depth and edge control, reference pictures
- **Audio to video**, **extend** and **retake**
- The **temporal upscaler** (twice the frames) and the x1.5 upscaler
- **Auto duration** - the length of the clip predicted from the prompt
- **NVFP4** files for RTX 50 series cards

## Known limits

- Tested on one card only.
- No prompt enhancer yet: short prompts give weaker results than in the official workflow with its enhancer on.
- The same seed gives a different video than in ComfyUI (different noise) - not a quality difference.
- One video per generation (Batch Count 1).

Ideas and reports are welcome in the [issues](https://github.com/eduardoabreu81/ltx-video-forge-neo/issues).

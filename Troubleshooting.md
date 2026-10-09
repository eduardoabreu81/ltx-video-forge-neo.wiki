# Troubleshooting

The extension explains most problems with one line in the console starting with `[LTX]`, and stops the generation before anything heavy is loaded. The common ones:

## The LTX Video panel does not appear

- Check the console at startup: `[LTX] native backend enabled` means the extension is ready. A message that Forge Neo is too old means it stayed off: update Forge Neo (`git pull` on the `neo` branch) and restart.
- The panel only shows with an LTX checkpoint selected. If the checkpoint is not recognized, keep the official file name and check that it is a complete file.

## Missing files

| Message | What to do |
| --- | --- |
| *LTX-2.5 needs its Gemma 4 text encoder* | Select `gemma4-12b-with-proj-ltx-2.5` under **VAE / Text Encoder**. |
| *... has no text projection* | The text encoder is a plain Gemma 4. Use the file with **with-proj** in its name. |
| *LTX-2.x needs the Gemma 3 12B text encoder* | For LTX-2.3 and LTX-2, select `gemma_3_12B_it` (for example the FP8 one) under **VAE / Text Encoder**. |
| *Select the LTX video VAE / audio VAE* | LTX-2.5 needs **both** VAEs selected. LTX-2.3 and LTX-2 have them inside the checkpoint. |
| *The LTX-2.5 diffusion video decoder ... is not supported yet* | Use `ltx-2.5-video-vae-conv-bf16` instead. |
| *Two stages need the LTX-2.x latent upscaler in models/latent_upscale_models* | Download the upscaler named in the message ([Two Stages](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Two-Stages)) and press 🔄 next to **Latent upscaler**. |
| *... does not upscale space x2* | The x1.5 and temporal upscalers are not used yet; pick the spatial x2 one. |
| *FFmpeg is missing* | Install FFmpeg, or set its path in **Settings → LTX Video**. |

## Settings that LTX does not take

| Message | What to do |
| --- | --- |
| *LTX Frames must follow 8n + 1* | Use 49, 97, 121, 241... The Frames slider only offers these. |
| *LTX width and height must be multiples of 32* | For example 1280×704 instead of 1280×720. |
| *With two stages, LTX width and height must be multiples of 64* | For example 1280×704, 704×1280 or 1024×576. |
| *LTX currently supports Batch Count = 1* | Frames sets the length; make one video at a time. |
| *Disable Hires. fix* | Use **Two stages** instead. |
| *Disable Restore faces*, *variation seed*, *Select Script: None* | These are not used with LTX. |
| *LTX does not take the latent upscale resize mode* | Choose another **Resize mode** in img2img. |
| *The img2img input image did not reach LTX* | Set **Settings → VAE → VAE for Encoding** to **Full**. |

## The video does not show what I asked

- **Write a longer prompt.** This is the most common cause - see [Writing Prompts](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Writing-Prompts). A short prompt leaves the model to guess the order of the actions.
- Try another seed: the same prompt can come out very differently.
- At CFG 1 the negative prompt is not used - put what you do not want in the prompt.
- Subtitles can appear when the prompt mentions them, even as "no subtitles".

## The same seed gives a different video in ComfyUI

That is expected: Forge and ComfyUI make different noise from the same seed. Given the same noise, the extension makes the same video as ComfyUI - this was checked frame by frame.

## Out of memory

- Start Forge Neo with `--cuda-malloc`.
- Turn on **Never OOM Integrated**.
- Make a shorter or smaller clip, or use two stages (most of the work runs at half the size).

Still stuck? [Open an issue](https://github.com/eduardoabreu81/ltx-video-forge-neo/issues) with the console lines starting with `[LTX]`, your card and your Forge Neo version.

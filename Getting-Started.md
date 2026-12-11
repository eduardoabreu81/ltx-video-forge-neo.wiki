# Getting started

This guide takes you from a working Forge Neo to your first LTX video. It describes version **0.1.0**, a first preview.

## Requirements

| | |
| --- | --- |
| **Forge Neo** | The `neo` branch, version 2.30 or later, which ships comfy-kitchen 0.2.37. Tested with Python 3.13 and Torch 2.13 with CUDA 13.0. |
| **FFmpeg** | Needed to write the MP4. On the `PATH`, or set its path in **Settings → LTX Video**. |
| **Disk** | About 40 GiB for the LTX-2.5 files ([Models](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Models)), plus 1 GiB for the upscaler of two stages. |
| **System RAM** | Forge keeps the model, the text encoder and the VAEs in RAM: about 41-45 GiB with the LTX-2.5 files. 64 GB of RAM is a safe start. |
| **GPU** | Tested on an NVIDIA A40 (48 GB) only. Smaller cards may work with **Never OOM Integrated**, but this has not been checked yet. |

> [!NOTE]
> The extension adds no Python packages to Forge Neo and changes no Forge Neo file.

## Install the extension

1. In Forge Neo, open **Extensions → Install from URL**.
2. Paste `https://github.com/eduardoabreu81/ltx-video-forge-neo` and click **Install**.
3. Restart the WebUI.
4. Check the console:
   - `[LTX] native backend enabled` - ready.
   - A message that Forge Neo is too old - nothing was changed and the extension stays off. Update Forge Neo (`git pull` on the `neo` branch) and restart; the lines below the message say what is missing.

## Download the model files

The Lightricks repositories ask you to accept the LTX license on their Hugging Face page before downloading. For **LTX-2.5** you need four files, plus the upscaler for two stages:

| Part | File | Folder |
| --- | --- | --- |
| Model | [ltx-2.5-22b-distilled-transformer-comfy-int8-convrot](https://huggingface.co/Lightricks/LTX-2.5/blob/main/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors) | `models/Stable-diffusion` |
| Text encoder | [gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot](https://huggingface.co/Lightricks/LTX-2.5/blob/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors) | `models/text_encoder` |
| Video VAE | [ltx-2.5-video-vae-conv-bf16](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-video-vae-conv-bf16.safetensors) | `models/VAE` |
| Audio VAE | [ltx-2.5-audio-vae-bf16](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-audio-vae-bf16.safetensors) | `models/VAE` |
| Upscaler | [ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0](https://huggingface.co/Lightricks/LTX-2.5/blob/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors) | `models/latent_upscale_models` |

Create the `models/latent_upscale_models` folder if it is not there. Take the **conv** video VAE: the other one, `ltx-2.5-video-vae-bf16`, is a diffusion decoder that the extension does not support yet. The files for LTX-2.3 and LTX-2 are on the [Models](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Models) page.

## Your first video

1. Restart Forge Neo (or refresh the model lists) so it sees the new files.
2. Pick the **LTX Video** UI preset at the top (**ltx** on an older Forge Neo).
3. Select the LTX checkpoint. The **LTX Video** panel appears under the generation settings, and the sampler, schedule, steps and CFG are set for you.
4. Under **VAE / Text Encoder**, select the text encoder and **both** VAEs. The panel's **Components** list shows what the extension found.
5. Set **Width** 1280 and **Height** 704, **Frames** 121 (5 seconds), and tick **Two stages** in the LTX Video panel.
6. Write the prompt as a long description - see [Writing Prompts](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Writing-Prompts). You can start with the official example from the [Examples](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Examples#arctic-hunter-the-official-example) page.
7. Click **Generate**. The MP4 with sound appears in the result area and is saved in Forge's output folder, with a JSON file of the settings next to it.

To check your setup quickly, try a small clip first - 640×352 with 49 frames, one stage.

# Models

Every file on this page was loaded and generated with on an NVIDIA A40 (48 GB). The Lightricks repositories ask you to accept the LTX license on their Hugging Face page before downloading.

Folders, inside Forge Neo:

| Part | Folder |
| --- | --- |
| Model (checkpoint) | `models/Stable-diffusion` |
| Text encoder | `models/text_encoder` |
| VAEs | `models/VAE` |
| Latent upscalers (two stages) | `models/latent_upscale_models` |
| LoRAs | `models/Lora` |

Select the checkpoint as usual, and the text encoder and VAEs under **VAE / Text Encoder**. The **Components** list in the LTX Video panel shows what the extension found and in which format.

## LTX-2.5

LTX-2.5 comes as separate files: the model, its own Gemma 4 text encoder, and two VAEs. **All four are needed.**

| Part | File | Size |
| --- | --- | --- |
| Model, distilled | [ltx-2.5-22b-distilled-transformer-comfy-int8-convrot](https://huggingface.co/Lightricks/LTX-2.5/blob/main/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors) | 21.5 GB |
| Model, dev | [ltx-2.5-22b-dev-transformer-comfy-int8-convrot](https://huggingface.co/Lightricks/LTX-2.5/blob/main/diffusion_models/ltx-2.5-22b-dev-transformer-comfy-int8-convrot.safetensors) | 21.5 GB |
| Text encoder | [gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot](https://huggingface.co/Lightricks/LTX-2.5/blob/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors) | 15.4 GB |
| Video VAE | [ltx-2.5-video-vae-conv-bf16](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-video-vae-conv-bf16.safetensors) | 1.5 GB |
| Audio VAE | [ltx-2.5-audio-vae-bf16](https://huggingface.co/Lightricks/LTX-2.5/blob/main/vae/ltx-2.5-audio-vae-bf16.safetensors) | 0.4 GB |
| Upscaler (two stages) | [ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0](https://huggingface.co/Lightricks/LTX-2.5/blob/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors) | 1.0 GB |
| Distilled LoRA (for the dev model) | [ltx-2.5-22b-distilled-lora-450-bf16](https://huggingface.co/Lightricks/LTX-2.5/blob/main/loras/ltx-2.5-22b-distilled-lora-450-bf16.safetensors) | 8.9 GB |

- The text encoder must be the one **with-proj** - a plain Gemma 4 does not work with LTX.
- Use the **conv** video VAE. `ltx-2.5-video-vae-bf16` is a diffusion decoder, not supported yet; the extension says so if you select it.

## LTX-2.3

One checkpoint with the VAEs inside, plus the Gemma 3 text encoder.

| Part | File |
| --- | --- |
| Model, distilled | [ltx-2.3-22b-distilled-1.1](https://huggingface.co/Lightricks/LTX-2.3/blob/main/ltx-2.3-22b-distilled-1.1.safetensors) |
| Text encoder | [gemma_3_12B_it_fp8_scaled](https://huggingface.co/Comfy-Org/ltx-2/blob/main/split_files/text_encoders/gemma_3_12B_it_fp8_scaled.safetensors) |
| Upscaler (two stages) | [ltx-2.3-spatial-upscaler-x2-1.1](https://huggingface.co/Lightricks/LTX-2.3/blob/main/ltx-2.3-spatial-upscaler-x2-1.1.safetensors) |

The official LTX-2.3 workflows use **25 FPS**.

## LTX-2

| Part | File |
| --- | --- |
| Model, distilled | [ltx-2-19b-distilled-fp8](https://huggingface.co/Lightricks/LTX-2/blob/main/ltx-2-19b-distilled-fp8.safetensors) |
| Text encoder | [gemma_3_12B_it_fp8_scaled](https://huggingface.co/Comfy-Org/ltx-2/blob/main/split_files/text_encoders/gemma_3_12B_it_fp8_scaled.safetensors) (the same as LTX-2.3) |
| Upscaler (two stages) | [ltx-2-spatial-upscaler-x2-1.0](https://huggingface.co/Lightricks/LTX-2/blob/main/ltx-2-spatial-upscaler-x2-1.0.safetensors) |

## Distilled or dev

- **Distilled** checkpoints make a video in 8 steps at CFG 1, with the **LTX Distilled** schedule. They are what the official workflows use.
- **Dev** checkpoints are the full models: 20 steps at CFG 3-4 with the **LTX** schedule, slower. With the **distilled LoRA** they also run in 8 steps at CFG 1 with LTX Distilled.

The extension tells them apart by the file name: a file with `dev` in its name is a dev checkpoint. Keep the official names.

## Community files

These community files were loaded and generated with; look for them by name on Civitai or Hugging Face:

| File | What it is |
| --- | --- |
| LTX-2.5 distilled **W4A8** (TiwazM) | A smaller LTX-2.5 model (12.8 GB) |
| LTX-2.5 distilled **INT8** and **W4A8** (tsolful) | The INT8 one is the same as the official file |
| Gemma 4 with-proj **W4A8** | A smaller LTX-2.5 text encoder (11 GB) |

## Not supported yet

- **GGUF** checkpoints and text encoders
- **NVFP4** files (for RTX 50 series cards)
- The **diffusion video decoder** of LTX-2.5 (`ltx-2.5-video-vae-bf16`)
- The **x1.5** and **temporal** upscalers
- **IC-LoRAs** (control, reference) and the **ID-LoRA** of LTX-2.3
- The **prompt enhancer** model (`gemma4_e2b_it`)

See the [Roadmap](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Roadmap).

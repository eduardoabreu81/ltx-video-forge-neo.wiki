# Two stages

The official LTX workflows make a video in two stages: the whole video at half the size, then enlarged x2 by the LTX **latent upscaler** and refined in three more steps at full size. The extension does the same with one checkbox.

| One stage at 1280×704 | Two stages, 640×352 → 1280×704 |
| :---: | :---: |
| [![The Tokyo street made in one stage](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-one-stage.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-one-stage.mp4) | [![The Tokyo street made in two stages](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-two-stages.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-two-stages.mp4) |
| 8 steps at full size | 8 steps at half size + 3 at full size |

Same prompt and seed. Two stages gave a richer street - stalls, lights, steam - and took less time: about 21 seconds of sampling instead of about 35 on an A40, because most steps run at a quarter of the pixels.

## How to use it

1. Put the upscaler for your LTX version in `models/latent_upscale_models` (create the folder if it is not there):

| LTX version | Upscaler |
| --- | --- |
| LTX-2.5 | [ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0](https://huggingface.co/Lightricks/LTX-2.5/blob/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors) |
| LTX-2.3 | [ltx-2.3-spatial-upscaler-x2-1.1](https://huggingface.co/Lightricks/LTX-2.3/blob/main/ltx-2.3-spatial-upscaler-x2-1.1.safetensors) |
| LTX-2 | [ltx-2-spatial-upscaler-x2-1.0](https://huggingface.co/Lightricks/LTX-2/blob/main/ltx-2-spatial-upscaler-x2-1.0.safetensors) |

2. Tick **Two stages** in the LTX Video panel. **Latent upscaler: Automatic** picks the one for your checkpoint by its file name; press 🔄 after adding a file.
3. Set **Width** and **Height** to the final size, in multiples of **64** - for example 1280×704 or 704×1280. The first stage runs at half of it.

The second stage uses the same sampler, prompt and CFG, new noise, and the refining steps of the official workflows (from 0.85 for LTX-2.5 and 2.3, from 0.909 for LTX-2). Steps and Schedule type only set the first stage.

## What it works with

Text-to-video, first frame, last frame, first and last frame, and still images, on LTX-2.5, LTX-2.3 and LTX-2. With a first frame, the second stage holds the picture at full strength, as the official image-to-video workflow does.

| LTX-2.3, two stages | LTX-2, two stages |
| :---: | :---: |
| [![The Tokyo street with LTX-2.3](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-ltx23.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-ltx23.mp4) | [![The Tokyo street with LTX-2](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-ltx20.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-ltx20.mp4) |

## Not yet

- The **x1.5 upscaler** of LTX-2.3 and the **temporal upscaler** (twice the frames) are not used yet; the extension refuses them with a clear message.
- The official LTX-2.5 workflow decodes with the **diffusion video decoder**, which the extension does not support yet; use the conv VAE.

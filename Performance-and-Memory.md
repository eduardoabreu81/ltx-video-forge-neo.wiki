# Performance and memory

All numbers on this page were measured on **one machine**: an NVIDIA A40 (48 GB) with plenty of system RAM, Forge Neo 2.30 started with `--cuda-malloc`. Other cards have not been tested yet.

## Time

LTX-2.5 distilled INT8, 1280×704, 121 frames (5 seconds), with sound:

| | Sampling | Whole generation |
| --- | --- | --- |
| **Two stages** (8 steps at 640×352, 3 at 1280×704) | about 21 s | **about 31 s** with the models loaded, about 59 s for the first one |
| One stage (8 steps at 1280×704) | about 35 s | - |

The whole generation also counts the text encoder, the video and audio decoding and writing the MP4. The first generation loads the files and moves them to the card.

### Sampling time for other sizes, lengths and models

Distilled checkpoints, 8 steps, CFG 1, **one stage**, on the same A40. Only the sampling is counted - the part that grows with the size and length of the clip:

| Model | Size | Frames | Sampling |
| --- | --- | --- | --- |
| LTX-2.5 | Still image, 1280×704 | 1 | about 4 s |
| LTX-2.5 | 768×512 | 49 (2 s) | about 5 s |
| LTX-2.5 | 576×768 (portrait) | 121 (5 s) | about 15 s |
| LTX-2.5 | 1152×768 | 73 (3 s) | about 19 s |
| LTX-2.5 | 1280×704 | 121 (5 s) | about 35 s |
| LTX-2.5, first frame | 1280×704 | 121 (5 s) | about 38 s |
| LTX-2.5, last frame | 1280×704 | 121 (5 s) | about 43 s |
| LTX-2.5, first and last frame | 1280×704 | 121 (5 s) | about 48 s |
| LTX-2.5 | 576×1024 (portrait) | 361 (15 s) | about 87 s |
| LTX-2.3 (distilled 1.1) | 1280×704 | 121 (5 s at 25 FPS) | about 44 s |
| LTX-2 (distilled FP8) | 1280×704 | 121 (5 s) | about 43 s |
| LTX-2.5 dev, 20 steps, CFG 4 | 1280×704 | 121 (5 s) | about 179 s |
| LTX-2.5 dev + distilled LoRA | 1280×704 | 121 (5 s) | about 35 s |
| LTX-2.5 W4A8 community model | 1280×704 | 121 (5 s) | about 36 s |

- A last frame (with or without a first one) is added to the clip as an extra picture for the model to look at, so it costs a little more than a first frame.
- **Never OOM Integrated** for the model (always offload) took about 56 s instead of 35 s for the 1280×704 clip; for the video decode (always tiled) it cost a few seconds.
- The 15-second portrait clip needed about 9.3 GiB of working memory for the video decode.

## Memory

| | With the LTX-2.5 INT8 files |
| --- | --- |
| **System RAM** | about 41-45 GiB at the peak |
| **VRAM** | about 44 GiB in use - on a 48 GB card Forge keeps the models loaded between generations |
| **Video decode** | about 7.5 GiB of working memory for 5 seconds at 1280×704 |

How the extension keeps memory in check:

- **Weights stay on disk, not in RAM twice.** When Forge moves a model out of the graphics card, its weights point back to the file instead of being copied into system RAM.
- **Switching models** releases the LTX model first, so system RAM does not run out when you go back to an image model.
- **The video decode plans itself**: it decodes the whole clip at once when it fits the card, or in tiles when it does not, with no out-of-memory error.
- **Never OOM Integrated** works with LTX - for the model (always offload) and for the video decode (always tiled).

## Smaller cards

LTX-2.5 with the INT8 files is about 40 GB of models. On 24 GB and 16 GB cards it should run with Forge's offloading and **Never OOM Integrated**, and with smaller community files (W4A8, [Models](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Models#community-files)) - but this has **not been tested yet**. If you try it, please share your results in the [issues](https://github.com/eduardoabreu81/ltx-video-forge-neo/issues).

Start Forge Neo with **`--cuda-malloc`** on any card: LTX moves very large parts in and out of the card, and the default memory organizer can leave the free memory in pieces too small to use.

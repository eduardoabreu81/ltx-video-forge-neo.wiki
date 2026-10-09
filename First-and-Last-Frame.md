# First and last frame

LTX can start a video from a picture, end it on another, or both. The extension uses Forge Neo's own inputs for this, the same way Forge Neo does it for Wan 2.2.

| Pictures | First frame | First and last frame | Last frame |
| :---: | :---: | :---: | :---: |
| ![The red car at the farmhouse](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first.jpg) ![The red car on a country road](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-last.jpg) | [![The car drives off from the farmhouse](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-frame.mp4) | [![The car leaves the farmhouse and ends on the road](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-last.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-last.mp4) | [![The car on the road at the end](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-last-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-last-frame.mp4) |
| Both made by LTX as still images | img2img | img2img + ImageStitch | txt2img + ImageStitch |

All three: LTX-2.5, two stages, 1280×704, 121 frames. These used a short prompt - a longer one, written as on [Writing Prompts](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Writing-Prompts), gives a smoother story between the two pictures.

## How to use it

- **First frame:** go to **img2img** and put the picture in the input. It becomes the first frame. The Denoising strength does not matter: the video is always made in full.
- **Last frame:** turn on **ImageStitch Integrated** (it comes with Forge Neo) and add one picture to its gallery. In txt2img it is the ending; in img2img, with an input picture, the video goes from one to the other.
- If the gallery has more than one picture, the first one is used.

## The two controls

They are under **First and last frame** in the LTX Video panel:

| Control | LTX-2.5 and 2.3 | LTX-2 | What it does |
| --- | --- | --- | --- |
| **Frame strength** | 0.7 | 1.0 | How closely the video holds the picture. Lower lets the video move away from it. |
| **Image compression** | 18 | 33 | A light video compression of the picture before it is used, as the official workflows do. A perfectly clean picture tends to make a still video. |

The defaults follow the official workflows of each version, and change by themselves when you switch versions.

## Tips

- **Use pictures with the same proportions as the video.** The input picture is resized by img2img's **Resize mode**; the last frame is cropped to fill the video size. Do not use the "latent upscale" resize mode.
- **Describe what happens, not what the picture shows.** The model already sees the picture. The official image-to-video example starts with "Use the provided start image as the first frame."
- **With two stages**, the pictures are used at both sizes: the extension makes the half-size copy for the first stage itself.
- If you see *"The img2img input image did not reach LTX"*, set **Settings → VAE → VAE for Encoding** to **Full**.

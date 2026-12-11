# Examples

Made inside Forge Neo on an NVIDIA A40 (48 GB), with sound. The previews are silent - **click one to download the MP4 with sound**.

Unless said otherwise: LTX-2.5 distilled INT8 with the INT8 text encoder and the conv video VAE, **Euler a**, **LTX Distilled**, 8 steps, CFG 1, 1280×704, 121 frames (5 seconds) at 24 FPS, **two stages**. With the models loaded, a clip like these takes about 30 seconds on the A40.

## Arctic hunter, the official example

[![A hunter on an ice floe, a polar bear far away and the LTX-2.5 title over the sea](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/arctic-template.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/arctic-template.mp4)

The prompt of the official LTX-2.5 text-to-video workflow. Seed 123.

> A close-up of an Arctic hunter's face, his eyes fixed straight ahead, narrowed and locked on something in the far distance directly in front of him, frost dusting his dark beard, one hand slowly reaching toward the rifle slung on his back, his breath quick and shallow, the tension in his jaw visible even through the scarf. The camera slowly pulls back, revealing him crouched at the edge of an ice floe, and ahead of him, in the exact direction of his gaze, a polar bear moves slowly along a distant ice ridge, its pale coat blending into the white haze, facing toward him. The pull-back continues, the hunter in the foreground and the bear far ahead, the two facing each other across the dark lead of water, the ice field and grey sea stretching around them, seabirds wheeling overhead. Midway through the shot, the complete title "LTX-2.5" fades in large and centered, plain white sans-serif letters with wide spacing, no glow, no shadow, no ornament, the lettering large enough to dominate the center of the frame, emerging slowly from the mist, resting still and blending into the snowscape, with the hunter and the bear still visible below on either side of the title, staying through the end of the scene. The wind carries the distant sound of shifting ice, a single low growl rolling across the water.

## Barista

[![A barista draws a leaf in a latte and slides the cup toward the camera](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/cafe-long-prompt.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/cafe-long-prompt.mp4)

A short idea rewritten as a long description by the official prompt enhancer - the before and after are on [Writing Prompts](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Writing-Prompts). Seed 123.

> A medium close-up shot frames a barista with light brown hair wearing a white apron standing behind a polished wooden counter inside a cozy cafe bathed in soft morning light, captured from a slightly low-angle perspective as the camera remains static; the barista's hands carefully pour steamed white milk into a ceramic cup resting on the counter, meticulously drawing an intricate leaf pattern in the surface of the latte with precision, simultaneously, the chrome espresso machine emits a distinct hiss, followed by the gentle clinking of ceramic cups nearby, and then the barista slides the finished latte cup across the warm, textured wooden counter directly toward the camera, their face showing a gentle smile, accompanied by the smooth, mellow tones of soft jazz music playing softly in the background, rendered with warm cinematic lighting, richly saturated film-grade color, and crisp high-resolution detail.

## Beach

[![A golden retriever runs along a beach and stops in front of the camera](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/dog-beach.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/dog-beach.mp4)

A short prompt that worked well: one subject and simple actions in order. Seed 123.

> A golden retriever runs along a sunlit beach toward the camera, splashing through shallow waves, then slows down, stops in front of the camera and shakes the water from its fur. Waves crash, the dog pants and barks once.

## A line of dialogue

[![A baker folds dough on a wooden table in a small kitchen and looks up to speak](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/baker-dialogue.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/baker-dialogue.mp4)

Put the words in quotes and say how they are spoken: LTX makes the voice, the lip movement and the room sound together. Click for the MP4 to hear it. **One stage** (8 steps at 1280×704), seed 7, about 35 seconds of sampling.

> Medium shot in a small bakery kitchen at dawn. A baker with flour on her apron folds dough on a wooden table, then looks up and says warmly: "The first batch is always the best." Soft window light, the hum of an oven, a radio playing quietly.

Do not mention subtitles in a prompt with dialogue, not even "no subtitles": at CFG 1 the words can end up written on screen.

## Rainy Tokyo, in three LTX versions

| LTX-2.5 | LTX-2.3 | LTX-2 |
| :---: | :---: | :---: |
| [![Tokyo with LTX-2.5](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-two-stages.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-two-stages.mp4) | [![Tokyo with LTX-2.3](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-ltx23.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-ltx23.mp4) | [![Tokyo with LTX-2](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-ltx20.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/tokyo-ltx20.mp4) |
| Distilled INT8 | ltx-2.3-22b-distilled-1.1, Gemma 3 FP8, 25 FPS | ltx-2-19b-distilled-fp8, Gemma 3 FP8 |

Seed 123, two stages, each with the upscaler of its version.

> A rainy night street in Tokyo, neon signs reflecting on wet asphalt. The camera tracks slowly behind a cyclist in a yellow raincoat who rides past a ramen stall; steam rises from the pots. Rain patters, tires hiss on the road, a distant train passes.

The same prompt in one stage is on [Two Stages](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Two-Stages).

## Red car, from pictures

| First frame | First and last frame | Last frame |
| :---: | :---: | :---: |
| [![The car drives off from the farmhouse](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-frame.mp4) | [![The car leaves the farmhouse and ends on the road](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-last.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first-last.mp4) | [![The car on the road at the end](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-last-frame.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-last-frame.mp4) |

The two pictures ([first](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-first.jpg), [last](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/car-last.jpg)) were made by LTX-2.5 itself with **Output: Still image**. Frame strength 0.7, image compression 18 (the defaults), seed 123.

> The red car starts its engine and drives off from the farmhouse down the dusty road toward the hills; the camera stays still as dust rises. Engine rumble, gravel crunching, birds.

This short prompt leaves the model to guess the story between the pictures - in the first-and-last clip the car jumps from one place to the other. A longer description of the drive ([Writing Prompts](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Writing-Prompts)) gives the model a path to follow.

## Still image

[![A rocky coastline at sunset seen from a drone, waves breaking along the cliffs](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/coast-still.jpg)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/coast-still.jpg)

**Output: Still image** in the LTX Video panel makes one picture instead of a clip - handy to try a prompt or a seed quickly, or to make the pictures for [First and Last Frame](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/First-and-Last-Frame). LTX-2.5 distilled, one stage, 1280×704, seed 123: about 4 seconds of sampling and 18 seconds in all on the A40.

> Aerial drone shot gliding over a rocky coastline at golden hour. Waves crash against cliffs and seabirds circle below the camera, which slowly rises to reveal a lighthouse. Wind, surf and gull calls.

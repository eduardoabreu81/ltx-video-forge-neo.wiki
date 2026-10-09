# Writing prompts

**The prompt is the most important setting with LTX.** The model was trained on long, detailed descriptions of each video, and it does its best work when the prompt reads like one of them.

## Short prompt or long description

The same scene, the same settings, two prompts:

| Short prompt | Long description |
| :---: | :---: |
| [![The barista pours milk into the espresso machine instead of the cup](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/cafe-short-prompt.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/cafe-short-prompt.mp4) | [![The barista draws a leaf in the latte and slides the cup toward the camera](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/cafe-long-prompt.gif)](https://raw.githubusercontent.com/wiki/eduardoabreu81/ltx-video-forge-neo/media/cafe-long-prompt.mp4) |
| The milk goes into the machine, then the cup comes to the camera | The latte art, then the cup slides across the counter |

**Short prompt (43 words):**

> Inside a cozy cafe in the morning, a barista pours steamed milk into a cup, drawing a leaf pattern in the latte, then slides the cup across the wooden counter toward the camera and smiles. Soft jazz, the espresso machine hisses, cups clink.

**Long description (142 words)** - the short prompt rewritten by the prompt enhancer of the official LTX-2.5 workflow:

> A medium close-up shot frames a barista with light brown hair wearing a white apron standing behind a polished wooden counter inside a cozy cafe bathed in soft morning light, captured from a slightly low-angle perspective as the camera remains static; the barista's hands carefully pour steamed white milk into a ceramic cup resting on the counter, meticulously drawing an intricate leaf pattern in the surface of the latte with precision, simultaneously, the chrome espresso machine emits a distinct hiss, followed by the gentle clinking of ceramic cups nearby, and then the barista slides the finished latte cup across the warm, textured wooden counter directly toward the camera, their face showing a gentle smile, accompanied by the smooth, mellow tones of soft jazz music playing softly in the background, rendered with warm cinematic lighting, richly saturated film-grade color, and crisp high-resolution detail.

With the short prompt, the four tries (two seeds, in Forge and in ComfyUI) all went wrong in some way - a cup stuck to its saucer, milk poured into the machine. With the long description, all four did what was asked. The model is the same in both programs; the prompt made the difference.

## How to write the long description

These are the rules the official prompt enhancer follows, which describe how the LTX training captions are written:

1. **Start with the action or the picture** - not "The scene opens..." or "We see...".
2. **Describe what is seen and heard, not feelings** - "his eyebrows angle downward and his lips are pressed together", not "he looks sad".
3. **Give full detail** - the place (materials, light, colors), each person (hair, clothes, build, age), and where everything is.
4. **Name the shot, the camera and the viewpoint** - one shot type (wide shot, medium shot, close-up...), how the camera moves (or that it stays still), and from where (front, behind, side, low angle...). Write them as part of the sentence, not as tags.
5. **Describe all the sound** - dialogue in quotes, the voice, the music (style, mood, volume) and the background sounds.
6. **Tell it in order, as it happens** - "Initially...", "A moment later...", "Simultaneously...". Keep every action moving.
7. **One single paragraph**, 150 to 220 words, with no lists, headings or labels like "Audio:".

The official workflow also adds a few words about the look - "warm cinematic lighting", "richly saturated film-grade color", "crisp high-resolution detail" - without adding new objects or actions.

## An official example

The official LTX-2.5 text-to-video workflow comes with this prompt. It is a good model to copy, and the result is on the [Examples](https://github.com/eduardoabreu81/ltx-video-forge-neo/wiki/Examples#arctic-hunter-the-official-example) page:

> A close-up of an Arctic hunter's face, his eyes fixed straight ahead, narrowed and locked on something in the far distance directly in front of him, frost dusting his dark beard, one hand slowly reaching toward the rifle slung on his back, his breath quick and shallow, the tension in his jaw visible even through the scarf. The camera slowly pulls back, revealing him crouched at the edge of an ice floe, and ahead of him, in the exact direction of his gaze, a polar bear moves slowly along a distant ice ridge, its pale coat blending into the white haze, facing toward him. [...] The wind carries the distant sound of shifting ice, a single low growl rolling across the water.

## Tips

- **At CFG 1 the negative prompt is not used.** Say what you do not want in the prompt itself - "no text, no black frames".
- **From a picture**, start with the picture as it is, then describe what happens next. The official image-to-video example starts with "Use the provided start image as the first frame."
- **Text in the video** works when you describe it exactly - the official example spells out the title, its font, size and place.
- **Write in English.** The official prompt enhancer writes in English even when asked in another language.
- **A prompt enhancer is planned** for the extension, to rewrite short prompts like the official workflow does. Until then, write the long description yourself, or ask any chat assistant to rewrite your idea with the rules above.

# Changelog

See also the [releases](https://github.com/eduardoabreu81/ltx-video-forge-neo/releases).

## v0.2.1 - Loads On Current Forge Neo Again

- **LTX models load again** - on current Forge Neo, loading an LTX checkpoint stopped with `'AudioVAE' object has no attribute 'decoder'`, for LTX-2.5, LTX-2.3 and LTX-2; they now load as before ([#2](https://github.com/eduardoabreu81/ltx-video-forge-neo/issues/2)), thanks to [@d33pth0ug4t](https://github.com/d33pth0ug4t) for the report and the full trace
- **LTX panel on Gradio 6** - on Forge Neo's Gradio 6 test version, the panel in img2img stayed hidden when the LTX checkpoint was chosen before opening that tab

## v0.2.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **LTX Video** and shows in Forge's **Preset Editor** (Settings > System), where you can change it
- **Frames slider on leaving LTX** - switching from an LTX checkpoint back to another model restores that preset's Frames or Batch Size slider on the new Forge Neo too
- **Dev suggestion for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, a **Dev 20 steps** profile is suggested for the dev checkpoint: Euler a, LTX, 20 steps, CFG 4

## v0.1.0 - First Public Preview

- **LTX-2.5, LTX-2.3 and LTX-2** - text-to-video with sound, on Forge Neo's own loader, samplers and memory management
- **First and last frame** - start from a picture, end on another, or both
- **Two stages** - generate at half the size, upscale x2 and refine, as the official LTX workflows do: sharper and faster than one stage at full size
- **Dev checkpoints and LoRAs** - the dev models with real CFG, and the distilled LoRA for 8 steps

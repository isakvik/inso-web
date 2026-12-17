---
title: .inso file format
description: For inso-specific map metadata and behavior
order: 20
---

An `.inso` file adds inso-specific behavior to an osu! mapset. It is a plain text file with colon-separated values and named entries. A mapset only supports one `.inso` file. Example:

```text
inso file format v1

[General]
LuaEntryPoint: main.lua
Backbuffer: 1

[Shaders]
[[background]]
VertexShader: builtin.quad
FragmentShader: background.fs.glsl
BlendMode: Alpha
```

The first line is a header, and sections start after it. Don't leave it out, as a section that starts on the first line is skipped.

Each subsection on this page corresponds to an `.inso` file section. All sections are optional. Filenames and resource names are resolved from the mapset folder.

## General

| key | description |
| --- | --- |
| `LuaEntryPoint` | The Lua file to run for the map. Use a single filename such as `main.lua`; path separators and drive-prefix characters are rejected. |
| `BackgroundPipeline` | The shader pipeline used for the map background. |
| `Backbuffer` | A non-zero value enables a full-frame backbuffer that can be sampled by post-processing passes. The frame only shows up in the window once a pass writes it to `screen`. |
| `FixedUpdateRate` | The Lua fixed-update frequency in Hz. The default rate is 120 Hz. |

## ForceSettings

`[ForceSettings]` forces specified user settings for the lifetime of the map. The values are restored when closing the map, and are not saved to `user.ini`.

| key | description |
| --- | --- |
| `window_mode` | `fullscreen`, `borderless_fullscreen`, or `windowed` |
| `bg_dim` | Background dim amount from `0` to `1` |
| `skin_path` | Skin folder to use. A folder relative to the mapset is accepted. |
| `playfield_border_opacity` | Playfield border opacity from `0` to `1` |
| `cursor_size_multiplier` | Positive cursor size multiplier |
| `snaking_in_sliders_enabled` | Enable or disable slider body snaking during approach |
| `snaking_out_sliders_enabled` | Enable or disable slider body retraction at the end of a slider |
| `hitsound_volume_follows_music` | Enable or disable hitsound volume following the music volume |

Boolean values can be written as `false`/`true` or `0`/`1`.

## Shaders

Each `[[name]]` entry declares a pipeline that scripts can use by name. Shader paths are relative to the mapset unless they name a built-in shader. Values `builtin.quad`, `builtin.slider`, or `builtin.text` resolve to the builtin shaders, so you don't need to supply your own shader for steps that don't need it. An entry without both a vertex and a fragment shader is skipped.

| key | description |
| --- | --- |
| `VertexShader` | Vertex shader filename |
| `FragmentShader` | Fragment shader filename |
| `BlendMode` | `None`, `Alpha`, `Additive`, `Max`, `Premultiplied`, or `PremultipliedOver`. The default is `None`. |
| `DepthWrite` | Depth writes are disabled by default. Set this to a non-zero value to enable them. |

## Buffers

Each named buffer can load a model from a `.gltf` file, or allocate a writable buffer. `Source` takes precedence when both keys are present.

```text
[Buffers]
[[my_model]]
Source: crate.gltf

[[scratch]]
Size: 4096
```

`Size` is measured in bytes. Buffers can then be referenced from Lua and custom shaders.

## RenderTargets

Render targets provide named off-screen textures for custom drawables and post-processing.

| key | values |
| --- | --- |
| `Format` | `rgba8` or `rgba16f`. The default is `rgba8`. |
| `Filter` | `linear` or `nearest`. The default is `linear`. |
| `Size` | `N%` tracks the window size, while `WxH` creates a fixed-size target. |
| `Scale` | Legacy scale value. Prefer `Size: N%` for new maps. |
| `Depth` | Depth is disabled by default. Set this to a non-zero value to enable it. |
| `ClearEveryFrame` | The target is cleared every frame unless the value is `0`. |

Post-processing passes can also use two reserved names: `screen` is the window, and `backbuffer` is the full frame, which requires `Backbuffer: 1`.

## HitObjectExtraBits

Assign script-readable bit flags to hitobjects by their exact start time:

```text
[HitObjectExtraBits]
1000,0x01
1500,0b1010
2000,4
```

Values can be decimal, hexadecimal, or binary. When multiple hitobjects share a start time, the timestamp lookup selects the first one. Repeated rows for the same timestamp overwrite that selected object's mask. Lua filtering safely supports up to 53 bits because every Lua number literal becomes a floating point number.

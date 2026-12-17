---
title: Lua guide
description: Connecting scripts to events, hitobjects, drawables, and map time
order: 60
---

inso loads one Lua entry point per mapset. The script can react to playback, change hitobjects, create drawables, drive shaders, and build effects around the normal osu! map.

## Adding a script to a map

Point to a plain Lua filename from the map's `.inso` file:

```text
[General]
LuaEntryPoint: main.lua
```

The entry point must be a filename in the mapset folder. Paths containing `/`, `\`, or `:` are not accepted.

Callbacks are global functions. inso checks for them after loading the file, so a local function with the right name will not become an event handler.

## Your first script

This script creates a textured drawable, attaches a small animation, and places it on the overlay:

```lua
function on_init()
    local grow = Animation.new(TimeDomain.MILLISECONDS)
        :scale(0, 1000, 1, 1, 1.1, 1.1, Tween.CUBIC_OUT)

    icon = Element.new("yuuma_toutetsu.png")
        :set_shader("oily")
        :set_animation(grow)

    icon_drawable = Drawable.new(icon, 0, 999999, Layer.OVERLAY)
        :set_pos(256, 192)
        :set_size(96, 96)
end
```

`yuuma_toutetsu.png` is an image in the mapset folder, and `oily` is a shader pipeline declared in the `.inso` file. Leave out `set_shader` to draw the image as it is. Setters internally return `self`, so you can chain multiple calls, like in the example.

Objects returned by `Drawable.new`, `Element.new`, and `Animation.new` are references to objects owned by the engine. Losing a reference (e.g. if it's declared as `local`) doesn't delete the object, but you need one to change it later. A drawable is removed for good when the playhead passes its end time, or when you call `destroy()` on it. If you seek back after that, reload the map with `R` to bring it back. Looping sounds are an exception: they stop if the handle returned by `Sound.play_loop` is garbage collected.

Animation times go from `0` to `1` over the drawable's whole lifetime by default. Use `TimeDomain.MILLISECONDS` to count from the drawable's start time instead, like in the example, or `TimeDomain.MAP_MILLISECONDS` to follow absolute map time.

Tip: to use elements from the current skin as drawables, prepend `skin:` to the element name and omit the file extension, e.g. `skin:hitcircle`

## Events and time

The most useful callbacks are:

| callback | when it runs |
| --- | --- |
| `on_init()` | Once after the beatmap and script load, before play |
| `on_update(time_ms)` | Once per rendered frame |
| `on_fixed_update(time_ms)` | On a fixed music-time clock for deterministic simulation |
| `on_beat(beat)` | When playback crosses a beat |
| `on_timing_change(beat, bpm)` | When an uninherited timing point becomes active |
| `on_pause_change(paused)` | When playback pauses or resumes |
| `on_cursor_moved(x, y)` | When the cursor moves, with coordinates in playfield `osupx` space |
| `on_judgement(hitobject, judgement, timing_error_ms)` | When an object receives a judgement |
| `on_map_complete()` | When the last scoring object has been judged |

Use `on_update` for frame-based visual motion. Use `on_fixed_update` if you need simulation that should be reproducible across frame rates. Declaring `on_fixed_update` also moves scheduled callbacks onto the fixed clock.

The complete event list, signatures, and class reference are in the generated [Lua API reference](/docs/lua_api.html). `on_cursor_moved(x, y)` and `get_cursor_pos()` use playfield `osupx` coordinates. Convert screen pixels with `Window.px_to_osupx()` when needed.

## Beat-driven visuals

Beatmap helpers expose timing values so effects can follow the current map instead of using a guessed bpm:

```lua
function on_beat(beat)
    icon_drawable:set_angle(math.rad(beat % 4 * 90))
end

function on_update(time_ms)
    local pulse = Beatmap.get_beat_proximity()
    icon_drawable:set_color(Color.rgba(255, 255, 255, 180 + pulse * 75))
end
```

`Beatmap.get_beat_proximity()` returns `1` on the beat and eases toward `0` before the next beat. `Beatmap.get_music_time_ms()`, `Beatmap.get_bpm()`, and `Beatmap.get_beat_length_ms()` are useful when the effect needs its own timing. If you only need a drawable to pulse in size on every beat, call `set_beat_pulse(true)` on it once.

## Scheduling map-time actions

Schedule actions in music time rather than in wall-clock seconds:

```lua
function on_init()
    schedule_at(5000, function()
        Beatmap.set_skin_override("gn")
        
        schedule_after(3000, function()
            Beatmap.clear_skin_override()
        end)
    end)
end
```

Events scheduled during `on_init` persist and replay when the editor seeks backward. Events scheduled from another callback are one-shot, and you must reload the map with `R` to have them reapply correctly. `schedule_event` is the named-event version, while `schedule_at` and `schedule_after` take functions directly.

## Manipulating hitobjects

Query visible objects and use their base position when applying motion. `set_pos` is absolute, so reading `get_base_pos` prevents frame-by-frame offsets from accumulating:

```lua
function on_update(time_ms)
    for _, hitobject in ipairs(Hitobject.get_visible_incl_followpoints()) do
        local index = hitobject:get_index()
        local x, y = hitobject:get_base_pos()
        local angle = time_ms * 0.001 + index * 0.1

        hitobject:set_pos(
            x + math.cos(angle) * 12,
            y + math.sin(angle) * 12
        )
    end
end
```

Use `get_visible_incl_followpoints` when the motion should include objects whose followpoint line is visible before the object enters its own approach window. Hitobjects can also change size, timing windows, visibility, slider behavior, and custom drawables. Check the [Lua API reference](/docs/lua_api.html) for the full API.

## Reacting to judgements

Judgement callbacks can observe play results, while `validate_judgement` can replace them before they are committed:

```lua
function on_judgement(hitobject, judgement, timing_error_ms)
    if hitobject then
        print(hitobject:get_index(), judgement, timing_error_ms)
    end
end

function validate_judgement(hitobject, judgement, timing_error_ms)
    if hitobject and hitobject:has_any_bits(0x01) then
        return Judgement.IGNORED_HIT, timing_error_ms
    end
end
```

Return nothing from `validate_judgement` to keep the original result. It cannot cancel a judgement with `nil`; use `Judgement.IGNORED_HIT` when an object should not affect normal scoring.

## Layers and post passes

Drawables use the built-in render layers. Scripts can declare custom layers positioned relative to one of them:

```lua
function on_init()
    fx_layer = Beatmap.add_layer("map_fx", {
        anchor = Layer.HITOBJECTS,
        above = true
    })

    fx = Element.new("effect.png")
    fx_drawable = Drawable.new(fx, 0, 999999, fx_layer)
end
```

Declare custom layers in `on_init`. `Beatmap.add_layer` returns a handle that can be passed anywhere a layer is accepted, like `Drawable.new`, `Beatmap.capture_layers`, and `Beatmap.add_post_pass`.

Post passes run a shader from the `.inso` file over a render target. With `Backbuffer: 1` set, a pass can use the whole frame as its source:

```lua
function on_init()
    Beatmap.add_post_pass{
        shader = "crt",
        src = "backbuffer",
        dst = "screen",
        after = Layer.TOP
    }
end
```

See the [Shader guide](shader-guide.md#post-processing) for the matching GLSL interfaces, backbuffer setup, and capturing individual layers with `Beatmap.capture_layers`.

## Split scripts into files

`load_file` loads another Lua file from the mapset folder and returns its result:

```lua
local random = load_file("rand.lua")

function on_init()
    print(random.next())
end
```

This is useful for keeping reusable helpers out of the entry point. The embedded runtime opens the base, table, string, and math libraries. `io`, `os`, `package`, and `debug` are not available to map scripts, and neither are `dofile`, `loadfile`, `load`, and `loadstring`.

## Custom mods

A custom mod is a Lua script that can run on any map without a script of its own. Every `.lua` file placed directly in the `mods/` folder is listed by filename in the mods window, which opens with the **mods** button in the editor options. Several mods can be enabled at once.

Mods use the same callbacks and API as map scripts, and don't need an `.inso` file. This one moves hitobjects around in circles. Save it as `mods/drift.lua` to try it:

```lua
local RADIUS = mod_setting_slider("radius", 12, 1, 64, 1)
local AXIS = mod_setting_choice("axis", "both", { "both", "horizontal", "vertical" })
local REVERSE = mod_setting_toggle("reverse", false)

local RADIUS_X = AXIS ~= "vertical" and RADIUS or 0
local RADIUS_Y = AXIS ~= "horizontal" and RADIUS or 0
local RADIANS_PER_MS = REVERSE and -0.001 or 0.001

function on_update(time_ms)
    for _, hitobject in ipairs(Hitobject.get_visible_incl_followpoints()) do
        local x, y = hitobject:get_base_pos()
        local angle = time_ms * RADIANS_PER_MS + hitobject:get_index() * 0.1

        hitobject:set_pos(
            x + math.cos(angle) * RADIUS_X,
            y + math.sin(angle) * RADIUS_Y
        )
    end
end
```

New files in `mods/` are picked up while inso is running, and saving an enabled mod reloads the map. As with map files, changes are not processed while the game is in play mode. `barrel_roll.lua` and `freeze_frame.lua` are included with the game as further examples.

Some things to keep in mind when writing a mod:

- Mods never run on maps with a `LuaEntryPoint`, or in tournament mode.
- Mods are single Lua files and can't include their own images or shaders. Use `skin:` textures, or `Element.new()` for a white quad.
- `load_file` looks in `mods/` instead of the mapset folder. Put helper files in a subfolder, e.g. `load_file("lib/random.lua")`, or they will be listed as mods themselves.
- Each mod has its own globals, and callbacks run in filename order. Setters like `hitobject:set_pos` and `Playfield.set_rotation` are absolute, so the last mod to call them wins. `Beatmap.set_playback_rate`, `set_cursor_opacity`, and `set_cursor_size` are multiplied together across mods instead.
- Some maps have tens of thousands of hitobjects. If you need to go through all of them, do it in `on_init`, which has a higher instruction limit (20.000.000) than the other callbacks. Each mod can use up to 64 MB of memory.

## Mod settings

Settings appear below the mod's name in the mods window while it is enabled. Each function declares one setting and returns its current value:

| function | widget | returns |
| --- | --- | --- |
| `mod_setting_toggle(name, default)` | Checkbox | `true` or `false` |
| `mod_setting_slider(name, default, min, max, step)` | Slider | A number between `min` and `max` |
| `mod_setting_choice(name, default, choices)` | Dropdown | The selected string from `choices` |

Call these at the top of the script and store the results, like in the example above. Changing a setting reloads the map and runs the script again from the start, so a value never changes mid-run and is safe to use in `on_init`.

The slider's `step` is optional and picked from the size of the range by default. Use `1` for whole numbers. A choice's default must be one of the strings in its list.

Setting names should be unique within a mod, and one mod can have up to 32 of them. Enabled mods and their settings are remembered until inso is closed. Any setting changed from its default is written next to the mod's name in the score files in `scores/`.

## Runtime notes

- Scripts must be plain source files. Precompiled Lua bytecode is rejected.
- Each protected callback has a 1.000.000 instruction count limiter to stop infinite loops from hanging the game. The limit for `on_init` is 20.000.000.
- Keep expensive work out of `on_update` when a scheduled event or fixed update is enough.
- Object declarations in events or callbacks other than `on_init` may lead to error spam when moving the playhead backwards.

The [Lua API reference](/docs/lua_api.html) is generated from the engine's registrations and is an exhaustive list of available classes, methods, enums, and callback signatures.

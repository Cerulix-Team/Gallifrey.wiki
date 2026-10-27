Gallifrey gives the title screen its own logo (with special versions on certain dates) and a choice of animated backgrounds.

Click the button in the **bottom-left corner** of the title screen to cycle through them, or change it in **Mod Menu → Gallifrey → Config**. Your choice is saved in `config/gallifrey-client.properties`.

<img width="1352" alt="Title screen backgrounds" src="https://github.com/user-attachments/assets/3d09fd86-1bb7-4b7a-a749-9df2ed7e6837" />

Backgrounds from resource packs and addon mods appear after these.

# Adding your own backgrounds

Anyone can add new animated backgrounds to the title screen, with a **resource pack** or an **addon mod**. They appear after Gallifrey's own when you click the background button (bottom-left of the title screen) or cycle through them in Mod Menu.

A background is a **folder of frames** and a small **JSON file** that names it.

## What you need
1. **Frames:** your animation as numbered images: `00.jpg`, `01.jpg`, `02.jpg` … (after `99` they carry on as `100`, `101` …).
   - **Square images work best.** The animation is scaled to cover the whole screen, centred. Gallifrey's own use 720×720, 30 frames a second, 90 frames (a 3-second loop).
   - **JPG or PNG.** JPG keeps file sizes small.
   - **Make it loop:** the last frame should lead smoothly back into the first.
2. **A JSON file** at `assets/<namespace>/gallifrey_backgrounds/<name>.json`.
   - `<namespace>` is your pack's or mod's own ID.
   - `<name>` is the background's ID.
   - Both may only use lowercase letters, numbers and `_`.

## The JSON file
Every field is optional:

```json
{
  "name": "Menu: My Vortex",
  "frames": "mypack:menu_vortex/my_vortex",
  "frame_count": 90,
  "fps": 30,
  "format": "jpg"
}
```

<img width="2004" alt="Background JSON fields" src="https://github.com/user-attachments/assets/70d9d9de-3471-4b31-b23c-727e2f217a87" />

If something's wrong with the file, the background is skipped and `latest.log` says why. Search it for `[Gallifrey]`.

## With a resource pack
Here's a pack that adds a background called "My Vortex":

```
My Vortex Pack/
├── pack.mcmeta
└── assets/
    └── mypack/
        ├── gallifrey_backgrounds/
        │   └── my_vortex.json
        └── menu_vortex/
            └── my_vortex/
                ├── 00.jpg
                ├── 01.jpg
                ├── …
                └── 89.jpg
```

`pack.mcmeta` (format 15 is Minecraft 1.20.1):

```json
{
  "pack": {
    "pack_format": 15,
    "description": "Adds the My Vortex title screen background"
  }
}
```

`my_vortex.json` only needs a name, because the frames are already in the default folder:

```json
{
  "name": "Menu: My Vortex"
}
```

Put the pack in your `resourcepacks` folder and turn it on. "Menu: My Vortex" then appears when you cycle the background button. Turn the pack off and it disappears again; you don't need to restart.

## With an addon mod
It's exactly the same, inside your mod's resources: `src/main/resources/assets/<your mod id>/…`. Fabric loads every mod's assets automatically, so no code is needed, and your mod doesn't even need to depend on Gallifrey.

```
src/main/resources/assets/mymod/
├── gallifrey_backgrounds/
│   └── nebula.json
├── menu_vortex/
│   └── nebula/
│       ├── 00.png
│       └── …
└── lang/
    └── en_us.json
```

`nebula.json`, using a translation key and PNG frames:

```json
{
  "name": "gui.mymod.menu_background.nebula",
  "format": "png",
  "frame_count": 60
}
```

And in `en_us.json`:

```json
{
  "gui.mymod.menu_background.nebula": "Menu: Nebula"
}
```

## Replacing Gallifrey's own backgrounds
A resource pack can also swap out the built-in animations. Put frames with the same names at the same paths:
- **Time Winds, Time War, the Void, the Untempered Schism and the Eye of Harmony:** the frames are in `assets/gallifrey/menu_vortex/<time_winds | time_war | the_void | untempered_schism | eye_of_harmony>/`, numbered 00–89, as JPG.
- **Trustable:** drawn live from the pattern texture `assets/gallifrey/textures/gui/title/trustable.png` (a 2048×2048 tile that repeats without seams).
- **Miracle (the time vortex):** drawn live from `assets/gallifrey/textures/gui/title/vortex_red.png` and `vortex_cyan.png`.
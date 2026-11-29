# Aurora Skin Studio

A Windows editor for **Aurora** (Xbox 360 RGH/JTAG dashboard) skin packages (`.xzp`). Open a skin, change anything, press **Save** — the package is rebuilt in the exact layout Aurora expects.

| Part of the skin | What you can do |
|---|---|
| **Scenes** (`*.xur`, XUI binary v5) | Live preview (with the skin's images, fonts and control visuals), element tree, **every property** of every element in a property grid, drag to move, add / duplicate / delete / reorder / copy-paste elements (also between scenes), change class, timelines & keyframes, named frames, animation playback |
| **Images & backgrounds** (PNG, JPG, DDS) | Preview, replace with any image (auto-converted to the original format, size and DDS pixel format; crop/stretch/fit choice), export PNG, adjust hue/saturation/lightness, resize, "where is this used?" |
| **Folders of images** | Thumbnail gallery, batch replace / export / recolor, drag files in |
| **Music & sounds** (`*.xma`) | Info, play, export WAV, replace with MP3/WAV/WMA/AAC/OGG… (converted to XMA2) or with a ready `.xma` |
| **Coverflow textures** (`Coverflow.xpr`, XPR2) | Preview every case texture (DVD, Xbox, Kinect, Arcade, Indie, Favorite, placeholders), replace (re-compressed to DXT5 in place), export |
| **3D game case** (`GameCover.xbg`) | Textured 3D preview, export OBJ+MTL, import OBJ, scale/rotate/move, material colors and texture slot names |
| **Fonts** (`*.ttf`) | Preview, replace, export; add/rename fonts in skin.xml |
| **skin.xml** | Options (name/fps/cpu/…), fonts table, every list/instance setting with file browser; missing files shown in red; raw XML tab with validation |
| **skin.meta** | Skin name, author, description, revision, preview image |
| **Shaders / text files** | Text editor with find |
| **Whole skin** | Recolor everything (images + scene colors) in one go, check for broken / unused file references, rename files with automatic reference updates, add/delete/duplicate files, extract to / import from a folder, multi-level undo/redo (Ctrl+Z / Ctrl+Y) |

## Requirements

* Windows 10/11 x64. The release build is self-contained (no .NET install needed).
* **For music:** `xma2encode.exe` from the Xbox 360 SDK (`…\Microsoft Xbox 360 SDK\bin\win32`). It's the only tool that can create XMA, the format Aurora plays. The app finds it automatically in the usual SDK folder, on `PATH`, or next to the exe; otherwise set it in **Tools → Settings**.
* Optional: `ffmpeg.exe` (ffmpeg.org) adds OGG/FLAC/Opus input. MP3, WAV, WMA and AAC are decoded by Windows itself, and XMA playback uses ffmpeg or xma2encode.

## Quick start

1. Run `AuroraSkinStudio.exe` and click **Open skin** (or drag the `.xzp` onto the window).
2. The **Home** page asks *"What do you want to change?"* — click a card: Backgrounds, Music, Colors, Name & preview, Loading screen, Buttons & controls, Icons, Fonts, Game case art / shape, Screens & layout, Check for problems.
3. Every page has a blue tip at the top saying what to do, and one bold main button (usually **Replace…**). You can also drag pictures or music from Explorer onto a page.
4. Click **Save** (Ctrl+S — it turns bold as **Save \*** when you have unsaved changes). The first save keeps a `yourskin.xzp.bak` copy of the original.
5. Copy the `.xzp` back into Aurora's `Skins` folder on the console and pick it in **Aurora → Settings → Skins**.

**Startup popup:** some skins show their own message a few seconds after Aurora starts (often made to look like an "Achievement unlocked" toast). When a skin has one, the Home page shows a **Startup popup** card: change its text, replace or add its pictures, pick or mute its sound, move it to another corner, or switch it off — no animation editing needed.

Everything can be undone with Ctrl+Z. **Home** (toolbar, Ctrl+H, or the top of the left panel) brings you back to the cards. The tips can be switched off in **View → Show help tips**. Power users: the left panel lists every part of the skin, and the **All files** tab shows the real folders (with search).

## Scene editor tips

* Click an element in the preview or the tree; its settings appear on the right. By default only the everyday ones are shown (position, size, opacity, picture, text, colors). Tick **Show all properties** for every XUI property — there, **bold** values are set in the file, normal ones are defaults, and right-click → *Reset* removes a value.
* **Add…** offers Picture, Text, Shape or Group (tick *Show every element type* for the full XUI class list). **Arrange** has bring forward/back, copy/paste, show/hide and rename; **View** has zoom and preview options.
* Drag to move (Shift snaps to 10 px), arrow keys nudge, Ctrl+drag moves the current selection even if something else is on top, clicking the same spot again selects the element underneath. Mouse wheel zooms, right-drag pans.
* `ImagePath` / `TextureFileName` have a **…** button that opens a picker with previews. `Font`, `Visual`, `Nav*` and `DefaultFocus` offer suggestions. `Anchor` and `TextStyle` have flag checklists. Colors keep their alpha.
* `Aurora_Skin.xur` holds the *visuals* (the look of buttons, lists, dialogs, gamepad hints…). **View → Show only the selected group / style** previews one visual at a time.
* Aurora's C++ code finds many elements by **Id** and drives scenes via **ClassOverride** and **named frames** (Normal, Focus, TransFrom…). Renaming or deleting those can break features — the editor keeps timeline references in sync when you rename an Id.
* The preview is a close approximation: lists, cover flow, game titles and other runtime data are filled in by Aurora on the console.

## Animating things

Turn on **Animate** in the screen editor's toolbar. The panel under the preview always shows the animation of the item you selected:

* **Play** previews it (following Aurora's Stop / loop markers). Click or drag on the ruler to pick a frame; 60 frames = 1 second.
* **Record**: while it's on, anything you change on the selected item — dragging it in the preview, or changing position, size, rotation, opacity, picture, text or colours on the right — becomes a *keyframe* at the current frame instead of a permanent change. Pick another frame and change it again to make it move between the two.
* **Keys** are the diamonds: drag them to change timing (Ctrl+click selects several), double-click a row to add one, Delete removes them, right-click to choose how it moves to the next key (steady, ease in/out, or jump). Click a key to type exact values underneath.
* **Add effect** gives ready-made animations: fade in/out, slide in, pop in (play once when the screen opens) and pulse, spin, blink, float, swing (loop forever). Effects are added in a small group around the item so the screen's own transitions keep working; *Remove effects added here* takes them off again.
* **Animated picture (GIF)**: select a picture, pick a `.gif`. The Xbox can't play GIFs, so each frame is saved as a PNG in the skin and the picture swaps through them in a loop at the GIF's speed. Options: fewer frames, shrink to the picture's size (memory estimate shown), apply to other pictures showing the same image (e.g. both speakers), delete the old pictures.
* Markers (the flags on the ruler) are Aurora's named frames — right-click the ruler to add *Stop here / Play / Loop back*, or right-click a flag to rename, move or delete it. Aurora's code plays some markers by name (Normal, TransFrom…), keep those names.
* The full table of keyframe values is still there in the **Table (advanced)** tab.

## CoverFlow layouts (.cfljson)

How the game covers are arranged isn't part of the skin: it's a CoverFlow layout file in `Aurora\Media\Layouts` on the console. Open the editor from the Home page (**CoverFlow layout** card) or **Tools → CoverFlow layout editor**.

* **Open layout…** a `.cfljson` (copy one from your Xbox), or **New** for a simple starting layout.
* Pick a **View**: browsing, flipped (game details), zoomed in/out, tilting while scrolling, the start position, refreshing. Each view has its own settings on the right: the selected cover, the covers to the left and right (first position, step to the next, turn, bend across the row, size), camera, reflection, light, extra rows, floor grid and wobble. Angles are shown in degrees.
* The preview uses the open skin's case model, case texture and wallpaper, with colourful demo covers. It's an approximation of Aurora's renderer for judging the shape — check the result on the console.
* **Tools** can copy one view's settings to another, mirror the left side onto the right, or reset a view. Undo/Redo work inside the editor.
* **Save**, then copy the `.cfljson` to `Aurora\Media\Layouts` and choose it in Aurora. Settings the editor doesn't show are kept as they were.

## Notes & limits

* Scenes: XUR version 5 (what Aurora uses). Class definitions for standard XUI plus Aurora's custom classes (XuiMarqueePresenter, XuiAnimEvent, XuiAvatarPresenter, XuiVideoPresenter) are built in. Unknown classes from future Aurora versions are reverse-engineered from the file automatically so the scene still opens and saves losslessly (their properties show as `UnknownN`). You can also drop XuiTool XML extension files into an `Extensions` folder next to the exe.
* Unmodified files are written back byte-for-byte; the whole Reggae test skin round-trips identically.
* Coverflow textures keep their size and format when replaced (the case UV layout depends on it).
* OBJ import: name the materials/groups `CaseTexture` and `CoverTexture` (as exported). Up to 65 535 vertices.
* Aurora's stock `segoe*_r.ttf` files are stripped Xbox fonts that Windows can't load; the font preview uses the installed Segoe UI instead. Your own TTFs preview as-is.

## Credits

* XUI base class definitions (`XuiElements.xml`) come from [XUIHelper](https://github.com/SGCSam/XUIHelper) by SGCSam (GPLv3, see `LICENSE-XUIHelper.txt`); Aurora class definitions (`AuroraElements.xml`) from Team Phoenix's AuroraElements XUI extension. Because of the GPLv3 data file, distribute modified builds under GPLv3-compatible terms.
* StbImageSharp / StbImageWriteSharp (public domain / MIT), NAudio (MIT).

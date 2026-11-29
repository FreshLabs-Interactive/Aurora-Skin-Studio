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
2. The **Home** page asks *"What do you want to change?"* — click a card: Backgrounds, Music, Colors, Name & preview, Loading screen, Buttons & controls, Icons, Fonts, Game case art / shape, Screens & layout, Check for problems, etc.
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
* Animations belong to the **parent** element: turn on **Animation** in the toolbar, then select a parent to see its timelines (bottom panel). Use the frame slider or **Play** to preview; **Go to** jumps to named frames. Keyframes are editable in the grid.
* `Aurora_Skin.xur` holds the *visuals* (the look of buttons, lists, dialogs, gamepad hints…). **View → Show only the selected group / style** previews one visual at a time.
* Aurora's C++ code finds many elements by **Id** and drives scenes via **ClassOverride** and **named frames** (Normal, Focus, TransFrom…). Renaming or deleting those can break features — the editor keeps timeline references in sync when you rename an Id.
* The preview is a close approximation: lists, cover flow, game titles and other runtime data are filled in by Aurora on the console.

## Notes & limits

* Scenes: XUR version 5 (what Aurora uses). Class definitions for standard XUI plus Aurora's custom classes (XuiMarqueePresenter, XuiAnimEvent, XuiAvatarPresenter, XuiVideoPresenter) are built in. Unknown classes from future Aurora versions are reverse-engineered from the file automatically so the scene still opens and saves losslessly (their properties show as `UnknownN`). You can also drop XuiTool XML extension files into an `Extensions` folder next to the exe.
* Unmodified files are written back byte-for-byte; the whole Reggae test skin round-trips identically.
* Coverflow textures keep their size and format when replaced (the case UV layout depends on it).
* OBJ import: name the materials/groups `CaseTexture` and `CoverTexture` (as exported). Up to 65 535 vertices.
* Aurora's stock `segoe*_r.ttf` files are stripped Xbox fonts that Windows can't load; the font preview uses the installed Segoe UI instead. Your own TTFs preview as-is.

## Credits

* XUI base class definitions (`XuiElements.xml`) come from [XUIHelper](https://github.com/SGCSam/XUIHelper) by SGCSam (GPLv3, see `LICENSE-XUIHelper.txt`); Aurora class definitions (`AuroraElements.xml`) from Team Phoenix's AuroraElements XUI extension. Because of the GPLv3 data file, distribute modified builds under GPLv3-compatible terms.
* StbImageSharp / StbImageWriteSharp (public domain / MIT), NAudio (MIT).

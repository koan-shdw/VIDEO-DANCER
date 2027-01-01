# Video Dancer

<p align="center"><b>The dream offline AI video editor.</b> Free, for Windows and Mac.</p>
<p align="center">
  <a href="https://github.com/koan-shdw/video-dancer/releases/latest/download/VideoDancer-Windows-Setup.exe">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/buttons/download-windows-dark.svg">
      <img src=".github/buttons/download-windows-light.svg" alt="Download for Windows" height="64">
    </picture>
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/koan-shdw/video-dancer/releases/latest/download/VideoDancer-Mac.dmg">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/buttons/download-mac-dark.svg">
      <img src=".github/buttons/download-mac-light.svg" alt="Download for Mac" height="64">
    </picture>
  </a>
</p>
<p align="center"><a href="https://www.shdw.work">shdw.work</a> · <a href="../../releases">every version</a> · <a href="AI-MANUAL.md">AI manual</a> · <a href="EULA.md">licence</a></p>

![Video Dancer](docs/img/hero.jpg)


An offline editor for AI video, built around the best possible workflow. The goal is to cut the number of generations you need by giving you granular control over your inputs. You block your shots out on a timeline as a storyboard, then turn that storyboard straight into video. And when a render is *almost* right, you don't re-roll it. You edit it with words (vid2vid) and keep every version.

It's a roll of the dice. That's the number one problem with generative art. So how can we get more granular control over the process? How can we reduce the cost of getting the render we envisioned?

Let's start by tackling the biggest headache: managing references. In tools like Higgsfield you fight one bloated shared library that's a pain to swap references in mid-flow. Here, every project gets its own library, and @-mentioning an image drops it straight into your prompt and the upload queue.

Local-first. Your files, your disk. And every way to render, side by side in one dropdown:

- **Seedance 2 and 2.5** through fal, ByteDance's own ModelArk, Astria, or your **Bridge logins** (Higgsfield, Runway, Magnific, Pika: sign into the account, renders spend its subscription credits, no API key). Plus **Gemini Omni Flash 1.2** straight from Google on your own key, and **MAGI-2** on your Sand AI key or your Higgsfield account, and **HappyWan** on fal, Venice, a Higgsfield API key or your Higgsfield account, and **Kling 4.5 Preview** on your Kling account or Kling API key, fal, Venice or Higgsfield, and Meta's **Muse Video 2** on fal, Venice, a Higgsfield API key or your Higgsfield account.
- **MiniMax H3 locally**, free on your own NVIDIA GPU, sound included, with a live **lora shelf**: browse Civitai, pull the H3 loras published on Hugging Face, drop in your own files, stack them with strength sliders. Point it at a folder of your own H3 models and each one is a size in Clip Gen.
- **Krea 2 locally**, image generation on the same GPU: two refs (scene and subject), a LoRA stack, a sidebar that reads your LoRA folders and browses Civitai, and a PNG reader that lifts the prompt and LoRAs out of any Comfy render.
- **Bridge (auto)** spends from whichever of your logged-in accounts holds the most credit, and the Bridge panel shows the whole pool: every account's balance, one stacked bar, estimated render minutes.
- The **Co-Director**, a Claude copilot that writes fields with you, drives the cut, and even answers suppliers' questions mid-render so the queue never stalls on a chatbot.

**Free.** Download it from [shdw.work](https://www.shdw.work) or the buttons above.

## AI Manual

Don't read the manual. Talk to it. **[Download AI-MANUAL.md](AI-MANUAL.md)** (right-click → save
as), attach it to Claude, ChatGPT, or any AI chat, and that AI becomes Video Dancer's living
manual: ask it anything. "Walk me through my first clip", "how do I set up the Claude Code
bridge", "why is my block playing the wrong take". It answers step by step from the real
documentation. Everything below is in it, from install to export.

---

## Library

![the Library](docs/img/library.jpg)


Every project gets its own image and music library. @-mention an image and it flows into your prompt and the upload queue at the same time.

- **Tabs**: one row of tabs over the grid, one per file type, each with its count. Click a tab to open it, Ctrl-click to add or drop one, Shift-click to open every tab between. Open tabs share one scroll, each under its own heading. Drag a tab to move it. The panel remembers the tabs you left open.
- **Import images**: use the file picker or drop files straight from your desktop (jpeg, png, webp, gif, bmp, avif).
- **Paste, drag in, double-click**: Ctrl+V pastes a screen grab, images drag in straight from a browser, and double-clicking empty space opens the import window.
- **Import music**: same two ways (mp3, wav, m4a, aac, ogg, flac).
- **New image (AI)**: opens the Image Editor to generate one from scratch.
- **Drag to slots**: drag any image tile onto a clip's reference, start, or end slot.
- **Drag to folders**: drag images or clips into a folder to organize them.
- **Double-click to edit**: opens the image in the Image Editor.
- **Right-click menu**: edit with AI, **make image** (a new Image Gen card filled from the image’s own recipe, its PNG settings or its Image Editor prompt; with none, the Co-Director offers to write it), rename the @title (it checks for collisions), duplicate, **export as…**, disable, or delete. Deleting an image that a clip uses warns you first, and the file stays on disk.
- **Act on the selection**: Ctrl/Shift-select items across Bin and Library, then right-click a selected item. **Delete N selected** removes the whole selection with one confirmation and one Undo. Source files stay on disk; the menu only offers actions that fit the selection.
- **Disable**: right-click an item and disable it. It dims and leaves the pickers, and nothing that already uses it changes. Enable brings it back. Works in the Bin too.
- **Export as**: right-click any image, video, music track or take, pick a format and where it saves.
- **Arrow keys**: step through the tiles, each one previewing as you land. Takes rows work the same way.
- **Dynamic stills**: frame-grabbed "live frame" stills re-extract themselves when the source clip is trimmed, sliced, or has its take changed.
- **Music rows**: every track shows its real duration in timecode, with a hint to drag it onto the timeline's audio lane.
- **Rename or delete music**: right-click a track. Deleting clears its timeline binding and leaves the file on disk.
- **Thumbnail zoom**: a slider in the header, or ctrl+scroll anywhere over the panel, resizes every tile Explorer-style. The size sticks across restarts.
- **Watch folder**: point the app at any external folder (Comfy's outputs, your downloads) and its newest images appear in a dedicated, self-refreshing **Watched** panel (dock it wherever). Nothing joins the project until you drag it in: drop on the Library to import, or straight onto a clip slot to attach. Render in Comfy, alt-tab, it's there. The panel head has **local | civit**: civit lists the images you liked on civitai.com; right-click a tile for its prompt and loras (send to prompt, use or search civit), import it, open it on the site, or send it to the Co-Director for a prompt of his own. Drag and double-click import like local. Click, Ctrl-click, Shift-click and the arrows select tiles; **~** tags the selected for the Co-Director (a ★ marks them, ~ again untags).

---

## Bin

![the Bin](docs/img/bin.png)

Your clips and timelines, laid out as tiles. Drag a clip onto a timeline, double-click to edit, right-click for everything else.

- **Tabs**: one row of tabs over the grid (timelines, clips, sheets, previs and the rest), each with its count. Click a tab to open it, Ctrl-click to add or drop one, Shift-click to open every tab between. Open tabs share one scroll, each under its own heading with its own + button. Drag a tab to move it. The panel remembers the tabs you left open.
- **New clip**: creates an empty storyboard clip.
- **Cards**: every item in the Bin, the Library and the Watched folder is the same card: a picture, the name, and one line about it (takes, shots, length, or how many clips use it). The picture fills its frame, cropped to the middle; the small amber outline in its corner is the shape it really is (hover = the ratio). Very small cards leave the outline out.
- **Clip cards**: the picture is the clip's first reference. A dashed outline means it has no render yet. Edit clips (vid2vid) carry a ⑂ mark.
- **Drag to timeline**: drag a clip tile onto a timeline track to add it.
- **Open or select**: click to select a clip, double-click to open it in Clip Gen (edit clips open in the Video Editor).
- **Right-click a clip**: rename, duplicate, export as, disable, or delete. Delete tells you how many timeline instances it has, and it's undoable.
- **Multiple items**: Ctrl/Shift-select, then right-click a selected tile to act on the selection, including picks in other Bin or Library tabs. One Undo restores a bulk deletion.
- **Export one clip**: right-click → **export as…** saves the keeper take in the format you pick. Or just **alt-drag** the tile onto your desktop or any folder. The file copies out, the original stays in the project.
- **Thumbnail zoom**: the header slider or ctrl+scroll resizes the tiles, same as the Library.
- **Clip details**: a footer shows the selected clip's name, model, duration, take state, seed, and reference titles.
- **Timelines section**: each timeline is a tile showing its name, aspect, and clip count.
- **New timeline**: creates a fresh empty one.
- **Activate or edit a timeline**: click a tile to load it into the Timeline panel, double-click to open the Timeline Editor.
- **Right-click a timeline**: rename, edit settings, duplicate, or delete. Delete confirms if the timeline has clips, and it's undoable.
- **Clone a take here**: drop a take chip onto the Bin to clone it into a new top-level clip.
- **Cross-project import**: pick another project's folder and import its clips through a modal. You get a card grid with select-all and select-none, a running selection count, and badges for storyboard vs rendered and beat count. Renders and references are copied in. The source project is never touched.

---

## Folders

Folders for clips, images, sheets and everything else in the Library and Bin, shown as a row of chips over the grid.

- **Click a chip**: the grid shows that folder, and its subfolders open as a row of chips under it. Ctrl-click adds another folder to the view. Click a lit chip to back out.
- **Nothing lit**: the grid shows everything not in a folder.
- **File things**: drag cards onto a chip. Select several and drag them together.
- **Nest folders**: drag a chip onto another chip. Drop it on the row's empty space to bring it back to the top.
- **New folder**: right-click empty space, or right-click one card for **new folder…** with it inside.
- **Right-click a chip**: rename it, add a subfolder, open it in its own tab, or delete it. Deleting a folder moves its contents up to the parent. Nothing is lost.

---

## Timeline

![the timeline](docs/img/timeline.png)

A real multi-track NLE now: free positioning with gaps, stacked video tracks, always-visible audio, and Premiere-grade editing tools. The storyboard model stays underneath. Every block wears its clip's beat colors, and un-rendered clips still play as their storyboard.

- **Tracks**: multiple video tracks (**+V** adds one, ✕ deletes an empty one), with per-track **mute / solo / lock**. Clips sit at absolute times. Gaps are allowed and export as black; where tracks overlap, the topmost wins.
- **Audio, always visible**: every clip's audio shows as a **linked (blue)** block riding its video on the audio track with the same number: V2's sound sits on A2, and a new video track brings its audio track. Right-click → **unlink audio** frees it in one step as a **free (green)** block with its own position and trims. Audio landing on audio **overwrites** what is under it, the same as video. Blocks under a muted block keep their sound. **+A / −A** manage lanes. Music lanes work like before: drag a track from the Library, trim, waveform on double-click.
- **Linked clips move as one**: drag the audio half and the video comes too. **Delete** removes both halves, **Alt+Delete** only the one you clicked. Slicing a clip cuts its sound with it.
- **Audio keyframes, the Premiere way**: double-click any audio block for the tall volume view. The line is in dB with 0 dB at the middle. Ctrl-click the line adds a keyframe, ctrl-click a keyframe removes it, drag moves it (Shift locks one axis), drag the line between two keyframes to lift both, Delete removes the selected ones. Right-click a keyframe for Linear, Bezier, Auto Bezier, Continuous Bezier, Hold, Ease In or Ease Out; handles drag. The lane header shows ◁ ◇ ▷ while the lane is tall: previous keyframe, add or remove at the playhead, next.
- **Fades are transitions**: select a block and press Ctrl+Shift+D for a one-second Constant Power fade on both edges. Drag a fade's inner edge for length, double-click it to type a length, right-click it for Constant Power, Constant Gain or Exponential. Playback and export trace the same curve.
- **Free drag**: move blocks anywhere, along time or up and down between tracks. Snapping to the playhead and beats (Shift bypasses it, and a flash shows what you snapped to). **Dropping onto other clips overwrites them, Premiere-style**: split, trim, or swallow. Alt-drag duplicates.
- **Group editing**: marquee-drag empty space to select a group, drag any selected block to move them all. **A** arms select-forward: click a clip to grab it and everything after it on every track.
- **Gaps are objects**: click the space between clips to select the gap. **Del** closes it and ripples every channel left. Right-click empty track space for **paste here** and **close gap**.
- **Copy, cut and paste**: **Ctrl+C** / **Ctrl+X** copy or cut the selected block: video, audio or score, and a linked clip goes as one. **Ctrl+V** pastes at the playhead on the block's own track and overwrites what is there; **Ctrl+Shift+V** inserts instead and pushes everything after it right. Right-click empty track space for **paste here**.
- **Trim**: drag either edge (source-accurate, speed-aware). An **end trim ripples**: everything after it follows the edge so the sequence stays flush (Alt = leave the gap). **Ctrl on a flush edge = rolling trim**: the join slides, both neighbors adjust.
- **Slice**: **C** arms the razor (click any clip, audio or score block to cut), **Ctrl+K** cuts at the playhead instantly, the selected block first.
- **Per-block extras** (right-click): frame stills to the Library, **cross-dissolve…**, **speed 0.25–4×** (Ctrl+R opens Clip Speed / Duration on the selection), unlink audio, edit with AI, remove or **ripple delete**.
- **Effects**: right-click a block → **✦ effects…**, or Window → Effects. Each block carries an ordered stack: transform, flipping, grid, lens blur, air, push, colour, scan lines, tracking roll, vhs glow, chroma bleed, chroma shift, tape noise, dropouts, jitter, head switching, colour degrade, ink outlines, motion echo, depth fog, depth slit-scan, datamosh and film grain. Every effect has its own **mask** row: off, subject (AI) or depth (AI). **Film grain** rebuilds the picture from the grain of a real film **stock** (15 of them) on a film **format**, Super 8 to IMAX: a smaller format gives bigger grain and a softer picture. The mask section's **depth model** row picks what makes the depth: Depth Anything V2, or **Iris-Z small** on your own NVIDIA GPU at 512 or 1024, and **↻ again** remakes a depth pass with the pick. Six have a **look** slider that runs from the first look to the newest. The **depth range** box sets every depth choice over the depth at the playhead: drag the ends and soft edges, set it from the subject or a click in the Monitor, and check it with the heat map. The **effect stacks** dropdown at the top saves a block's effects under a name and puts them on another block. The Timeline Monitor and the export draw the same chain.
- **Dissolves you can drag**: drag the small marker at a cut to create a centered cross-dissolve. Its labeled block has two draggable edges and a cut line. Double-click for exact duration and Center, Start or End at cut. Stripes mean unused source footage has run out and edge frames repeat. Both shots otherwise keep moving, with effects intact. Delete removes the focused transition; Escape cancels a drag. The toolbar and right-click dialog also apply dissolves to selected clips. Clip positions stay fixed; audio fades are separate.
- **Markers and range**: **M** drops a marker at the playhead (right-click to name, recolor, remove). **I / O** set an in/out range: playback loops it, export renders just that window.
- **Navigation**: wheel pans, **Ctrl+wheel zooms at the cursor**, `-` / `=` / `\` zoom out / in / fit, **J/K/L** shuttle (J plays backward, each press faster, up to 8×), ←/→ step the playhead a frame (Shift = 5), ↑/↓ jump to the previous / next cut, `,` / `.` nudge the selected block a frame (Shift = 5), Q / W ripple-trim the clip under the playhead to it, autoscroll follows playback.
- **Smooth playback**: a double-buffered engine preloads every cut. No stray frames between blocks. Safe-area guides (⛶) and a second-display mirror (🖥) on the toolbar.
- **Per-block take picker**: choose which take (or **S-B**, the live storyboard) this exact slot plays, without changing other copies of the clip.
- **Dynamic vs pinned blocks**: drag a clip down and the block follows the ★ keeper: pick another take in Clip Gen and the shot swaps live, marked by a dotted amber ring and a ★ on its take label. Drag a take card down and the block pins to that take for good, named `KATA - take 3`. The per-block picker pins any block after the fact.
- **Storyboard blocks**: a clip with no render shows a dashed outline plus its beat reference images and colored beat bands, so an un-generated sequence still reads, plays, and exports as a storyboard.
- **Mute all or mute music**: one button silences every clip's audio, another silences the music lane, for both playback and export.

### Frame-grab and Continue

Grab any frame straight to your Library. This is how you continue a shot: feed one clip's last frame into the next clip's start.

- **Grab from the Program Monitor**: save the current timeline frame to the Library, either cropped to the timeline aspect ("as shown") or as the full uncropped frame.
- **Grab from the Clip Preview**: save the current preview frame (full frame) to the Library.
- **Auto-noted**: every grab records its clip, take, and timecode, and confirms it landed in the Library.
- **Dynamic first frame**: capture a clip's first frame as a Library still that re-extracts itself when the clip is trimmed, sliced, or has its take changed.
- **Dynamic last frame**: capture the ideal next-clip start frame. When you slice the clip, it follows the right half automatically.
- **Live reconcile**: changed dynamic stills re-extract after a short delay. Frozen ones are kept even when their source is gone.

### Colour

Premiere's Lumetri Color in its own **Colour** panel. Right-click a block → **colour…**, Window → Colour, or **open** on a colour row in the Effects panel. The panel follows the selected block, nest blocks and storyboard blocks included.

- **Sections**: basic correction, creative, curves, colour wheels & match, hsl secondary and vignette, in Premiere's order, each with its on box and ↺. The slider ranges are Premiere's, read from its Effect Controls.
- **Instances**: the header's dropdown lists the block's colour entries, with **＋ add colour** and **rename…**; on/off and **↺ all** beside it. The first touch of a control adds the entry.
- **Typed values**: click a slider's number, type, Enter commits, Esc cancels. The Effects panel's sliders type too.
- **Input LUT and look**: both dropdowns list the `.cube` files in the LUT folder (`Data\luts`); **browse…** copies one in. A project keeps the file name only. A name missing from the folder shows as missing, and the grade draws without it.
- **Look preview**: the Monitor's frame through one look. ‹ › step through the looks, a click applies the one shown, the grip resizes it.
- **Our looks**: fourteen looks come with the app, five film stocks and nine styles. Each start copies any the LUT folder does not have, never over a file of the same name. The Look dropdown lists them first under **video dancer**, then your own files. A look you delete stays gone.
- **Auto**: sets temperature, tint, exposure, contrast, highlights, shadows, whites, blacks and saturation from the frame in the Monitor. **Intensity** scales them, **reset** clears them.
- **Eyedroppers**: white balance, the hsl key (set ＋ −) and the five hue curves. Press one, then click the Timeline Monitor's picture. Ctrl+click samples a larger patch; Esc cancels.
- **HSL secondary**: the H, S and L bars key a colour (top triangles set the range, bottom triangles its soft edges); denoise and blur refine the key; a wheel, temperature, tint, contrast, sharpen and saturation correct inside it. The mask view shows the key in the Monitor only. The export renders the picture.
- **Comparison view**: ◧ on the Timeline Monitor (or **comparison view** in the panel) shows a reference frame beside the live picture, or split across it, vertical or horizontal. The bar under the picture moves the reference: ◀ ▶ to the cuts, the scrub bar, **this frame**. ⇄ swaps the sides. Drag the split line; double-click it for the middle. The reference is drawn the way the export draws it, without the grade open in the Colour panel (tag **before**). **apply to reference** puts that grade on it as it is now and holds it there (tag **reference**), so your next changes show on the live picture only. **↺** takes it off, and moving the reference starts it without the grade again. A block whose grade is not open shows as it is.
- **Apply match**: with the comparison view on, sets the three colour wheels and the basic saturation so the block matches the reference frame.
- **Face detection** (ticked by default, like Premiere): apply match first finds the faces in the reference and in the block's frame, and a pixel inside a face counts three times in the match. A toast says how many faces it found in each. Unticked, the whole frame counts the same. The face model is YuNet (OpenCV Zoo, MIT, ~230 KB) in the Models card; while it is not on disk the button reads **apply match · downloads face model first (~230 KB)**. If the model fails to load, the match runs without faces and the toast says why.
- **The ≡ menu**: **copy grade** and **paste grade** (onto any block's open instance, or as a new one), **save preset…** and **apply preset** (presets live in `Data\colour-presets`), **export .cube…** and **scopes**. Export .cube writes basic correction, creative, curves and the colour wheels as a 33-point `.cube` into the LUT folder. Sharpen, hsl secondary and vignette stay out: a LUT cannot hold them.
- **Scopes**: Window → Scopes, or ≡ → scopes. The histogram of the Timeline Monitor's picture: levels 0 to 255 up the side, the pixel count at each level to the right; red, green and blue fills and the luma line, each switched by its box. It follows seeks, playback and every grade change.
- **Export**: the file renders the same chain as the Monitor, graded storyboard stills included.

---

## PREVIS

- Block a shot in grey 3D before you spend a gen: stand-in actors, real cameras, keys on one clock, shots and multicam cuts. The gen paints the look.
- The Bin has a **PREVIS** tab: make a new previs there. Drag the whole previs onto the timeline as one block, or drag a single shot out.
- Double-click a previs block: the studio opens at that moment. The Timeline Monitor plays the block live from its scene; an empty clip shows its previs underneath, in the Monitor and in export.
- A Clip Gen over a previs offers that slice as its video ref: **previs available** adds it in one click, or the VID row’s **＋ previs** box picks any previs. The previs sets the clip’s length and shape.
- The studio: one tool row over the views (move, turn, scale, frame, the snaps, clay), views on the left with the shot camera inset, a side bar listing elements, cameras and shots, the inspector with a keyframe list, and the strip on the timeline’s grammar (a track per camera and keyed element). Panes split, join, swap and resize, any pane shows any view, and your own layouts save (one can be the default).
- Working in a view: **Tab** searches and adds at the pointer, a drag on empty space box-selects, right-click opens menus. Each view’s overlay list picks what it shows: every camera’s path, and **names: every one | the selected**.
- **Camera only**: an element’s inspector opens with **where it shows: everywhere | camera only**. Camera only is a wireframe in the work views that clicks pass through (a roof you work under), and solid on camera, in the bake and on the cards. Its side bar row carries a box mark.
- Keys: set them on the strip and move, copy or delete them there. Drag a path’s points and an actor’s body in the perspective view. Press **?** for the shortcuts card.
- Shots keep the take grammar (flag, colour, disable); the padlock stops every way of moving the shot camera. **Coverage** adds a master, two singles and two overs on two selected subjects in one go.
- **Export** from the strip: the animatic, storyboard sheets (PDF) or the shot list (CSV). For a model or another tool: the selected shot’s **camera path** (JSON) and, in a reshoot, the capture as a **3D reference** (a splat file a frame with its depth video).
- **Cards**: a posed still for each camera run, on pages of up to six, sent as storyboard pages instead of the grey video. Clip Gen’s **CARDS** row keeps every version and sends the newest. Stand-ins dress from a character sheet, figures take colours, and a panel key in the prompt says who is who.
- **Cards, video or depth**: every previs take gets a depth video, and Clip Gen sends a previs as **cards | video | depth**. A reshoot whose camera stood still adds **clay** (see below).
- **Grey clay, at a detail level**: what a previs sends is plain grey with contact shading, whatever colours the scene was built in; characters and stand-ins that carry a label (a **stands for** and a colour) keep theirs. The tool row’s **sends** switch (grey clay | colour) is per previs. **detail** is per shot: **fine** draws every part, **medium** leaves out facade detail, **coarse** keeps only the big masses and roofs. The work views keep the built colours and every part; the camera views show what goes out.
- **Scene check**: measured in the bake. The whole list sits in the studio’s Inspector, and Clip Gen’s preflight names the camera’s faults. An element set to **effect** is left out of the check.
- Each card keeps its time and its camera line (`CAM FACING SE | 35 mm | 1.6 m eye level`). Before a render, the preflight says when the cards and the beats disagree. Redraw a set drawn before 0.35.0 to add them.
- North and east: the studio floor shows N, E, S and W in the work views, with the grid. Send a compass plate (see Sheet Gen) with the cards and the prompt names the plate view behind each card.
- The Co-Director reads and edits a previs scene with you, builds one from your words, draws its cards and lays it on the PREVIS track under its clip. Send to project carries a previs; export and gens wait for shots still baking.
- **Reshoot**: film a video again with new cameras. Right-click a video in the Library, a clip in the Bin, a take or a timeline block → **reshoot**, or drop a video on the studio. The app reads how far every pixel is and where the lens was, free on your own NVIDIA GPU, and opens the video as a previs that holds it as a **capture**. One reshoot takes up to 160 frames; a longer video asks which part. Its two models download from the Models card’s **Reshoot** row (1.2 GB).
- **In a reshoot**: add cameras, key them and cut shots as in any previs. The capture has its own inspector, and its picture runs along its row on the strip. A camera that keeps on or rides the capture picks **its part**: the subject, or the original lens. The **pick** tool sets an orbit’s or a crane’s pivot, or what is sharp, from a click on the scene in any view.
- **Look: footage | clay**: on the capture’s inspector. Clay shows the same scene as a clean grey set: the place closed behind the people, the people as clay, grey where the lens saw nothing. It is built once per capture, the first time in a few minutes, and only for a camera that stood still. It changes what the studio shows, not what a clip sends.
- **Blank areas**: what the original lens never saw is black from a new camera. A camera view’s bar says how much of the frame is blank at the playhead, a switch hatches it, and the shot’s check has the line and a graph (a click jumps there).
- **A reshoot in Clip Gen**: the new camera goes as `@video1` and the original as `@video2`, cut to the same moments, with a line that asks for the camera from the first and the people, the place and the light from the second. It starts as its **depth pass**; the pair’s switch sends its picture or its cards instead. Your own videos start at `@video3`. Where two videos do not fit the engine, the take goes alone and the line says why.
- **Grey clay in Clip Gen**: a reshoot whose camera stood still can go as its **clay**. `@video1` is the grey clay filmed by your new camera, `@video2` the original, the original’s first and last frame join the pictures, and the prompt says the clay is only for the camera and the layout and asks for full colour, never grey. On HappyWan and Seedance 2.5 it starts on clay. On every other model that takes a video, **clay** is one click on the pair’s switch, and the switch and the line say it is not tested there. Video or depth takes the clay and the two pictures off again (they stay in the Library); a clay clip keeps its clay when you change the model. A camera that moves gets no clay.
- **still → Image Edit**: first in a camera view’s menu in a reshoot. The frame at the playhead lands in the Library and opens in the Image Editor with a line that asks for the black areas to be painted. A **blank** switch hatches them over the picture.

---

## Subtitles

- The Bin has a **SUBTITLES** tab: make a subtitle there, rename it, copy it, put it in folders.
- The **SUB** track sits above the video rows. Drop a subtitle on a clip and it covers that clip (no clip: 10 s); it overwrites what it lands on. Drag to move, pull the edges to trim, click to select (Del removes). Its 👁 hides the subtitles on the Monitor, its padlock locks the row.
- Double-click a SUB block or the Bin tile: the **Subtitle** panel opens. Two languages, a style card for each (font, size, colour, opacity, outline, weight; link 1 + 2 to change both), top or bottom with its height, the second language above or below, and every line with its start and end. The Timeline Monitor shows the subtitles live. Its sections (listen, languages, the style cards, position, lines) fold: click a title or its arrow.
- **listen**: pick a model (ElevenLabs Scribe, $0.22 an hour; Gemini, about $0.10; Whisper large v3 on fal, about $0.04) and press listen. The Queue renders the stretch under each block without the score, the model hears the dialogue, and the lines come back with their times. A block’s hatched stretches have not been heard yet: **listen to the new part** hears only those and keeps every line already there.
- **translate**, under the languages: picks the model that translates, from every model on every engine you can reach (a saved key or a logged-in CLI). It starts on your Co-Director’s model and goes back to it when the app restarts.
- After a listen, each language that was not the one heard fills its empty lines through **translate**, in one undo step. Lines that already have text stay. If it fails, the lines stay empty and a note says why; a missing key opens the key setup.
- **make** beside a language: the spoken language gets what was heard; any other language is translated line by line through the model in **translate**, times kept.

---

## Clip Gen (the model interface)

![Clip Gen](docs/img/clipgen.png)


Open a single clip to build and generate it. Set the model, mode, and output, write the prompt, attach references, and render. Everything about making one shot lives here: its prompt and beats, the model it runs on, and every take it produces.

- **Name your clip**: commits to the Bin on blur or Enter.
- **New clip**: starts a fresh storyboard clip and carries over whatever you'd already typed instead of throwing it away.
- **Uncommitted warning**: an amber banner reminds you when the form isn't saved to the Bin yet.
- **Setup**: model, render mode, duration, resolution, aspect ratio, and the audio toggle, in one collapsible block.
- **Model**: pick from the registered engines. Switching keeps your inputs, and any value not in the new engine's list stays selectable.
- **Mode (ref2v or i2v)**: switch between reference-to-video and image-to-video. Modes a model doesn't support are greyed out, and your images carry across the switch (the first reference becomes the start frame, and back again).
- **Output controls**: duration, resolution, and aspect come from the model's real capability list. An "auto" duration is treated as 5 seconds and flagged.
- **Generate audio**: toggle native audio, or it forces on and reads "audio: always on" for models that require it.
- **Rewrite**: a switch beside the seed. On, MAGI-2 on Sand AI rewrites your prompt before it renders; off sends your words exactly. It is greyed, with the reason, on every other model.
- **Freeform prompt**: a resizable box that detects @mentions, collects @-titled references for you, and accepts dropped images and take chips.
- **@mention autocomplete**: type "@" for up to eight matching Library titles. Pick one to insert it and add it as a reference.
- **Drag an image into the prompt**: drops the @title at your cursor and adds the reference.
- **References (ref2v)**: add up to the model's maximum, with a count and an over-limit warning. A yellow outline warns when a reference isn't @-mentioned in the prompt. Clear a reference and its @title is stripped from the prompt too.
- **Frames (i2v)**: assign a required start frame and an optional end frame. The end frame is kept but greyed out when the model doesn't support it.
- **Structured fields**: expand to edit Scene, Character, and Production fields, with a live read-only YAML preview of exactly what gets sent.
- **Link another clip's prompt**: splice a second clip's live prompt before or after yours. Flip the order, unlink, or double-click the chip to jump to that clip. It tells you if the linked clip is removed.
- **Per-field links**: inherit a single Scene or Production field from another clip. Hover to preview, click to open the source.
- **Validation and lint**: red errors block the render. Amber warnings and content lint advise without blocking.
- **Render footer**: an always-visible Render button reading "adds a take" or "new clip", with the model name and a live cost estimate. It's blocked while there are errors, with a tooltip telling you what to fix.
- **Cost estimate**: a running price from the resolution's per-second rate times duration, with a tooltip breakdown.
- **Status bar**: a single line of lifecycle state, red on error.
- **Image picker**: a full-screen Library picker scoped to whichever slot you're filling, with a shortcut to import a new file.
- **Inline preview**: a built-in player that loops the current take (muted by default), with play, pause, mute, and a fullscreen view.

### Beats and structured prompts

Storyboard a shot beat by beat on a small timeline, then let it compile into clean YAML. This is the granular control that cuts your generation count, because Seedance performs best when you script its timing.

- **Beats bar**: colored segments sized to their length, on an eight-color cycle. An empty bar says "click to add a beat".
- **Add or remove beats**: click empty space or the add button to append a 3-second shot. Remove the selected beat with its delete button.
- **Select and edit**: click to select, double-click to open the field editor.
- **Reorder**: drag beats into a new order, with a drop marker.
- **Resize**: drag a boundary to redistribute length between neighbors (minimum 0.25 seconds, snapping to 0.25).
- **Overflow warning**: the bar and counter turn red when your beats run past the clip duration.
- **Auto-time**: keep beats filling the full duration. Each holds its share as the duration changes, and the last beat takes up any remainder.
- **Playhead**: a line tracks playback across the beats.
- **Per-beat fields**: name, start and end timecodes (read-only), length, plus Camera (with a word-count lint that flags over 20), Action, Lighting, Dialogue, VFX, Reaction, and SFX.
- **Auto reference image**: a beat's @-mentioned reference shows as a thumbnail above its camera field.
- **Beat reference graphic**: attach an image to a beat *without* @-mentioning it. It rides along as a general reference the model receives, but never pollutes the prompt text. Make beats straight from Library images and each image becomes its beat's graphic automatically.
- **Storyboard face (S-B)**: pick which reference represents the clip visually. It's what storyboard blocks and monitors show for that clip.
- **@mentions in beats**: Camera, Action, and Lighting all support @mention autocomplete, and @-titled references get added to the clip automatically.
- **Restore from a take**: drop a take chip on the beats to bring back a prior layout, rescaled to the current duration.
- **Scene fields**: title, reference handling (the poses to avoid), style, visual feel.
- **Character cards**: add named characters with a reference label and base, features, and physics fields. Each becomes its own YAML key.
- **Char sheets**: define a character ONCE (an image plus its description) as a **char sheet** in the Bin, then live-link any clip's character fields to it. Change the sheet, every linked clip follows. Sheets edit in their own docked panel:

  ![char sheet](docs/img/charsheet.png)

- **Character links**: character fields can also live-link to another clip's character, per-field, with optional override text added after the linked text. Double-click a link chip to take the field over: its text drops in for editing and the field replaces the link; click the faded chip to link back up (the field clears).
- **Style Sheet**: project-wide style blocks (master look, production notes, lighting…) built in the Style Sheet panel and pinned into every prompt.
- **Production fields**: avoid (required), audio design, overall lighting, critical constraint, subtext.
- **Field linking**: link any Scene or Production field to a project style or another clip to inherit its value, with hover preview. Double-click a chip to take the field over (same gesture as character links); right-click opens the source.
- **YAML assembly**: the freeform prompt and structured fields merge into valid YAML. Characters, the cinematic storyboard, and production notes each get their own block, and empty fields are dropped. The preview is selectable, and Ctrl+F over it opens a find bar with match count and prev/next.
- **Content lint**: flags a camera line over 20 words, beats that don't sum to the duration, an empty "avoid" when there are beats, images attached but not referenced, and filler words like epic, amazing, beautiful, stunning, and cool.
- **▤ block**: between ＋ beat and auto time. Draws a rough black-and-white storyboard of the beats (one timecoded panel each, silhouette mannequins, arrows for camera and motion), files it under Library → blocking, and attaches it to the clip last as the staging reference: the prompt tells the model to take camera angles and framing from it, never identity or style. Warns first when the beats read like a fight, because a blocking sheet freezes fight motion into held poses.
- **Seedance 2.5 gets prose, not YAML**: on any 2.5 door the same fields compile into the bracketed sections 2.5 was tuned on ([Reference Roles], [Global Setting], [Character Styling], [Core Performance], [Timestamp Storyboard] with [00:00–00:04] lines, [Negative Prompts]). Refs ride as [Image1] on fal and @image1 on the other doors. Seedance 2 keeps its YAML. A 2.5 lint asks for one camera move per beat.

### Rendering

Hit Render and watch it happen: live status all the way from upload to landed take.

- **Render run**: hit Render and the job joins the Queue: references upload, the payload builds, the supplier does its thing, and the mp4 lands in the project's renders folder as a take with a frozen snapshot of the recipe.
- **Live progress**: the Queue panel streams uploading, submitting, rendering, and downloading, forwarding the supplier's own status.
- **Render badge**: the Clip Gen and Queue tabs show a spinner while anything is in flight.
- **Done and error feedback**: a success plays the result inline. A failure shows the real reason in the supplier's own words.
- **Chinese for Seedance and HappyWan**: a Seedance or HappyWan render sends its prompt in Chinese, translated through your Co-Director's route; your English stays the recipe. Clip Gen's generated box has **EN | 中** tabs to see what goes out, and **中 chinese on/off** to send English instead. One switch covers both.
- **Slot-aware results**: a fresh take drops into the exact slot you were editing. A brand-new clip selects itself after the render.
- **Per-model capabilities**: each engine declares its own modes, reference limit, durations, resolutions, aspect ratios, audio behavior, seed support, and pricing, and the editor matches the UI to it. Prompts even compile differently per engine: Seedance gets its YAML, Gemini gets clean prose.
- **Cost-aware**: the per-second price map drives the live estimate.
- **Credit refresh**: your fal balance updates after each render.

### Takes and versioning

Every render is a take. Keep them all, compare them, and pick a keeper, without destroying anything.

![take cards](docs/img/takecards.png)

- **Take cards**: each take is a card: scrubbable thumbnail (hover to scrub), number, keeper ★, engine, real duration, and date. **S-B** (the live storyboard) is always the first card.
- **Curate with right-click**: give a card a **color highlight** (six colors), or **disable** it as a dud. Disabled takes dim everywhere and the automatic keeper fallback skips them. Explicit picks are always honored.
- **Delete a take**: same menu, always warns first. Pinned timeline shots leave with it, dynamic shots hop to the keeper, the file stays on disk, and Ctrl+Z brings it all back.
- **Pick a take**: click a card to select it and load it into the preview, or, on the timeline, assign it to just this slot. Only **~** or right-click → **★ keeper** flags a keeper; Ctrl-click and Shift-click add to the selection. A render that lands is never starred.
- **Drag a card**: onto form fields, the Bin, or the timeline.
- **Restore from a take**: drop a card on a field to restore that field's frozen snapshot, whether that's the prompt, references, or beats. Takes from before snapshots existed will tell you there's nothing to restore.
- **Slot-only warning**: a banner reminds you that a take assignment applies to this slot only when a clip is used in more than one place.
- **Set keeper**: choose which take shows and exports by default.
- **Clone from a take**: make a new clip from a take's snapshot (reusing the file), or drag a card onto the Bin to clone it into a new top-level clip.
- **Smart resolution**: playback picks the slot take, then the keeper, then the latest non-disabled take, then the recipe. Effective duration clamps to a shorter take, and takes show only their own frozen beats.
- **◧ compare**: on a take that was sent a previs video, the take player's **◧ compare** lays that previs over the picture up to a line. Drag on the picture to move it, ← → to nudge it; both play on the take's clock. While it is on, the take drags to the timeline from its T-chip.

---

## Models

Every way to render, side by side in one dropdown. **MODEL** picks the model; **VIA** picks who runs it (fal, ModelArk, Astria, Venice, Sand AI, the Higgsfield API, a Bridge login, or Bridge auto). The via choice is remembered per model, and a pick the app can't honor refuses before a cent moves; it never reroutes on its own.

- **Seedance 2 (fal, ref2v)**: up to nine reference images, plus @video and @audio reference slots.
- **Seedance 2 (fal, i2v)**: a start frame plus an optional end frame.
- **Seedance 2.5 (fal)**: up to 30 reference images, 10 videos and 10 audios (50 files in all), 4 to 30 seconds or auto, 480p to 1080p, no seed. Token-billed: the price shown is worked out from the token rate and assumes 16:9. A **draft** switch renders a cheap 480p draft first; click a draft take and press **Render Full Version**, or right-click it, to render the same video at 1080p. The full version takes the draft's place on that take, in the take list and on every timeline block that plays it; **put back to draft**, on the take's or the block's right-click, shows the draft again.
- **Seedance 2 / 2.5 (ModelArk)**: direct from ByteDance at the official token rate (the price shown is worked out from it and assumes 16:9); 2.5 renders native 30-second clips at 480p to 1080p. Image and audio refs, 10-bit 4K on 2.0; no real human faces in reference images (their policy).
- **Seedance 2 (Astria)**: text-to-video and first/last-frame i2v on Astria plan credits.
- **Seedance 2 / 2.5 (Bridge logins)**: through your Higgsfield, Runway, Magnific or Pika account (see Bridge below).
- **Gemini Omni Flash 1.2 (your Google key)**: text-to-video, ref2v (up to six image refs, and three video refs of three seconds each, one on a clip over 10 seconds), i2v with an optional end frame (on clips of 10 seconds or less). 360p to 4K, 3–15 seconds, audio always on, no seed. It's also the engine behind vid2vid, and it extends a clip by 3 to 10 seconds.
- **MAGI-2 (Sand AI, Higgsfield Bridge, Higgsfield API)**: Sand AI's video model. 4 to 30 seconds at 1080p in 16:9, 9:16, 1:1, 4:3, 3:4 or 21:9, its sound made with the picture. Text-to-video, a start frame with an optional end frame, or references: up to 10 pictures, 5 videos and 5 sounds (20 files in all; a video or a sound of 2 seconds at least, 30 seconds of each kind in all). It reads references by the order sent, so a mention goes out as Image 1, Video 1 or Audio 1. Not proven live yet: the first take on each of the three is the test.
- **MAGI-2's three ways**: on your **Sand AI key**, $0.08 a second, with a seed, the sound switch and the **rewrite** switch, five jobs at once. On your **Higgsfield login** (Bridge), that account's plan credits, one MAGI-2 job at a time, no seed. On a **Higgsfield API key**, $0.08 a second, one job at a time; Higgsfield lists the model as "Contact sales", and a key without it is refused. Sand AI has no cancel: ✕ in the Queue ends the wait, and a job that finishes anyway lands the next time the project opens.
- **HappyWan (fal, Venice, Higgsfield API, Higgsfield Bridge)**: Alibaba's video model after Wan 3.0. 2 to 45 seconds at 480p, 720p or 1080p in 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 or auto, its sound made with the picture, no seed. Text-to-video, a start frame with an optional end frame, or references: up to 50 pictures, 10 videos and 10 sounds (70 files in all; a video or a sound of 2 to 45 seconds, 45 seconds of each kind in all). It takes Seedance 2.5's sectioned prompt and the **中 chinese** switch, and reads references by the order sent, so a mention goes out as Image 1, Video 1 or Audio 1. Every way has a **Prime** row: the same model, faster and dearer.
- **HappyWan's four ways**: on your **fal key**, $0.05, $0.10 or $0.20 a second at 480p, 720p or 1080p (Prime $0.068, $0.14, $0.28), and a video you send is billed by the second too. An **auto** length there lets the model pick up to 45 seconds: the estimate shows the most that can cost, and the ledger records the length that came back. On your **Venice key**, Venice's own quote, shown on the queue row before it submits; media rides inside the request, 25 MB a file. On a **Higgsfield API key**, fal's prices, one job at a time. On your **Higgsfield login** (Bridge), that account's plan credits, with no dollar estimate. A first take has landed on the Higgsfield login; the other three are not proven live yet: the first take on each is the test. A take that comes back smaller than the size you picked says so on its queue row.
- **Kling 4.5 Preview (Kling Bridge, Kling API, fal, Venice, Higgsfield API, Higgsfield Bridge)**: Kling's video model after 4.0. 3 to 45 seconds at 480p or 1080p in 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 or auto, its sound always made with the picture, no seed. Text-to-video, or a start frame with an optional end frame. It takes no reference pictures, except on your **Higgsfield login** (Bridge): up to 6 there, never together with a start or end frame. A **480p** take is a **draft**: within 14 days, click it and press **Render Full Version With Kling**, or right-click it, to render the same video at 1080p, billed again at the 1080p rate. The full version takes the draft's place on that take, in the take list and on every timeline block that plays it; **put back to draft**, on the take's or the block's right-click, shows the draft again (not on Venice, whose 480p is a plain small render). The size dial and the draft switch move together on this model.
- **Kling's six ways**: on your **Kling login** (Bridge), your Kling plan's credits, with no dollar estimate; a free Kling account gets 480p and 10 seconds, and 1080p, longer clips and the draft finish need a paid plan. On your **Kling API key**, $0.049 a second at 480p and $0.197 at 1080p while Kling's launch price holds ($0.066 and $0.246 after); Kling opens this model on its API to select developers for now, so a key may be refused. On your **fal key** and on a **Higgsfield API key**, the same launch prices. On your **Venice key**, Venice's own quote, shown on the queue row before it submits. On your **Higgsfield login** (Bridge), that account's plan credits. Kling has no cancel: ✕ in the Queue ends the wait, and a job that finishes anyway lands the next time the project opens. Not proven live yet: the first take on each of the six is the test.
- **Muse Video 2 (fal, Venice, Higgsfield API, Higgsfield Bridge)**: Meta's video model. 4 to 30 seconds at 720p in 16:9, 9:16, 1:1, 4:3, 3:4 or 21:9 (auto on fal and Venice), its sound always made with the picture, no seed. Text-to-video, or references: up to 20 pictures, 5 videos and 5 sounds, named @Image1, @Video1 and @Audio1 in the words it gets; an @-mention writes that for you. Each video is 4 seconds or longer, 30 seconds of video in all. A start frame on fal and Venice only, and no end frame anywhere. A previs or a grey clay pass goes as a video reference: say what it is for ("follow the camera, positions and timing of @Video1") and what each figure becomes, and set the clip to the previs's own length. About 10 seconds is where it follows a prompt best (Meta's own guide). Celebrities and film characters are refused.
- **Muse Video 2's four ways**: on your **fal key**, $0.08 a second made, and a video you send is billed at the same rate; fal charges half until 1 January 2027, so the estimate reads high until then. On your **Venice key**, Venice's own quote, shown on the queue row before it submits; media rides inside the request, 25 MB a file, and with a video reference the shape is auto, 16:9 or 9:16. On a **Higgsfield API key**, $0.08 a second, $0.16 once a video reference rides. On your **Higgsfield login** (Bridge), that account's plan credits, with no dollar estimate. A first clip has landed on a Higgsfield login: a 10 second dance that followed a grey stand-in clip's moves and camera. The other three are not proven live yet: the first take on each is the test.
- **Models folder**: **change** at the top of the Models card picks where downloads go. It applies on the next start; files already there stay where they are.
- **MiniMax H3 (local)**: the video engine on your own NVIDIA GPU, free, sound included. The Models panel installs everything once: a private Python runtime, the engine and your pick of sizes. Refs, 4 to 15 seconds, an upscale switch, and LoRAs from the same side panel Image Gen uses.
- **H3's own dials**: **attention** (off, sage, sol-attn, or veda: about 2.6x faster, softer faces and smear in fast action, its five settings under it), **turbo 3-step** (a one-pass draft, about 3 minutes for 15 s), **ref video sound** (each ref video sends its own sound), **ref size** (max for likeness, match for speed) and **video vae** (fp16, or int8 at half the size). Veda installs with the speed kernels row; turbo 3-step and the int8 VAE have their own rows. 720p renders at H3's trained 1344x768.
- **Your own MiniMax H3 models**: in the Models panel under MiniMax H3, **choose folder…** points at a folder on your drive. Every MiniMax H3 model file in it (.safetensors, 4 GB and up) is a size in Clip Gen, read where it is: nothing is copied, downloaded or checked. **add file…** copies one file into the app's own H3 folder instead.
- **LTX 2.5 is retired**: it is no longer offered in Clip Gen, Sheet Gen or the Models panel. Takes it made still play. A clip still set to it says so and needs another engine. Files an older version downloaded stay on the drive until you delete them from the one line the Models panel shows for them; they are shared with KOAN.img.
- **Krea 2 (local, image)**: the Models panel's image section installs the official turbo rows (fp8, int8, nvfp4, bf16), the essentials, and Civitai checkpoints; Image Gen renders them on the same bundled engine.
- **MiniMax H3-Image (local, image)**: a second image model on your own NVIDIA GPU, under Krea 2 in the Models panel's image section: three sizes (full bf16, quality int8, small), its VAE, the text encoder it shares with MiniMax H3 (one download for both) and an optional prompt expander. Text to image in Image Gen, edits in the Image Editor. Its licence covers the world except the EU, the UK, South Korea and the USA.
- **Iris-Z small (local, depth)**: a depth model on your own NVIDIA GPU, with its own engine row in the Models panel (about 21 GB in all). It makes the Effects depth pass and **make depth video** on this PC, free. Its weights are under the FLUX Non-Commercial licence.
- **Reshoot (local)**: one Models panel row holding the two models a reshoot runs on, Depth Anything 3 Base and MoGe-2 (1.2 GB). See PREVIS.
- **Pick your local size in the model dropdown**: every installed MiniMax H3 size is its own entry, "MiniMax H3 (full int8)" next to "(pruned int8)". Only what's on disk shows; nothing installed yet and picking the entry opens the Models panel. The pick saves with the clip, and a size you later delete stays visible, falls back down the ladder, and says so in the Queue.
- **The LoRA shelf**: the Models panel's loras section browses Civitai live (search, sort, ★ favorites pinned on top), lists the MiniMax H3 loras published on Hugging Face (new ones appear on their own), and picks up any .safetensors you drop in models/loras/. One click installs, with the same size, hash and weight checks as every model file. Installed loras group by model family with a search box and source filters. Civitai downloads want your Civitai API key (Settings); browsing needs none.
- **Pick loras in Clip Gen**: a "＋ lora" button under the prompt on MiniMax H3 renders. Each pick has its own 0-2 strength slider, picks chain in order, and the mix freezes into the take. A lora's trigger words ride as tap-in chips, and they matter: a style lora without its trigger word barely shows.
- **Honest model downloads**: every file is size- and hash-verified, downloads resume file by file ("resume · 3/5 done · 21 GB left"), failures show a red reason that survives a restart and raise a toast wherever you are.
- **Takes name their model**: hover a take card for the exact size that rendered it, the seed, and the transformer file the engine itself confirmed it loaded.

---

## Bridge

Log in instead of pasting keys. The Bridge panel connects your supplier ACCOUNTS: press login on a row and that supplier's own sign-in page opens in the browser; the app stays signed in afterwards and renders spend that account's subscription credits.

- **Suppliers**: Higgsfield and Runway (proven live), Magnific and Pika (their paid tiers required; the rows say so), Artlist and ElevenLabs (their login goes through the app's own public page; not proven live yet), Morphic (its login goes through the app's own public page) and PromptWise (a PromptWise plan required): sign in only, no models yet, not proven live yet.
- **The pool**: each account's credits in the supplier's own words, one stacked bar of who holds what share, and estimated render minutes at 480/720/1080 (marked est; estimates sharpen as real renders teach real rates).
- **Bridge (auto)**: pick Bridge as the via and the app spends from whichever logged-in account holds the most credit. The Queue names the account it picked.
- **The conversation**: while a Bridge render runs, the app and the supplier talk in faint speech bubbles behind the Queue: the ask, the reply, the job accepted, in plain words.
- **Claude answers questions**: some suppliers reply with a question instead of a render (a preset offer, a billing choice). The Co-Director's Claude answers it, never touching the prompt, the model, or the money. A banner on the panel offers both Claude setups when none is configured.
- **The trust rule**: a render only ever runs on the exact model and supplier picked. Anything the app can't honor refuses before any credit moves.

---

## The Video Editor: change a video with words (vid2vid)

The roll of the dice, tamed. When a take is 90% there, you don't burn money re-rolling the whole shot. You tell it what to change. *"Remove the ball. Keep everything else the same."*

- **Ways in**: hit **⑂** on any take in Clip Gen or on a rendered block on the timeline, or right-click a Library video → **⑂ edit v2v**. The Video Editor opens with that video as the source, and a trimmed block's trims ride in as the edit window.
- **The window**: edits take up to 15 seconds at a time (a HappyWan edit or extend takes 2 to 45, a Muse Video 2 one 4 to 30). The bar under the picture shows the video's frames, with play, mute and timecode on one row. Drag the edges of the amber window to trim it, the middle to slide it. Only the window uploads.
- **Model, via and mode**: Clip Gen's model and via rows, then the mode. **edit** is a frame-true word edit of the window, prompt only (Kling O3 Edit keeps the original audio; call the source @Video1). **extend** adds 3 to 10 seconds to the end (pick the length or leave it on auto), up to 30 seconds in all. **HappyWan** edits and extends too, on fal, Venice or a Higgsfield API key: its edit comes back the same length with its sound made again, and its extend adds 2 to 45 seconds, the new part coming back on its own as its own take. **Muse Video 2** does both the same way on the same three, for a source of 4 to 30 seconds. **lip-sync** re-times the mouths to a voice, no words. **re-gen** sends the source to Seedance as @video1 with the full reference suite, on fal or your Higgsfield Bridge login, or to MAGI-2 as a video reference, on any of its three ways, with MAGI-2's own lengths, size and aspects on the dials. HappyWan and Muse Video 2 re-gen the same way, on any of their four. Switching keeps every input; ones the model can't use grey out.
- **Words work best short**: ending with "Keep everything else the same." protects the rest of the shot.
- **Takes in a sidebar**: every generation is a take card in the **takes** sidebar, the source first, each branch under "from original" or "from T1". Click a card and Generate branches from it. Nothing touches the Bin or Library until you take a result out.
- **Keep a result**: drag its card onto empty Bin space (a new clip), onto a clip card (a new take) or onto the timeline (a new clip at the drop point). Right-click a card for the same bakes, including **bake → Library videos**, where the result can become `@video1` for the next generation.
- **◉ primary** (Library-video sources): right-click a card and the Library entry wears that render, every @video ref follows it, and it reverts to the original anytime.
- **Generate now and ＋ Queue**: pinned at the bottom, the button names the model and the price. Jobs show in the Queue with live status; one already sent to the supplier is rescued after a quit or a crash, one still waiting is offered back as a Queue row.
- **Chain it**: hit ⑂ on an edit's take to edit the edit. Every step keeps its own takes.
- **Cost**: Omni edits about $0.07 per output second at 720p ($0.023 at 360p, $0.10 at 1080p, $0.21 at 4K) plus under a cent per second sent, Kling O3 Edit about $0.17 per output second, shown before you commit.

Omni runs on your Google key, Kling O3 Edit on your fal key. Omni: Voice editing isn't supported by the model, and editing or extending your own uploaded footage is unavailable in the EEA, Switzerland, and the UK (generated video works everywhere).

---

## Co-Director

A conversational copilot that reads your whole project and writes into it, with you in charge of every change.

**Continue after jobs finish.** Co-Director saves a plan showing the work,
models, settings, counts and costs. With **renders** on, review it and send **GO** once (the plan has a **go** button). When
the jobs it is waiting for finish or fail, the app pings it with the results and saved progress.
Co-Director uses its existing tools to inspect the results, decide what comes next and carry
out the plan. The plan display shows progress and failures; **Stop plan** cancels queued work,
requests cancellation of running jobs and keeps completed files.

![co-director](docs/img/codirector.png)

- **One window**: the head says what is happening (speaking, listening, working, waiting for you). The last exchange is at reading size at the bottom, just above the text box, with the chat so far filling the height above it: scroll up for more, **back to now** returns. **⋯** holds type size, compact, wrap up into the brief, ask, voice and microphone, connections and clear conversation.
- **Talk**: one amber bar, one gesture. **Tap** it and it records, your words going into the text box; tap again and they are sent. **Hold** it, talk, and let go: they are sent. **Space** does the same while the Co-Director is the active panel, and **Ctrl+D** from anywhere. **stop** keeps the words in the text box unsent, Esc throws the recording away. It listens through your ElevenLabs key.
- **Send now**: a message sent while it works waits on a QUEUED card and goes when the reply ends. **send now** on the card, or **Ctrl+Enter** in the text box, stops the reply and sends everything waiting at once. What the reply already wrote into the project stays, and the conversation carries on from there.
- **Read along**: with **speak on** each reply is read aloud in a local Kokoro voice, and the piece being read is lit in the text. **Reads aloud**, in the bar under Talk, holds speak, the speed, play again and skip (pause and skip while a reply is read).
- **The pictures with the words**: the images a reply names, the take on the screen and new stills sit with the reply, and the one being read about lights up. Click one to see it large in the panel, step with ← →, compare two, or talk about it.
- **Expanded**: the expand button in the head fills the workspace (Esc puts the layout back) and adds a side column: **In view**, **On the table** and **Still to decide**.
- **It remembers how you left it**: the text box open or folded, speak on or off, and the type size (docked and expanded apart).
- **It sees the project**: clips, beats, references (the actual images), char sheets, styles, plus the field you last clicked ("this one").
- **It writes real fields**: beats, scene/character/production fields, refs, styles land directly in the forms. It can't clobber your storyboard refs: beat graphics and reference lists are protected.
- **You see what it wrote**: wherever it writes text (Clip Gen, Image Gen's prompt, the Style Sheet, the Char Sheet, a Sheet Gen plate, the Score, SFX and Voice cards, subtitle lines, the Assembly outline) its words show in its own colour, phrase by phrase, and yours stay white. What it changed since you last looked wears a **NEW** mark until you click it or type there. Change a phrase and it is yours.
- **It drafts edits for you to press**: ask for an image edit or a video edit and it opens the Image Editor or the Video Editor on that image, take or video with its text in the prompt box, in its colour, marked **NEW**. Nothing is generated until you press Generate. It never writes over your own text in that box without asking. Say **go** and it queues the edit itself.
- **@mention images**: type @ in the chat to hand it a Library image; it looks at the picture, not just the name.
- **Type while it thinks**: queue notes mid-response. All waiting notes are sent together in order as one follow-up after the current reply. Notes arriving during that follow-up form the next batch; individual waiting notes can still be removed.
- **Two engines**: your Anthropic API key by default, or (Settings → Co-Director) a **Claude Code bridge** that drives your own installed Claude Code through your subscription login. The bridge loads its tools up front, so no search round before the first write.
- **Pick the model**: the bridge offers Fable 5.1 (its default), Opus 5.6, Sonnet 5.6, Opus 5.5, Sonnet 5.5, Fable 5, Opus 5, Sonnet 5 and Haiku 4.5 in Settings; the API lane lists the same nine with Sonnet 5.6 recommended. The model chip under Talk (**answers**) names the model in use and opens the model and account card. Opus 5.6 and Sonnet 5.6 need Claude Code 2.1.354 or newer on the bridge. If your Claude Code is too old for a model, the chat says so and **update claude code** runs the update and sends your message again. Settings shows whether Claude Code is logged in, and an expired login is named in plain words.
- **It shows what it read**: in the bar under Talk, after every exchange: rounds, tokens read per round, tokens written. Hover for the split (fresh against cached) and what the prompt was made of. The exact prompt lands in `codir-last-prompt.txt` in the app data folder.
- **Its guides**: twelve markdown files with load toggles (Settings → Co-Director), one per part of the app or per job: codi (who it is and how it works), app (the project and its tools), prompt (how a video model reads), clip (writing a clip and checking it), failures (the misreads it checks before you pay), engines (notes per model family), image, sheets, previs, ideas (the idea engine for loose ideas), reels (carrying on between clips) and learning. A copy you made of an older guide moves to `guides/old-set-2026-12-31` at the first start, so the new text loads; nothing is deleted. **Edit** opens a guide in the app (the Co-Director's ⋯ menu has **guide files…** for the list): read it by section, write in any section, add sections of your own. A guide you wrote in is your version, and an app update is still written into it around your changes, marked so you can see what it wrote. Where you and an update changed the same part, your text stays in use and the page shows both, with **keep mine** and **take the update's**. Every version is kept and any of them can be used again; **Revert** goes back to the app's text. It saves a rule only when you say save; those rules live in their own file, so every update reaches its instructions.
- **It learns from corrections**: every correction goes in a dated log; ask for a review and it proposes which ones become standing rules.
- **Render and cold read**: two switches on the panel’s title bar, beside its name (their icons alone when the panel is narrow; the hover text says the rest). **render** lets it render after your GO. With **cold** on it reads the compiled prompt fresh before a render and flags what the model could get wrong.
- **Readable replies**: bold, lists, tables, headings and code boxes with a copy button, in the panel and the tether. The tool log groups each tool with a count; refusals show in red; its test stills sit under the check that made them.
- **MOODS**: style briefs it puts on. The moods row over the text box has the **moods** button, the names of the moods that are on, and what they add to every message in tokens. The button shows every mood as a button: click = on for this session, right-click → read · edit, this message only, pin to this project, export, share, delete. `#name` in a message = that message only. **manage…** opens the mood window: every mood a card with its switch; a card opens the mood’s page, where you read it, change it and save it. **+ new** makes one on a blank sheet or has the Co-Director interview you and write it; **⇪ install a file…** takes any `.vmd`, skill `.md` or two-file skill zip (a drop on the row does the same); **community** lists what other makers share. One ships: KUNG FU ACTION. It sees every installed mood and can switch one on or off when the work calls for it.
- **Hyperkinetic** (the action director): a switch on the moods row. On, it writes fights and fast action by the Hyperkinetic guide, on whichever video model the clip uses, and opens the guide’s index itself when it needs an entry. Off, it writes action the usual way. The guide and its index are two files; a copy of either in the app data’s `guides` folder takes the place of the built-in one, with no update needed.
- **The Tether** (Shift+D): a small floating window on a string. Park it beside a field, a section title, a beat, a char sheet, a Library image or a Bin clip and that becomes "this one". Drag the ⌖ onto anything to pin; click ⌖ to cut the string. Its box talks to the same conversation: he knows what you are looking at, and writes on your word exactly as in the panel.
- **Many renders, one image gen**: ask for 20 variations of a gen. It lists them, you say go, and they render one after another on that gen, each with its own prompt. Your gen's prompt stays as it was. It also reads the prompt behind every take, your marks on each (every ★, colour, disabled) and looks at the pictures.
- **Lora examples and ~ tags**: it reads a lora's Civitai examples with their prompts and pictures ("remake the samurai ones"). Press **~** on pictures in Watched or a lora's examples and it sees every tagged one, with its prompt, in each message.
- **It watches video**: with a Google AI key, "how's the latest render of KATA?" makes it watch the take with Gemini Flash and answer from what it saw. Without the key it reads still frames and says so.
- **Subtitles**: it reads a subtitle (its languages, where its blocks sit, every line with its times) and writes the text of the lines you name in either language, times kept. One Ctrl+Z undoes it.
- **Review cut…**: review the whole timeline or its marked in/out range from the Timeline's bar, or ask the Co-Director to watch the assembled story. The temporary video includes trims, effects, transitions and mixed audio. Watch defaults to Gemini 3.8 Flash, configurable in Settings → Watch. Google failures can fall back to Claude still frames, clearly labelled **no motion or sound**. This reviews the prepared edit, not live playback glitches.
- **SPND**: the header chip tracks what this project has spent, with a per-render cost breakdown on click. **GEM** beside it shows what the watching has cost.

---

## Queue

Every paid job (renders, video edits and Image Edit runs) lines up and runs one at a time. Stack a night's worth of generations and walk away.

- **Auto-surfaces**: the Queue panel opens itself the moment a job joins.
- **The running job**: streams its live fal status (uploading, queue position, rendering, downloading) with a spinner in the tab even when it's tabbed away.
- **An honest ETA**: the app remembers how long similar jobs really took on *your* machine and fills a progress bar toward that average with a "~40s left" readout, parking near the end until fal actually says done. It learns from render one.
- **Local renders show the real thing**: local jobs drive the bar with the engine's own step counter ("sampling step 5/20 · 4s/step"), from model load to frame decode. Switching sizes restarts the engine cleanly first, and the row says so.
- **The line**: every waiting job shows its clip thumbnail, name, engine, and estimated cost.
- **Reorder**: bump a job up or down the line with ↑ ↓.
- **Pause**: the running job always finishes (it's already billing). Pause just stops the next one from starting. Resume when ready.
- **Cancel**: a waiting job cancels free. Cancelling a running job is a best-effort remote cancel. If fal finishes it anyway, the take still lands, because the money was spent either way.
- **Results flow in order**: takes drop into the Bin (and adopt into the exact timeline slot you were editing) whether or not you're watching.
- **The queue talks**: while a Bridge render runs, the app and the supplier converse in faint speech bubbles behind the queue rows: the ask, the reply, the job accepted, typed out live in plain words. Errors speak the supplier's own words too, never raw code.

Jobs still *waiting* when you quit are kept with their project and come back as a row at the top of the Queue on the next open: **re-queue** puts them back in their order, **forget** drops them; nothing was rendered or paid. A render already **sent to a supplier is rescued**: if the app dies mid-render, the finished video (that you paid for) is recovered and lands as its take on the next launch, on every lane: fal, ModelArk, Astria, and the Bridge logins. There's also a manual "add take from file…" for anything you pulled down yourself.

---

## Playback: Program Monitor and Clip Preview

Two monitors, like a proper NLE. The Program Monitor plays the assembled timeline. The Clip Preview gives you a frame-accurate single-clip view with trim handles.

![clip monitor](docs/img/monitor.jpg)

**Program (Timeline) Monitor**

- **Playback and scrubbing**: a double-buffered A/B engine preloads the next clip while the current one plays and retains the picture while you scrub. Tracks resolve topmost-first, dissolves blend moving footage with effects intact, and per-block speed plays at speed.
- **Range loop**: an I/O range loops playback inside it; safe-area guides (⛶) overlay title/action-safe boxes; **🖥** mirrors playback fullscreen to a second display.
- **Plays the whole sequence**: streams the active take of each clip, fitted to the timeline aspect with correct letterboxing and a cover-fill crop.
- **Storyboard fallback**: un-rendered clips show their beat reference image or keyframe, so an all-storyboard timeline still plays through.
- **Trim-aware advance**: plays only each clip's trimmed span, then moves to the next.
- **Storyboard hold-clock**: simulates playback timing for take-less clips, tracking the active beat as it goes.
- **Details overlay**: toggle an overlay of the active beat's fields, or the clip's style, feel, and prompt with model and seed.
- **Timecode**: current and total at 24 fps.
- **Music and mute sync**: plays the music lane in sync (honoring start, trim, and drift) and reflects every mute instantly.

**Clip Preview (Source Monitor)**

- **Single-clip preview**: previews whatever you double-clicked on the timeline or selected in the Bin, with that slot's take and trim, or the live recipe.
- **Take switcher**: a dropdown swaps takes right in the preview, **S-B** (the live storyboard) included, and the clip's references line the top so you can pick the storyboard face.
- **Transport**: play and pause, a play-in-to-out button for the trimmed window only, and mute (muted by default per clip).
- **Scrub bar**: click to seek, drag to scrub, with per-beat colored bands and an amber trim region.
- **Trim handles**: drag either edge to set in and out (minimum 0.25 seconds), or grab the slide handle to move the whole window while keeping its length. It commits on release.
- **Details overlay**: model, seed, and the active beat's fields, or the clip's style, feel, and freeform.
- **Editable beats**: edit the live recipe's beats right under the scrub bar (saved on a short delay, flushed when you switch clips). Frozen take beats show a read-only notice.

**Shared**

- **One audible player**: only one monitor or preview plays audio at a time. Starting one mutes the rest, and the speaker icons stay in sync.
- **Waveform and beat analysis**: music is decoded to a peak envelope plus detected beats, cached, and only computed when a lane is expanded.

---

## Image Editor

![Image Editor](docs/img/imageeditor.jpg)


A node-tree image editor with its own results history. Generate, branch, tag the keepers back to your Library, and set a primary that every clip follows.

- **Two ways in**: double-click a Library image to edit it, or start a from-scratch text-to-image session with "new image".
- **The layout**: the picture big on top, fitted to its height with no black bars; the Model and Prompt cards fold under it; ▶ Generate now and ＋ Queue sit at the bottom with the model and the price on the button; the takes sit in a sidebar on the right.
- **Pick the model**: Nano Banana 2, Nano Banana 2.1, Nano Banana Pro (the default), GPT Image 2, GPT Image 2.5 Flare or Sunburst, Seedream 5.0 Pro, Seedream 5.0 Flash, Krea 3 or MiniMax H3-Image. **VIA** names who serves it (fal, ModelArk, Google, Venice, one of your Bridge logins, or this PC for H3-Image), **size**, **quality**, GPT Image 2.5's **background**, Nano Banana 2.1's **thinking** and Krea 3's **rewrite** switch are the model's own dials, each under its label in the Model card, and a dial a model lacks stays on the board, greyed with the reason. Every result remembers the model that made it (hover its card).
- **Krea 3**: runs on fal and takes your image plus up to 7 references. The prompt names them `<image-1>` (the image you edit), `<image-2>` and on (the references, in the strip's order); the line under the prompt shows which is which. **rewrite** on (Krea's default) lets Krea rewrite your prompt before it draws, so the same seed won't give the same image; off sends your words exactly.
- **MiniMax H3-Image**: runs on your own NVIDIA GPU, free, last in the model list. Your image plus up to 15 references, each wearing its picture number: a click types `<Picture 2>` into the prompt. Sizes are 4, 8 or 16 megapixels, **VIA** picks the installed size, and **rewrite** runs its prompt expander first. From 8 pictures up a line warns that the read takes long.
- **Select where the edit happens**: press **select**, drag a **box** or draw a **lasso**. The model still sees the whole picture. GPT Image 2 takes the selection as a real mask. Every other model is shown the outline and told to stay inside it (the exact line is printed under your prompt), and when the result lands the app keeps only your selected area and puts your original pixels back everywhere else. The selection stays on the view until you press **clear**.
- **Compare**: press **compare** to see the base image, the one the result was made from, next to the result. Draw, select and crop keep working on the result side.
- **Crop**: works like Photoshop. Drag an edge or a corner to move that side of the box (hold Shift to keep its shape), drag inside the box to move it, scroll to zoom it around the cursor. Outside the box is shaded and the readout shows its size. Enter crops to exactly the box, at its own pixels; Reset goes back to the whole picture, Escape cancels. Applying creates a new primary version in the tree.
- **Primary references**: image references resolve to the current primary when generation starts, including queued video start/end images. Image Editor branches from the node you are viewing; selecting the original sends the original. Missing primary versions report an error instead of substituting another image.
- **✏ Draw layer**: pen over the canvas (six colors, width slider, clear) to *point at things*. Visible marks flatten into what the model receives, hidden ones don't. Non-destructive, kept per tree node. Bake an annotated copy to the Library with "→ lib" to use it as a reference.
- **Grow the canvas**: pull any edge outward to enlarge the frame around the image. The cheap way to fix tight crops before an edit.
- **Reference strip**: drag Library images in as references, with thumbnails, clear buttons, and a fidelity warning past three references.
- **Prompt and @mentions**: a resizable prompt box with up to eight @mention matches that insert and add a reference.
- **Output controls**: aspect ratio (auto plus the ratios the picked model supports), variants (1 to 4 images per run), and an optional seed on the models that have one (anything non-numeric means random). A selection locks the aspect to the image's own shape.
- **▶ Generate now and ＋ Queue**: generate now runs at once, ＋ Queue lines it up behind the others, and pressing again adds another render. Every run shows in the Queue window, with a running price that follows the model, size, quality and reference count.
- **Auto-jump**: selects the first new result when a run finishes, and refreshes your credit.
- **Takes sidebar**: every generation is a take card: the original first, then each branch as a row under "from original" or "from T1", T numbers in the order they were made, ▾ folds a branch. Click a card to view it and set it as the base; right-click for make primary, save to Library, open in, reveal file and delete branch. Drag the sidebar's left edge to resize it, › folds it to a strip, and the slider (or ctrl and scroll) sizes the cards.
- **Open in Photoshop**: right-click the original or any result and choose **open in**. The list holds the editors found on your machine (Photoshop, Illustrator, Affinity Photo, GIMP, Krita, Paint.NET, Clip Studio Paint, Paint) plus **choose another app**. The app opens a copy, never the original, and watches for your save, a layered PSD or TIFF beside it included. Back in Video Dancer it asks "a new edit was made, want to import it?" and a yes lands it in the Library as a new image linked to its source. The same entry sits on Library images and Image Gen takes.
- **Rename**: edit a node's @title inline (Enter or blur commits, and it snaps back on a collision).
- **Drag a card to the Library**: saves that result as a new Library image.
- **Make primary** (right-click a card): switches the Library asset and every clip that uses it to that result. Make primary on the original card reverts.
- **Save to Library** (right-click a card): saves a result as a new image without making it primary.
- **Delete branch**: removes a node and its descendants. Tagged copies survive, and a branch holding the primary can't be deleted.
- **Lineage and details**: an "edited from" lineage, plus a footer with the selected node's prompt, seed, references, tag, and primary state.
- **Send to prompt**: copies a node's prompt into the box.

---

## Image Gen

Krea 2 on your own GPU, free, through the same bundled engine MiniMax H3 runs on. A panel beside Image Editor, in Clip Gen's grammar: prompt, refs, model, takes.

- **Refs**: two drag boxes, scene and subject, a boost number under each (2.1 and 1.0 by default) and a REFS switch. Off = plain text-to-image, the refs stay parked.
- **Take as reference**: drag a take card into reference A or B, including a take from another Image Gen card. It joins the Library and fills the slot without changing your prompt or other settings.
- **Settings**: model (official Krea 2 rows or Civitai checkpoints), aspect (eight ratios), size (1, 1.5 or 2 MP), renders (1 to 4), seed (random or a number).
- **MiniMax H3-Image**: last in the model list, after Krea 2 and your Civitai checkpoints. Text to image at 4, 8 or 16 megapixels; Krea 2's refs, LoRAs and unleashed are greyed while it is picked.
- **The LoRA stack**: two slots with 0-2 weight sliders, filled from the sidebar, plus the fixed unleashed row. A LORA switch takes them all out of the chain without losing the picks. Trigger words ride as tap-in chips over the prompt.
- **Generate and Queue**: ▶ Generate adds a take; ＋ Queue lines renders up one at a time, each with the prompt and settings it had when you queued it. Progress and any red reason show on the status line. An engine crash stops the wait in seconds and says why, references over 4 megapixels go in as a smaller working copy (your file is never touched, and the model sees no less), and running out of memory while a model loads is named in plain words with the free-memory number.
- **Change your mind**: take a waiting gen out of the line, or cancel the one that is running.
- **Takes**: every render is a take card (thumb, seed, time, and its LoRAs with their strengths under it). Right-click a take to send its seed, its LoRAs or its prompt back into the gen. ★ a keeper, drag it to the Library, open it in Image Editor, reveal, or delete. Each take remembers exactly what ran.
- **The LoRA sidebar**: local | civit. local reads the folders you point it at (recursive) and finds each file's trigger words, base and thumbnail on its own (a sidecar, else Civitai by hash, in the background). civit browses Civitai for Krea 2 LoRAs: search, sort, ★ favorites, previews scroll under the mouse; download lands in its own folder with previews; use puts it in a slot.
- **LoRA rows, like Watched**: right-click a row to open its Civitai page or see its posted examples in a window; drag an example into Watched. The examples select like Watched tiles; ~ tags them for the Co-Director, right-click gives the prompt and loras.
- **drop png here to read**: drop any Comfy or A1111 PNG on the box beside the refs. A menu offers send to prompt (fills the prompt, touches nothing else) and lists the LoRAs it used with use or search civit.
- **Drag from Civitai**: drop a Civitai image on the same box. Its prompt and LoRAs load, and LoRAs you don't have download.
- **Co-Director**: he writes the prompt, adds or removes refs, and sees the open image gen's refs and ★ take in every exchange. He reads every take's prompt, a lora's examples, and the pictures you tagged with ~; with renders switched on, one go can line up many prompts on the gen.
- **Bin citizens**: image gens sit in the Bin in their own card; double-click reopens one, drag its tile to the Library to keep the ★ take.
- **Civitai key**: browsing is free; downloads and favorites need your key in Settings, where a sign-in check tells you who you are.

---

## Panels and workspaces

A dockable, tab-able, splittable layout you can rearrange however you want, then save as named workspaces and snap between them.

![the workspace](docs/img/workspace.jpg)

- **Dockable panels**: Library, Bin, Timeline, Timeline Monitor, Clip Monitor, Timeline Editor, Clip Gen, Image Gen, Image Editor, Video Editor, Effects, Colour, Scopes, Enhance, Models, Bridge, Queue, Watched, Char Sheet, Style Sheet, Subtitle, Score Gen, Voice Gen, SFX Gen, Sheet Gen, Assembly, PREVIS, Co-Director, and Folder panels all dock, tab, resize, split, and rearrange by dragging.
- **Sheet Gen**: reference sheets straight from the video model. Right-click a Library image → make char plate / scene plate / expression plate: a boring 15-second capture renders (grey, static, a new view every 3 seconds), then **build sheet** pulls a clean frame per view and stacks the 2×2 sheet. The views land in their own Library folder, the sheet at the root, tagged so prompts take identity from it and never its framings.
- **The compass plate**: a scene plate turns on one spot: east (the picture itself), then north, west and south. **▤ build sheet** makes the compass plate, each view labelled FACING EAST, NORTH, WEST or SOUTH. Scene plates made before 0.35.0 keep their five views and the 2×2.
- **build card** on a character plate: the four views picked under sheet tiles side by side, with the char sheet printed beside them (name, character, features, voice). One 21:9 picture the model reads. The card lands in the Library and becomes the char sheet’s picture. If the char sheet is empty, the card has the views and the name. The Co-Director can build one too, when you ask.
- **Crops by the Co-Director**: a card or a sheet cuts each view from its centre. When a detail sits off to one side, ask the Co-Director to move that view’s crop: 0% is the far left, 50% the centre, 100% the far right, and on a sheet also top to bottom. It looks at the frames, builds, checks the result and tells you the positions it used.
- **Assembly**: the Co-Director's first cut. **Assembly concept** writes the cut as an outline from your conversation and storyboard; correct it, **lock** it, **▶ assemble**: it watches every take, picks one per shot, trims, and lays the cut on a NEW timeline. Hover a block to see which shot it serves.
- **Score Gen composes to the cut**: stretch a score bar over a span and press compose; the span renders to a proxy, Gemini watches it whole, and the beats land on the real cut points. **ElevenLabs Music v2** is a new score door: your beats become its section plan.
- **Window menu**: every panel listed A to Z in the header's **Window ▾**. Closed ones reopen from there, nothing is a dead end.
- **Default layout**: a sensible starting arrangement you can always reset to. The Video Editor and the Queue open themselves on demand, so your saved layouts stay yours.
- **Maximize a panel**: focus one group full size. Esc or "restore" brings the rest back.
- **Smart raising**: the Timeline Monitor comes forward on play, the Clip Monitor only when there's a genuinely new target, and Clip Gen only on a real double-click.
- **Open folders as panels**: pop any folder into its own dockable panel.
- **Workspace switcher**: the big button in the middle of the top bar shows the active workspace. Click it for the full list and click one to apply its layout.
- **Manage workspaces**: save the current layout as a new named workspace, switch, rename, or delete them. The built-in Default stays untouched.
- **Persistent**: workspace layouts are saved by name and survive restarts.
- **Crash isolation**: every panel has its own error boundary with a retry button, so one panel crashing won't take the app down.
- **About**: version, FFmpeg license and attribution, links, a shortcut to open the crash-log folder, and re-entry to the onboarding: replay the API setup guide or the panel tour anytime.
- **First launch**: a welcome window walks you through the API keys, then a spotlight tour points out each panel. Both dismissible, both one-time (unless you want them back).

---

## Themes

The whole UI resolves to one set of colors, so the whole UI re-skins in one click.

- **Four built-ins**: **OG VDancer** (the original amber-on-black), **DECK** (neon green on near-black), **WINTERMUTE** (smooth steel blue), and **FUCKUP** (full 1970s: cream on smoked walnut, burnt orange, avocado).
- **Make your own**: hit "customize colors" in Settings. Every color in the app gets a picker, changes preview live, and "Save as theme…" keeps it under your own name.
- **Everything follows**: panels, buttons, beat bands, the music lane, even the scrollbars ride the theme.
- **Persistent**: your theme (built-in or custom) applies at launch and custom themes save with your settings.

---

## Settings

Bring your own keys, watch your fal balance live, and keep everything stored on your machine.

- **fal API key**: used for both video and image generation, stored locally.
- **fal admin key**: a billing-scope key that powers the live credit balance.
- **Astria API key**: Seedance 2 on your Astria plan credits (see Models above).
- **Sand AI API key**: MAGI-2 on Sand AI's own API, billed by Sand AI at $0.08 a second (see Models above). **Get a key ↗** opens platform.sand.ai.
- **Bridge logins**: no keys at all: the **Bridge panel** signs into Higgsfield, Runway, Magnific and Pika accounts on their own sites, and renders bill those subscriptions' credits (see Generation and models above).
- **Anthropic API key**: powers the **Co-Director** copilot (or switch it to the Claude Code bridge under Settings → Co-Director). The same lane answers supplier questions on Bridge renders.
- **Google AI key**: runs Gemini Omni Flash 1.2 in Clip Gen and the Video Editor, and lets the Co-Director watch video and Score Gen compose from footage (Gemini Flash). A **GEM** chip shows what the watching has cost.
- **Voice VIA**: the Voice card names the supplier beside MODEL. Seed Audio runs through **fal**, using your saved fal key and fal credits. Image and clone-sample uploads preserve their file type; access errors identify the failed step and suggest checking the key and balance.
- **ElevenLabs key**: the Music v2 score door.
- **Score VIA**: Score Gen shows whether the selected model uses fal credits, ElevenLabs music credits or a local runtime. Missing keys are explained before rendering. Installed local models leave the editor in front when selected.
- **ACE Studio (Windows)**: a score engine that runs the ACE Studio app on this PC. The span renders small and goes to its Video Composer with your style and every beat; the music comes back as a take, on your ACE credits. **open in ACE Studio**, on the timeline block or the Library tile, opens the take's project there, and a save comes back as a new take.
- **Suno (your Suno account)**: a score engine and, in the Voice card, **Suno Speech (beta)**, both on your Suno LOGIN in the Bridge panel: no API key, your Suno plan's credits, two takes a render. A take comes in as a download, so it needs a Suno plan with downloads; on Free the card says so before anything is made. **open in Suno**, on the timeline block, the Library tile or the take's row, opens the take's song on suno.com, and a song made there comes back as a new take. **bring in a song from Suno…** picks one of your newest Suno songs by hand. Not proven live yet: the first take that lands is the test.
- **Score the selected span**: select the score block before composing or using Sonilo. Compose watches that span once, writes musical beats and sets the recipe length to match. Existing beats get a duplicate. Queued score jobs retain the settings you submitted. ElevenLabs supports lyrics in vocal mode and keeps the requested plan duration.
- **Take colors stay put**: Score and Voice color stripes remain visible when a different take becomes keeper.
- **Enter saves** in any key field.
- **Save**: persists your keys, confirms, and refreshes your credit.
- **Local-only**: a note explaining exactly where the keys are stored.
- **Credit badge**: your fal balance in the header. Click it to refresh.
- **Missing-key banner**: an amber prompt to open Settings when no fal key is set. You can dismiss it.
- **Theme picker**: switch between the built-in themes or your own, and build new ones (see Themes above).
- **Clean up unused media** (Settings > General → **Review unused files**): sweeps files in the open project that no clip, image, track, or undo step still uses: scan first, confirm with a real count and size, then delete only the files it showed you, and nothing if the project changed in between. It refuses to run while a render or import is mid-write.
- **Saved preferences**: the filmstrip toggle, playhead snap, beat snap, thumbnail sizes, and theme all remember their state across restarts.
- **Updates**: a manual update check and a restart-to-install action on Windows. A quiet header chip appears if an update actually fails (being offline doesn't count).

Keys never leave your machine. They live in the app's data folder (`%APPDATA%\vi-dancer` on Windows, `~/Library/Application Support/vi-dancer` on a Mac), encrypted with your OS keychain where one is available and as plain text where it is not.

---

## Keyboard shortcuts

![shortcuts & gestures](docs/img/cheatsheet.png)


The shortcuts you'd expect from an NLE, and they stay out of your way while you're typing.

| Key | Action |
|---|---|
| Space | Play / pause (the fronted monitor owns it) |
| ← / → | Step the playhead 1 frame (Shift = 5) |
| ↑ / ↓ | Jump to the previous / next cut |
| Home / End | Timeline start / end |
| J / K / L | Play backward · stop · play (press J or L again: faster, up to 8×) |
| Q / W | Ripple-trim the clip under the playhead: cut its head / tail to the playhead, everything after closes up |
| , / . | Nudge the selected block(s) 1 frame left / right (Shift = 5) |
| C | Slice tool (click a clip to cut) |
| S | Snapping on / off (both magnets) |
| A | Select forward: click a clip to select it + everything after (V / Esc cancels) |
| V | Selection tool: back from the pen, select forward or the slice tool |
| P | Pen tool: on a tall audio lane, click the volume line for a keyframe, drag a box to select keyframes; clips stay put |
| Ctrl+K | Razor at the playhead (the selected clip first, else the topmost visible) |
| Ctrl+R | Clip Speed / Duration on the selection |
| M | Marker at the playhead |
| I / O | Set the in / out range (loops playback, windows the export) |
| − / = / \\ | Zoom out / in / fit |
| Ctrl+C / Ctrl+X | Copy / cut the selected block: video, lane audio or score; a linked clip goes as one |
| Ctrl+V / Ctrl+Shift+V | Paste at the playhead on its own track or lane: overwrite / insert (everything after shifts right) |
| Alt+Delete | Delete one half of a linked clip (Delete takes both) |
| Delete or Backspace | Remove the selected timeline block |
| Escape | Clear selection, cancel slice, close overlays, restore a maximized panel |
| Ctrl+Z / Ctrl+Shift+Z (or Ctrl+Y) | Undo / redo (project-wide) |
| ? | Toggle the cheat sheet |
| Ctrl+Scroll over the Bin or Library | Thumbnail size, Explorer-style |
| Wheel / Ctrl+Wheel over the timeline | Pan / zoom at the cursor |

Every global shortcut is suppressed while you're typing in a field. The built-in cheat sheet (open it with ?) covers these plus every drag gesture.

---

## Drag and drop

Almost everything moves by drag: images into prompts, clips onto timelines, takes onto fields, blocks into a new order.

| Drag | From, to |
|---|---|
| Image | Library, to a clip's ref, start, or end slot, the prompt, the references, the Image Editor, or straight onto the timeline (it becomes a clip) |
| Images (multi-select) | Library, to anywhere. Or right-click the selection to make clips / one clip with the images as beats |
| Watched tile (👁) | Watched, to the Library or a clip slot: imports it into the project |
| Clip | Bin, to any timeline track at any time |
| Take card or T-chip | Clip Gen, to a field (restore just that field), the Bin (clone into a new clip), or the timeline |
| Timeline block | anywhere: along time, across tracks; dropping on clips overwrites them. Alt = a duplicate, Ctrl on the drop = insert (everything after shoves right), Shift = keep its time and change only the track, Ctrl+Alt on a trimmed block = slip |
| Block edge | trim; an end trim ripples everything after it (Alt = leave the gap, Ctrl = rolling) |
| Loop tail's end grip | where a ⟲ loop stops; release at the natural wall to go elastic again |
| Bin clip (alt-drag) | to your desktop or any folder: copies the video file out |
| Clip or image | onto a folder, or the root |
| Beat | reorder within the beats bar |
| Music track (♪) | Library, to the audio lanes: a teal block on the lane under the cursor; several can layer, ⋮⋮ marks the one driving the beat grid |
| Score (♪) | Score Gen, to the audio lanes: a purple block; stretch it over a span and compose reads that span |
| Free (green) audio block | between lanes; its edges trim |
| Image-tree node | Image Editor, to the Library |
| Civitai image | a browser, to the Image Gen PNG box (prompt and LoRAs) |
| Web image | a browser, to the Library |
| OS files | desktop, to the Library |
| Bar under a Gen / Edit preview | resizes the preview (remembered) |

---

## Projects and saving

Open, save, and switch projects without worry. Saves are atomic, history runs deep, and your media is never quietly deleted.

- **New or open**: create a project folder (with images and renders folders, a starter 16:9 timeline, and a project file) or open an existing one.
- **Every project, in one window**: **Open** shows every project you have opened as thumbnail cards, newest first, with no limit. Each card shows its clip and image counts and when it was last saved. Click selects, double-click opens, right-click renames, duplicates, reveals, removes or deletes. Type in the search field and press Enter to open the first match, switch the order between recent first and A to Z, or press **New project** to start one without leaving the window.

  ![recent projects](docs/img/open-grid.png)

- **Project groups**: sort your projects into groups with the tab row under the header, the same row as the Bin's. **+ group** makes one; drag a card onto a tab to file it, or ctrl-click several and drag them together. Ctrl-click a second tab to see two groups at once. A project made while a group's tab is open lands in that group. Groups live in the Open window only; nothing on disk moves.
- **Pins and covers**: the star on a card keeps that project first. Right-click a card and **choose cover…** to pick which of its images the card wears; without a pick it uses the project's first image.
- **Moved a project folder?** Its card turns grey. Right-click it, **locate…**, and point at where the folder is now.
- **Find projects**: on first launch the app looks beside the projects it knows and adds any it finds. **Find projects…** picks a folder and adds every project inside it. The small **▾** beside Open stays a quick list of the eight newest.
- **Cloud-sync safe**: a project inside Dropbox or OneDrive keeps saving while the sync client holds the file. The app retries the swap, and if the file stays locked it writes in place and keeps the full copy beside it. The red bar only shows when a save truly cannot land.
- **Snapshots**: save a named state of the whole project (💾) and restore it later. The working copy stays where you are, nothing is overwritten until you choose.
- **Atomic saves**: every save writes to a temp file and renames, so a crash can't corrupt your project.
- **Undo and redo**: deep history (up to 80 steps) with feedback. Undo never deletes your media files.
- **Migration**: older projects are upgraded automatically when you open them.
- **Per-project media**: imported images and audio are copied into the project folder. Deleting a Library asset clears its references but leaves the file on disk.
- **Timeline operations**: add, rename, duplicate, delete, and set the active timeline, and set its music, mutes, and export resolution and fps. There's always at least one timeline.
- **Safe media streaming**: clips stream from a project-scoped handler that refuses anything outside your project folder.

---

## Quality-of-life

The small stuff that adds up. Autosave, smart syncing, and a UI that keeps up with you.

- **Autosave**: the Clip Gen form saves on a short delay, and the layout saves on a delay too, but never to an empty layout.
- **First-launch onboarding**: a dismissible setup guide for the API keys, then a spotlight tour of the panels. Replay either from About.
- **Self-syncing**: reference paths update when you swap a file, @mentions rewrite themselves when you rename an image (keeping your cursor in place), and beats edited elsewhere sync back into the editor.
- **Clean switches**: the form clears, the filmstrip cache clears, and playback resets when you change projects.
- **Feedback everywhere**: renders, exports, imports, undo and redo, and opening a project all confirm.
- **Auto-import on render**: source images get imported to the Library automatically (deduped by path), and rendering with no project open spins up an Untitled one for you.
- **Smooth scrubbing**: the playhead and timecode update without re-rendering the whole panel.
- **Crash logging**: uncaught errors are written to a rotating log file you can open from the About box.

---

## Export

Turn the timeline into a finished MP4. Full re-encode, music mix, and storyboard frames for shots you haven't rendered yet.

- **Export to MP4**: a full ffmpeg re-encode to a Save dialog (defaulting to an exports folder), one at a time, with live progress.
- **What you see is what renders**: the multi-track composite exports exactly as the monitor plays it: topmost track wins, gaps render black, per-block **speed** is baked (video and audio), audio lanes mix with their **keyframes and fades**, blocks under a muted block keep their sound, per-track and per-block mutes hold.
- **Range export**: an I/O range set on the timeline exports just that window.
- **Subtitles**: when the SUB track has blocks, the export row **subtitles** picks **burn in** (drawn into the picture as the Monitor shows them), **.srt** (one file per language beside the video, named after it: `film.srt`, `film.ja.srt`) or **off**. Both follow the export range.
- **Dissolves**: export blends both moving shots over the same transition window as the monitor, with effects retained. Missing source handles repeat edge frames. Audio fades remain separate.
- **Resolution and fps**: 480, 720, or 1080p (short side, defaulting to 1080) and auto, 24, or 30 fps (defaulting to auto, taken from the first clip).
- **Storyboard-aware**: un-rendered clips export as their beat reference frames, held for each beat's window, matching what the monitor shows.
- **Music mix**: the music lane is mixed under the clip audio, honoring its start and trim. Muted clips become silent.
- **Fill crop**: clips are scaled up and center-cropped to fill the canvas, with no letterboxing.
- **Quality**: H.264, yuv420p, AAC 192k, faststart. Three tiers per timeline: **standard** (CRF 18, medium preset) unless set otherwise, **draft** (CRF 23, veryfast) and **high** (CRF 14, slow). Today only the Co-Director's export-settings tool sets the tier; nothing in the Timeline Editor shows it.
- **Progress and reveal**: a probing, exporting, and percentage readout, then click the result to reveal it in your file browser.
- **Timeline settings**: rename the timeline and set its aspect (16:9, 9:16, 1:1, 4:3, 3:4, or 21:9), with a clip count and total duration.

---

## New in 0.65.0

- Export: a timeline exports as it stood when you pressed export. Keep editing while it works: the edit lands in the next export, and this one carries on. Export all takes every timeline as it stood at the press.
- Character sheets: a character is made in one place. Its sheet holds the hero image, turnaround, card, voice and expressions, one step each. In the Library, right-click an image and make character sheet.
- Character sheets: the voice comes from a recording booth, a 15 second plate with sound whose lines are its beats. Use as voice on a take cuts its sound into the sheet's voice.
- Prompts: select words in any prompt box, right-click and write another version. The old words stay with that spot, underlined with dots. Its right-click lists the versions, and Alt+Up and Alt+Down step through them.
- Prompts: A- and A+ on the long prompt boxes set one type size for every prompt box.
- Image Gen: the takes of one render join into one group, and a stack button folds them into one card.
- Guide files: Edit in Settings opens a guide inside the app, section by section. A guide you wrote in keeps your changes when an app update changes it, and shows both where they meet. Every version is kept.
- Co-Director: go and no buttons sit under a reply that asks for your go.
- Co-Director: a picture comes up only when the talk names that clip or image gen.
- Library: what comes in lands in the folder that is open.
- Bin and Library: a dragged card lands in front of a card or behind it, by the half you let go over.

## New in 0.64.0

- Co-Director: its instructions are improved all round, with new skills and an updated prompt engine.

## New in 0.63.0

- Midjourney in Watched: log in to Midjourney in the Bridge and Watched gets a midjourney tab with your moodboards, creations, likes and folders, read only. A picture there acts as any Watched picture: tag, edit, make image gen, send to Co-Director, import, make clip. Midjourney doesn't like third party apps, and the Bridge says so before you log in: use at your own risk.
- Watched: a tab row with numbers, as the Library and the Bin have. Several sources can be open at once, each in its own section, and ★ only is a switch in the chip row.
- Co-Director: the brief is a page. The pencil swaps the conversation for it, or shows it beside the conversation in a wide panel. Each section is a card under its heading, and an outline jumps to a section. Every write is kept as a version: the history shows who wrote what and when, and any version can be read or used again. new shows beside the pencil when the Co-Director has written since you looked. Wrap up sits on the page.
- Effects: stacked colours are named by place, colour 1, colour 2. Open on a row shows that colour in the Colour panel, the row that is open stays lit, and a colour made from a preset names it.
- Bin: a new timeline, clip, sheet or any other new card lands in the folder that is open. One undo takes it away again.
- Sheet Gen: your own medium is typed in the medium's own cell.

## New in 0.62.0

- Phone preview: the code to scan shows over the Timeline Monitor's picture, as big as the room allows, and leaves when a phone joins. With a phone watching, the phone button opens a small box: each phone by name and for how long, add a phone, and stop sharing.
- Phone preview: the phone's page names the project, the timeline and the block, with the time, the total, and live or paused. Under the picture are sound, full screen and an eye that leaves only the picture. When the connection drops, a card shows which part is down.
- Timeline Monitor: cuts play clean. No frame from past a block's out-point shows at a cut, and a block cut in two plays straight through.

## New in 0.61.0

- Drafts: a draft and its full version are one take. Click a draft take in Clip Gen and the Render button becomes Render Full Version With Kling; the same render sits at the top of the take's right-click. The full version takes the draft's place on that take, in the take list and on every timeline block that plays it.
- Drafts: put back to draft, on the right-click of the take or of its timeline block, shows the draft again. The full version is kept, and the same row puts it back.

## New in 0.60.0

- One look across the app: every panel draws its buttons, switches, tabs, cards and menus from one shared set. A panel has one filled button for its main action, a switch that is on shows the tint, and a control that can't be used fades the same way everywhere.
- Sliders: one slider across the app, in the app's amber. Hold Shift for fine steps and double-click to reset.
- Co-Director: the moods row over the text box. The moods button, the names of the moods that are on, and what they add to every message in tokens. manage… opens the mood window: every mood is a card with its switch, a card opens the mood's page to read, change and save it, and community moods install from the same window.
- Co-Director: Hyperkinetic, the action director. A switch on the moods row. On, it writes fights and fast action by the Hyperkinetic guide, on whichever video model the clip uses.
- Co-Director: send now. A message sent while it works waits on a QUEUED card. send now on the card, or Ctrl+Enter in the text box, stops the reply and sends everything waiting at once. What the reply already wrote into the project stays, and the conversation carries on.
- Co-Director: render and cold read are two switches on the panel's title bar. One bar under Talk holds type, the model and reading aloud.
- Co-Director: the pictures in front are the ones the exchange going on now names, reads, writes or puts on the Screen.
- Bin: add a clip or a take to a timeline. Right-click → add to timeline, a new one or one that exists, or drag it onto a timeline's tile. A timeline copies and pastes as its duplicate, with Ctrl+C and Ctrl+V too.
- Effects: a switch on every effect's row. Off keeps the effect and its settings and draws nothing, on the Monitor and in the export.
- Effects and Colour: updating a saved effect stack or a colour preset updates every block and colour that came from it, on every timeline of the project. One you changed on its own since keeps what it has.
- Watched: double-click a tile to open it in the Image Editor. Right-click is its menu: tag for Co-Director, edit, open in, reveal file, make image gen from it, send to Co-Director, import to Library and make clip. With several picked it acts on all of them.
- Image Gen: one local render at a time. Generate pressed while a local render runs joins the queue and starts when that one ends.
- Clip Gen: in image-to-video the start and end frames are the same cards as reference pictures.
- Bin, Library and Watched: bigger folder and filter chips.

## New in 0.59.0

- Phone preview: the Timeline Monitor plays live on a phone on the same Wi-Fi, picture and sound. Press the phone button on the Monitor and scan the code with the phone's camera. The phone follows as you play, scrub and cut. It can only watch, and nothing is exported or uploaded.
- Co-Director on a Claude Code login: a message sends what changed since the last one, not the whole project again, and a long conversation starts over before Claude Code has to shrink it.

## New in 0.58.0

- Model settings: one card on every panel that makes or edits. Clip Gen, the Video Editor, Image Gen, Image Edit, Sheet Gen, Score, Voice, Sound FX and Enhance show the same settings in the same order, and only what the picked model has. A setting the model decides is plain words, one it can't do turns amber and says why, and the folded card reads as one line.
- Muse Video 2: Meta's video model in Clip Gen and the Video Editor, on fal, Venice, a Higgsfield API key or your Higgsfield login. 4 to 30 seconds at 720p, always with sound, with up to 20 pictures, 5 videos and 5 sounds as references.
- Co-Director: one window in place of the panel and the Director's Room. The last exchange sits above the text box with the chat over it, the pictures a reply names show beside the words, and expand fills the workspace.
- Co-Director: the Talk bar is one gesture. Tap to record and tap again to send, or hold, talk and let go. Stop keeps the words unsent and Esc throws them away.
- Co-Director: its words show in its own colour wherever it writes, with a NEW mark until you look. Yours stay white.
- Co-Director: it can write the prompt in the Image Editor and the Video Editor and add references there, for you to read and press Generate. It asks before it replaces words of yours.
- Character cards: build card shows the four views picked under sheet tiles, and the Co-Director can build one and choose which part of each picture it keeps. A new card replaces the char sheet's picture in every clip linked to it, in one undo step.
- Sheet Gen: project medium. Set live action, cel animation, CGI or your own words once and every plate follows it, except a plate whose prompt you typed over.
- Clip Gen: what to add to a plate's words is a hint beside the box and is never sent.
- Bin, Library and Watched: every item is the same card: a picture, its name and one line about it. The small amber outline in the corner is the picture's real shape.
- Timeline: a beat's reference picture no longer covers a rendered clip. It shows when the clip has no take yet or S-B is picked.
- Monitors: the drag bar sits right under every preview again.
- Workspaces: leaving a workspace that has a monitor window no longer leaves the dock empty. A workspace that will not load puts your layout back and stays as saved, and the message you were typing to the Co-Director survives a switch.

## New in 0.57.0

- Timeline: a new look. The track rail has chips in fixed columns, a name for each track and a right-click menu on every track. A clip shows its take beside its name and its render state on the block, and one bar holds the tools with one armed at a time.
- Timeline: every drag says what it does. A line beside the pointer reads out the move and what it snaps to, the drop shows where the clip, its sounds and the copy will land, and what it would overwrite turns red before you let go. Esc calls off a drag, and a locked track says why it refuses.
- Timeline: Ctrl inserts a drop and Alt swaps the take in place. Roll and slip work on sounds and scores. In and out drag by their handles on the ruler.
- Timeline: delete any empty track. "delete V2" removes that track and renumbers the rest in one undo step. The same for sound and score tracks.
- Timeline: one selection for video, sound, score and subtitle blocks. Shift+click picks sounds and scores at any track height, and dragging a grouped block takes its whole group.
- Timeline: fade handles in the top corners of every sound and score. Drag for longer or shorter, right-click for the shape.
- Timeline: right-click menus on the ruler, tabs, dissolves, subtitles and loop tails. A gap has "make a shot for this gap…", which opens Clip Gen at the gap's length and lands the render in the gap. A failed render has try again with its price.
- Timeline: new keys. G sets audio gain in dB, Shift+Del ripple deletes and Ctrl+arrows step takes. The keys sheet lists them all.
- Timeline: an empty timeline floats the Bin's clips over its tracks, ready to drop. Zoomed in, every thumbnail stays whole.
- Co-Director: it can set a block's effects, sort timelines into folders, swap a block's clip and export timelines, takes and Library media into a folder you pick. Opus 5.6 and Sonnet 5.6 join its model list.
- Subtitles: a sides slider keeps room clear on the left and right. Lines wrap inside it on the Monitor and in the burn-in.
- Tooltips: every tooltip is drawn in the app's own face. The Models card names KOAN.img as the app sharing the models folder.

## New in 0.56.0

- Bin and Library: folders everywhere. The Bin's timelines and the Library's videos and music get folders like every other list: new folder… on the empty space, subfolders, drag onto a folder, or move to folder in the right-click menu.
- Clip Gen: Seedance 2.6 on ModelArk. 4 to 30 seconds, 720p, 1080p or 4K, with image and audio refs. Seedance 2.5 stays the default.
- Subtitles: the panel is redrawn, with saved styles. A style or font under the pointer shows on the Monitor, and the subtitle drags up or down on the Monitor.
- Saved settings: one dropdown everywhere. Subtitle styles, effect stacks, colour presets, previs layouts and workspaces save, update, duplicate, rename and delete from the same menu.
- Image Gen: right-click a take, load recipe, prompt opens what ran in a box beside your prompt instead of replacing it. Highlight words and right-click to insert or append them, or load the whole prompt.
- Image Gen: test seed. Tick it and every Krea 2 run also renders one image at a held seed, beside the new take, so a tweak shows as itself. Every test is kept in a row per seed, labelled with what changed, and ☆ adds one to the takes.
- Watched: the watched folder's subfolders show as folder chips, like the Library's. The watched folder stays picked between sessions until you press Stop.

## New in 0.55.0

- Timeline: time remapping works like the volume line. Ctrl-click the speed line for a keyframe, drag a keyframe for its speed and its moment, and right-click one for Linear, Bezier, Hold, Ease In or Ease Out. The keyframes after the one you touch stay on their frames.
- Timeline: copy, cut and paste take every block you picked. Clips with their linked sounds, free sounds and scores go together with their gaps and tracks, into this timeline or another, and land picked.
- Timeline: the A tool also picks the free sounds and scores after the clip you click, and a drag moves them all as one.
- Timeline: expand nest. Right-click a nest block, nest, expand nest: its clips, sounds and scores come out onto the timeline in its place. The nest's own timeline stays in the Bin.
- Export: effects bake once and are kept, so an export bakes only the stretches whose picture changed. The Timeline Editor has "rebake all" for one export.
- Export: a cut with many edits comes out the timeline's exact length, with every cut on its frame and the sound in step.

## New in 0.54.0

- Timeline: a ripple button by the snap buttons. On (as before), trimming a clip's end moves what follows and Alt leaves a gap. Off, the end stops at the next clip, and Alt ripples that one drag.
- Timeline: a clip's take reads large under its name, white when it is pinned and blue with a star when it follows the keeper. The take picker is the ▾ at the block's right end.
- Co-Director: it can make a subtitle with its two languages and put it on the SUB track, listen to the cut for the lines and their timings, and add, delete, split and retime lines. Give it your script and it does the whole subtitle pass.

## New in 0.53.0

- Clip Gen, the panel is the prompt: the top holds the prompt, look, motion, sound and negatives, and every beat shows its camera, action, look, motion, sound and dialogue. The title is your label and is no longer sent. The lines the app adds by itself are listed, each with a switch, and you can reword them.
- Clip Gen: each dialogue line has a language dropdown. A line with none set is read from its own writing.
- Rerun exactly: right-click a take in Clip Gen to send the same words, pictures, length and settings again. It lands as a new take.
- Right-click menus follow one layout everywhere: switches first, then changes, the make and send groups, organising, and delete last in red.
- Timeline Editor: the frame at the playhead in the export shape, presets, whole cut or in to out, and an export button that fills with the real progress, with cancel. Exports and saved images show in the Queue.
- Timeline: the drag box picks sounds and scores too, a nest takes the picked sounds in with the clips, a grouped block moves its whole group, a right-click on the in/out bar clears the range, and tracks stay under the ruler with more than five video tracks.
- Watched: right-click a civitai image to make an Image Gen from it, with its prompt, seed, size and the loras you already have.
- Depth: the Effects depth pass can run online on fal (Depth Anything Video, $0.04 a second), its price on the button. The right-click "make depth video" row says fal.

## New in 0.52.0

- Timeline: M with a clip, a sound or a score selected and the playhead over it puts the marker on that clip. It rides the clip, and a right-click on it gives colour, rename and delete. With nothing selected, M marks the timeline as before.
- Clips lock onto each other by their markers: a dragged clip’s markers snap onto the playhead, a timeline marker, another clip’s edge or another clip’s marker.
- Timeline wheel: over the tracks it pans left and right only. Shift+wheel, or the wheel over the track names, scrolls the tracks up and down.
- Bin and Library: each section reopens on the folder you were last in.
- Clip Gen: the take player keeps the mute you chose from take to take, and starts with sound on. A playing timeline mutes it.

## New in 0.51.0

- LTX 2.5 is retired: it is no longer offered in Clip Gen, Sheet Gen, the setup wizard or the Models panel. MiniMax H3 is the local video model.
- Takes made with LTX still play. A clip still set to LTX says so and needs another engine before it renders.
- LTX files an older version downloaded stay on your drive. The Models panel shows one line for them with a delete button; KOAN.img shares those files.
- The negative box under the prompt is gone: only LTX read it.
- In the Models panel the engine row is now called Local engine, and the lora shelf shows MiniMax H3.

## New in 0.50.0

- Timeline: press D to disable or enable the selected clips. A disabled clip is invisible and silent in playback and export and keeps its place; its sound stays on its lane, greyed out.
- Timeline: Shift+click picks several blocks in any mix: clips, unlinked sounds and scores. Drag one and they all move together, each on its own track. , and . nudge them, D switches them off and Delete removes them.
- Timeline: Ctrl+G groups the picked blocks and Ctrl+Shift+G ungroups them. A click on one block of a group selects them all, Alt+click takes one, and each wears the group’s colour stripe. An unlinked sound grouped with a clip moves with it.
- A clip’s right-click menu is regrouped: disable on top, then speed, dissolve, loop, effects and colour, then frames, audio, this take and nest as groups, and remove last. Shortcuts show beside their rows and the menu no longer scrolls.
- Shift+drag on a sound or a score keeps its time and changes its track only, as it does on a clip.
- Windows: scrubbing stays fast with panels open on two monitors. Before, it could crawl for minutes at a time.

## New in 0.49.0

- Kling 4.5 Preview is in Clip Gen: 3 to 45 seconds with sound, from words or a start and end frame, at 480p or 1080p.
- VIA picks who runs it: your Kling login or Kling API key, fal, Venice, a Higgsfield API key or your Higgsfield login. The Higgsfield login also takes up to 6 reference pictures. Not proven live yet: the first take on each is the test.
- A 480p Kling take is a draft: right-click it within 14 days to finish the same video at 1080p. Not on Venice.
- Kling is a supplier now: a login in the Bridge with its credits in the pool, and an API key in Settings.
- Scrubbing the timeline shows the picture live as you drag, with effects on and while Clip Gen plays a take. Other previews pause while you hold the ruler and play on when you let go.

## New in 0.48.0

- Monitors (Windows): put panels on your other monitors. The new Monitors button in the header lists each monitor by where it sits. Click one to open a window on it, then drag tabs in. The Mac follows.
- Inside a monitor window panels dock, split and tab as they do in the main window, and shortcuts, drags, menus and dialogs work there.
- Monitors ▸ send … to moves the panel you last clicked to a monitor, or back to the main window. Closing a monitor’s window puts its panels back where they were.
- Workspaces remember their monitor windows: they come back at the next start and when you switch workspace.
- For now: a playing video may start over when its panel changes window, and toasts, the tour, the Co-Director tether and the Director’s Room stay on the main window.

## New in 0.47.1

- Library and Bin: right-click a lit folder chip to delete every lit folder in its row at once, after one confirm that names them. An unlit chip still deletes only itself.
- Voice: Japanese lines in a reply are said in Japanese. Before, the English reader named the characters one by one.
- Panels dock on a newer version of the docking library. Tabs, splits, floating windows and your saved workspaces look and behave as before.

## New in 0.47.0

- Previs sends grey clay: cards, stills and the previs video go out in plain grey, whatever colours the scene was built in, so the model stops copying set colours. Characters and labelled stand-ins keep theirs.
- Previs studio: sends (grey clay | colour) in the tool row sets it per previs. The work views keep your colours; the camera views show what goes out.
- Previs detail, per shot: fine draws every part, medium leaves out facade detail, coarse keeps only the big masses and roofs, so the model takes more from your photos.
- Previs shots bake again once after this update. Redraw older card sets before a render: they show out of date.
- KUNG FU ACTION: a new built-in mood. A black and white kung fu film with hyperkinetic fighting.
- Bin: drag a card onto another to reorder it, on every tab. Library and Bin: hide disabled, a switch at the end of the chip row.
- Talk: pressing the mic while a reply is read stops it for good. ▶ still reads any reply again.

## New in 0.46.0

- Talk to the Co-Director: press Ctrl+D anywhere in the app (or the mic beside send) and your words appear as you speak. Enter sends. It listens through your ElevenLabs key.
- Hear its replies: turn on speak beside send and each reply is read aloud in a local Kokoro voice. ▶ plays any reply. Install Kokoro once, from Models or Settings › Voice.
- Settings › Voice: microphone, language, hold to talk, and the reply voice. Blend two voices, set the speed, add effects, and Test.
- Previs studio: duplicate is now Ctrl+Shift+D, and ghost copy Ctrl+Alt+D.
- The Co-Director builds sheets from any take and titles each panel. Every titling is a step in the sheet’s Image Edit history.
- Library and Bin: ~ marks a keeper and ★ only shows just those. A folder shows everything it holds.
- Sheet Gen takes get Clip Gen’s right-click, and load recipe puts a take’s words, model and seed back. Plate prompts are editable and remember how they started.
- The Queue shows the newest renders on top. Fixed: a reference deleted from the Library broke the Image Edit render.

## New in 0.45.1

- Drag a take straight into any image or reference slot, from Image Gen, Image Edit or Watched. It’s saved to the Library for you.
- Take trees: the arrow keys move between takes. In Image Edit, ~ makes the one you’re on primary.
- Fixed: Image Edit could open on the wrong take. It now opens on the picture’s primary.
- Fixed: a tall picture in Image Edit pushed the Model and Prompt cards off screen.

## New in 0.45.0

- Nano Banana 3 is in Image Edit and is the new default. Run it on fal, Google or your Higgsfield login.
- Your Higgsfield login now runs every Image Edit model Higgsfield carries: Nano Banana 2.1, GPT Image 2 and 2.5, and MiniMax H3-Image.
- ★ only stays on the shot you turned it on for. Other shots still show every take.
- The Open window is new: groups as tabs, search, pins and your own cover for each project.
- Watched › civit: pick which reactions to show, and ★ shows this project’s starred pictures.
- Image Gen takes as many LoRAs as you like.
- Fixed: Civitai downloads with your key always failed.

## New in 0.44.1

- Reshoot with grey clay. Film a still shot again from a new camera and the model follows a clean grey model of the scene: no black holes where the original never looked, painted back in full colour from your footage.
- On by default with HappyWan and Seedance 2.5. One click on any other video model, not tested there yet.
- Previs can show a reshoot as clay too.
- Fixed: cancelling a download could crash the app.

## New in 0.43.1

- LoRAs from Civitai in their own folder now work with MiniMax H3 and LTX.
- A refused render now says which setting failed.

## New in 0.43.0

- Film grain is a new effect. The picture is rebuilt from grain, with the grain of 15 real film stocks: Kodak Vision3, Tri-X, Kodachrome, Fuji Velvia and more.
- Pick the stock and the film format, Super 8 to IMAX. A smaller format gives bigger grain and a softer picture. Amount, size, colour and softness set the rest, and it takes a mask like every effect.
- The grain is tied to the picture’s height, so the export shows the grain the Monitor shows.

## New in 0.42.0

- HappyWan, Alibaba’s new video model, is in Clip Gen: 2 to 45 seconds, up to 1080p, with sound. Start from text, a start and end frame, or picture, video and sound references.
- Run it on fal, Venice, a Higgsfield API key or your Higgsfield login. Each has a faster Prime option.
- The Video Editor can edit and extend videos with HappyWan, and re-gen from them.

## New in 0.41.0

- Suno is in Score, on your own Suno account: log in on the Bridge panel, no API key. A render spends your Suno plan’s credits and makes two takes, and both land. Your style prompt is Suno’s style, the beats ride in it as arrangement notes, and lyrics sing when instrumental is unticked. 15 seconds to 6 minutes.
- Suno Speech (beta) is in the Voice card on the same login: it reads the line in the voice you describe or in one of your Suno voices, with an optional music bed.
- A Suno take comes in as a download, so it needs a Suno plan with downloads. On a plan without them (Free) the card says so before anything is made, and no credits are spent. Where your plan counts download credits, bringing a take in uses one. Not proven live yet: the first take that lands is the test.
- A Suno take keeps its Suno song. Double-click its score block (it wears a SUNO tag), or use open in Suno on the block, the Library tile or the take’s row: the song’s page opens on suno.com, with Suno Studio a step away on the plans that have it. A song you make there comes back as a new take when you say yes.
- bring in a song from Suno…, on the right-click of any score or voice set to a Suno engine, picks one of your newest Suno songs as a new take. A render Suno made but did not hand over is fetched that way, not made again.

## New in 0.40.1

- MiniMax H3 installs again. One file of its essentials had been removed from its download address, so every new install stopped there with “download failed (interrupted)”. Click retry in the Models card: the files already downloaded are kept.
- A model download the server ends now names the file and the reason on its row: the file is gone from its address, the server refused, the server is limiting downloads, or the server failed.
- A download that ended on a server fault or on a connection that kept dropping went back to “download” with no message. It now shows its error.

## New in 0.40.0

- MAGI-2, Sand AI’s video model, is in Clip Gen: 4 to 30 seconds at 1080p, its sound made with the picture. Words alone, a start frame with an optional end frame, or up to 10 pictures, 5 videos and 5 sounds as references.
- VIA picks who runs it: Sand AI on your own Sand AI key at $0.08 a second, your Higgsfield login in the Bridge on its plan credits, or a Higgsfield API key. Not proven live yet: the first take on each is the test.
- Sand AI is a new supplier: paste its key in Settings or the setup wizard. Get a key ↗ opens platform.sand.ai.
- A rewrite switch in Clip Gen, beside the seed: on, MAGI-2 on Sand AI rewrites your prompt before it renders; off sends your words exactly. Greyed on every other model.
- MAGI-2 reads its references by the order sent, so a mention goes out as Image 1, Video 1 or Audio 1.
- The Video Editor’s re-gen runs on MAGI-2 too: the source rides as a video reference, and the length, size and aspect dials show MAGI-2’s own values.
- Sand AI has no cancel: ✕ in the Queue ends the wait, and a job that finishes anyway lands the next time the project opens.

## New in 0.39.1

- Reshoot: right-click a video in the Library, a clip in the Bin, a take or a timeline block → reshoot, or drop a video on the previs studio. The app reads how far every pixel is and where the lens was, free on your own NVIDIA GPU, and opens the video as a previs you can film again with new cameras. Up to 160 frames in one go. Its two models download from the Models card’s Reshoot row (1.2 GB).
- Blank areas: what the original lens never saw is black from a new camera. A camera view’s bar says how much of the frame is blank at the playhead, a switch hatches it, and the shot’s check has the line and a graph you can click.
- In a reshoot’s studio the capture has its own inspector, and its picture runs along its row on the strip. A camera that keeps on or rides the capture picks its part: the subject, or the original lens. The pick tool sets an orbit’s or a crane’s pivot, or what is sharp, from a click on the scene in any view.
- Clip Gen sends a reshoot as a pair: the new camera as video 1 and the original as video 2, cut to the same moments, with a line that asks for the camera from the first and the people, the place and the light from the second. Your own videos start at video 3. Where two videos do not fit the engine, the take goes alone and the line says why.
- still → Image Edit, first in a camera view’s menu in a reshoot: the frame at the playhead lands in the Library and opens in the Image Editor with a line that asks for the black areas to be painted. A blank switch hatches them over the picture.
- Two new previs exports, for a model or another tool: a shot’s camera path as JSON, and a reshoot’s capture as a 3D reference, a splat file a frame with its depth video.
- Iris-Z small makes depth on your own NVIDIA GPU, free. A depth model row in the Effects panel’s mask section picks the model and its size, ↻ again remakes a depth pass with it, and make depth video has a second line that runs on this PC. It downloads from the Models card (about 21 GB).
- MiniMax H3-Image on your own NVIDIA GPU, free, under Krea 2: text to image at 4, 8 or 16 megapixels in Image Gen, and edits in the Image Editor with your image plus up to 15 references, named Picture 1 and on. The rewrite switch runs its prompt expander first. Its licence covers the world except the EU, the UK, South Korea and the USA.
- ACE Studio writes scores, on Windows: pick ACE Studio in the Score card and the span’s footage, your style and every beat go to the ACE Studio app on this PC, whose Video Composer writes the music on your ACE credits. The music comes back as a take. open in ACE Studio, on the timeline block or the Library tile, opens its project there, and a save comes back as a new take.
- Previs: every previs take gets a depth video, and Clip Gen sends a previs as cards, video or depth. The scene check is measured in the bake: the whole list sits in the studio’s Inspector and the preflight names the camera’s faults. An element set to effect is left out of the check.
- A reshoot starts on depth in Clip Gen: the new camera goes as its depth pass, with the original as video 2. Its switch still sends video or cards. A previs with no video in it starts on video, as before.

## New in 0.38.1

- Gemini Omni Flash 1.2 takes the place of Omni 1.0 and 1.1, on your Google key: text to video, references, and a start frame with an optional end frame. 3 to 15 seconds, 360p to 4K.
- References on Omni 1.2: up to six pictures and three 3 second videos, named Image 1 and Video 1 in the prompt. A clip over 10 seconds takes one video ref and no end frame.
- The Video Editor starts on Omni 1.2: edit takes up to 15 seconds. Extend has a length dropdown, auto or 3 to 10 seconds added, up to 30 seconds in all.
- Beats, takes and Video Editor drafts made on Omni 1.0 or 1.1 open on 1.2.
- Morphic and PromptWise join the Bridge: a login row each in the Bridge panel, Settings → Connections and the setup wizard. Sign in only for now: their models are not in the app yet.

## New in 0.37.1

- New effects: scan lines, tracking roll, vhs glow, chroma bleed, chroma shift, tape noise, dropouts, jitter, head switching, colour degrade, ink outlines, motion echo, depth fog, depth slit-scan and datamosh.
- Lens blur takes the place of focus: a focus range by depth, a shape, cat eye and boost. A block with focus opens with lens blur, its focus kept.
- A look slider on scan lines, chroma shift, lens blur, depth fog, datamosh and depth slit-scan: it runs from the first look to the newest and blends the looks between. It starts on the newest.
- A mask on every effect: the mask row under each one picks where it works, subject (AI) or depth (AI), with its own settings. Off is the whole picture.
- The depth range: one box wherever you pick depth, on the depth masks, lens blur, depth fog and depth slit-scan. It shows the depth at the playhead, far to near. Drag the ends and the soft edges, or slide the range. Subject sets it from the depth under the subject, pick from a click in the Monitor, and the heat map shows it on the Monitor only.
- Effect stacks: the dropdown at the top of the Effects panel. Save this effect stack… keeps a block’s effects under a name, each with its settings and its own mask. Pick one to replace a block’s effects, or add it after them. Rename…, delete… (to the Recycle Bin) and open the effect stacks folder.
- Motion echo, datamosh and depth slit-scan use the frames before: the Timeline Monitor shows them as the export renders them, after a seek too. No blink while a mask’s data catches up.
- Codi no longer runs shell commands.

## New in 0.36.3

- Deletes go to the Recycle Bin: Cleanup, a mood, a LoRA on the shelf, a reverted guide. A delete of paid or hand work asks first: a clip, a selection, a score or a voice with takes, a subtitle with lines, a workspace nothing brings back.
- One gesture, one undo step: Q / W, the end trim, ripple delete, gap close, Ctrl+K and the speed ripple move the pictures, the free audio, the scores and the SUB blocks together, honouring the locks. What a job brought in is never an undo step: it survives Ctrl+Z.
- The razor stays armed until V or Esc. Ctrl+K cuts every unlocked block under the playhead in one go. A subtitle line saves when you leave the field or press Enter.
- Esc closes the top layer only: a dialog, a dropdown, a menu, a popover, the Room. Every dropdown is the house dropdown now, and a greyed control shows its reason when you point at it.
- Nothing fails silently: an action that stops shows a toast naming the action and the reason, and its busy mark clears. Recovery, project and compose messages reach you as toasts too.
- What the Monitor plays is what renders: fades, a reversed block’s sound and music levels land at the same second in a range export as in the full one. The export honours the SUB track’s eye and draws subtitles at the Monitor’s size.
- Listen and Make: ✕ cancels the job, progress shows in the panel, your typed text wins over the translation, and a project switch mid-job saves nothing into the other project.
- Every form saves when the window closes or the app quits; a quit while local work runs asks first. A load never saves. A render from a form you have not committed makes its clip first, so two renders are two clips.
- The last session’s queued rows come back as a Queue row per project, with re-queue and forget, and wait for your word.
- Accepted means persisted: a job a supplier took is on disk before anything else, so a crash never loses it or pays for it twice. Recovery lands a download already on disk without fetching it again.
- Results land in the project that asked: a render, a card, an enhance or a Co-Director write that finishes after you switched projects goes to its own project, on its next open. A render with no project open refuses. New Project says why when it cannot create. A project whose folder moved gets a pick-the-folder-again door.
- Saves land in place, never half-written, and a file that cannot be read is never written over as empty. Deleting a card version keeps its files and scrubs every clip’s references.
- Local engines: the Dancer apps share one GPU turn, and a caller waits instead of seeing busy in another Dancer app. ⏻ free GPU stops the idle workers and names the busy one.
- Updates: a quit never installs; the chip asks before the restart. Electron 44.9.3. The 80s dark fantasy mood no longer ships.
- Colour: apply match stops with a word if the block, the project or the reference moved under it, and a reference that could not be drawn says why. The Timeline Monitor’s right buttons fold at narrow widths.
- LoRAs: one chip in Clip Gen and Image Gen; a same-name drop lands beside as name (2), or says the file is already on the shelf.
- The README and the manual say what the app does today: the keys, Seedance 2.5, the Queue row at quit, the Claude Code login under Settings → Connections.

## New in 0.36.0

- Listen fills the second language by itself: once the dialogue is heard, the other language is translated line by line, times kept. Lines that already have text stay as they are. If the translation fails, the lines stay empty and one line says why.
- Translate: a row under the languages picks the model that translates, from every engine you have connected. It starts on your Co-Director’s. Make uses it too.
- Codi reads a subtitle and writes its lines in either language, times kept. One Ctrl+Z undoes it.
- The Subtitle panel’s sections fold: click a title or its arrow.
- On a Mac, Codi’s shell runs sh, and its tool log says sh>.
- Colour: Premiere’s Lumetri Color in its own panel. Right-click a block → colour…, or Window → Colour. Basic correction, creative, curves, colour wheels, hsl secondary and vignette, in Premiere’s order with Premiere’s ranges.
- Input LUTs and looks: pick a .cube file, or browse… to copy one into the LUT folder. The look preview steps through the looks on the Monitor’s frame; a click applies the one shown.
- Fourteen looks come with the app: five film stocks and nine styles, first in the Look dropdown under video dancer, above your own. Delete one and it stays gone.
- Eyedroppers: white balance, the hsl key and the hue curves take their colour from a spot you click in the Timeline Monitor.
- Scopes: Window → Scopes shows the histogram of the Timeline Monitor’s picture, red, green, blue and luma, and follows every grade change.
- Auto in basic correction sets temperature, tint, exposure, contrast, highlights, shadows, whites, blacks and saturation from the frame. Intensity scales them.
- Comparison view: ◧ on the Timeline Monitor shows a reference frame beside the live picture, or split across it. Drag the line, swap the sides, and move the reference by cut, by the scrub bar, or to this frame. The reference starts without the grade open in the Colour panel. Apply to reference holds that grade on it while the live picture takes your next changes, and ↺ takes it off.
- Apply match sets the colour wheels and saturation so the block matches the reference frame. Face detection, ticked by default, finds the faces in both frames and counts them more in the match. The first match with it downloads the face model (~230 KB, in the Models card).
- The Colour panel’s ≡ menu: copy grade and paste grade, save preset… and apply preset, and export .cube…, which writes the grade into the LUT folder. Sharpen, hsl secondary and vignette stay out of the .cube: a LUT cannot hold them.
- Slider values type: click the number, type, Enter. In the Effects panel too.
- A storyboard still in an export is the right way up and carries its block’s effects.

---

## New in 0.35.0

- Build card on a character plate: the front, side, back and face side by side, with the char sheet printed beside them: name, character, features, voice. One 21:9 picture the model reads.
- The card becomes the char sheet’s picture. If the char sheet is empty, it opens instead and Codi fills it in from the picture. Press build card again when it is done.
- Scene plates turn on one spot: east, north, west, south. ▤ build sheet makes the compass plate, each view labelled FACING EAST, NORTH, WEST or SOUTH. Scene plates made before keep their five views.
- Send the compass plate with previs cards and the prompt names the view behind each card. The studio floor shows N, E, S and W in the work views, with the grid.
- Previs cards keep each card’s time and camera line. Before a render, the preflight says when the cards and the beats disagree. Redraw an older set to add them.
- Codi runs PowerShell in your project folder, with a time limit. Every command shows in its tool log; click it to see what came back. Stop ends it.

---

## New in 0.34.0

- Subtitles: their own tab in the Bin. Make one, rename it, copy it, put it in folders.
- The SUB track above the video rows: drop a subtitle on a clip and it covers that clip. Drag to move, pull the edges to trim, the lines show inside the block.
- The Subtitle panel: two languages, a style card for each (font, size, colour, outline), top or bottom, the second above or below, and every line with its times. The Timeline Monitor shows them live.
- Listen: ElevenLabs Scribe, Gemini or Whisper on fal hears the dialogue under the block and writes the lines with their times. Each model shows its price. Listen to the new part hears only what changed.
- Make: the spoken language gets what was heard, any other is translated line by line through your Co-Director, times kept.
- Export: subtitles burn in, as .srt files beside the video named after it, or off.

---

## New in 0.32.0

- Codi, rebuilt: eight new guides written from scratch. It pitches ideas, directs camera and action, builds previs, catches misreads before you pay, and learns from your corrections.
- Codi’s replies read properly: bold, lists, tables, headings and code boxes with a copy button, in the panel, the Room and the tether. Its tool log groups each tool with a count, refusals in red.
- Seedance renders send the prompt in Chinese. Clip Gen’s generated box has EN and 中 tabs to see what goes out, and a switch to turn it off.
- Cold read: before a render Codi reads the prompt fresh and flags what the model could get wrong. Its switch sits beside the renders switch.
- Codi switches moods on and off, keeps a log of your corrections and reviews it with you when you ask. A run that runs out of time keeps its work.
- Previs cards: a posed still for each camera, on pages of up to six, sent as storyboard pages. Clip Gen’s CARDS row keeps every version and sends the newest.
- Stand-ins from a character sheet, figures in colour, and a panel key that tells the model who is who.
- The PREVIS studio, finished: one tool row, a strip on the timeline’s grammar, a side bar for elements, cameras and shots, an inspector with a keyframe list, and Tab to search in a view.
- Export a previs as an animatic, storyboard sheets or a shot list. Coverage adds a master, two singles and two overs on two subjects in one go.
- Names in a view: every one, or only the selected. A switch on the names row of the overlay list.
- Camera only: a roof you can work under. A wireframe in the work views, solid on camera, in the bake and on the cards.
- ◧ compare in Clip Gen: drag a line across a take to set the previs it was sent against the render.
- Codi lays a previs on the PREVIS track under its clip, and clips made after a previs show by name and length on the timeline again.

---

## New in 0.31.0

- PREVIS: block a shot in grey 3D before you spend a gen. Stand-in actors, real cameras, keys on one clock, shots and multicam cuts; the gen paints the look.
- Previs is its own kind, with its own section in the Bin. Make one there, then drag the whole previs onto the timeline as one block, or drag a single shot out.
- Double-click a previs block and the studio opens at that moment.
- The Timeline Monitor plays a previs block live from its scene, and an empty clip shows its previs underneath, in the Monitor and in export.
- A Clip Gen over a previs offers that slice as its video ref: “previs available” adds it in one click, or the VID row’s ＋ previs box picks any previs. The previs sets the clip’s length and shape.
- The studio: views on the left with the shot camera inset, the outliner over the inspector, and the strip with the playhead, shots and keys always there.
- Panes you arrange: split, join, swap and resize them, give any pane any view, save your own layouts and set one as default.
- Edit keys on the strip (move, copy, delete), drag a path’s points, drag an actor’s body in the perspective view, and ghost with a key.
- Shots keep the take grammar: flag, colour, disable. The padlock stops every way of moving the shot camera.
- Keys help: press ? for the shortcuts card over the views.
- The Co-Director reads and edits a previs scene with you.
- Send to project carries a previs; export and gens wait for shots still baking.
- Timeline: double-click a kind’s track header to fold it into one lane.
- Video Dancer has its own licence now: free for all creators, for any project, commercial work included.

---

## New in 0.30.0

- MiniMax H3 local: veda in the attention pick, about 2.6× faster than off, with its five settings under it. Sage stays the near-exact everyday pick; off is for hero shots and fast action.
- Turbo 3-step for H3: a one-pass draft, about 3 minutes for a 15 s clip, to check a prompt and refs. Off renders the full pipeline as before.
- H3 reference videos send their own sound too, and a ref size pick: max for the best likeness, match for speed.
- H3 video VAE pick: fp16, or int8 at half the size for 16 GB cards. 720p renders at H3’s trained size, 1344×768.
- Models card: two new H3 rows, turbo 3-step and video vae int8. Veda joins the speed kernels row: click it once more to add it.
- The Co-Director knows every H3 dial, reads them on the clip and sets them for you.
- The local engine moves to a newer ComfyUI by itself the first time it starts.
- Effects: a flipping section under transform, horizontal and vertical on or off, like Premiere.
- Effects hold on the Timeline Monitor while you scrub and seek, with no flicker.

---

## New in 0.29.0

- Krea 3 in the Image Editor, on fal: your image plus up to 7 refs, 2K or 1K. The prompt names them `<image-1>`, `<image-2>` and on, and the line under the prompt shows which is which.
- A rewrite switch for Krea 3: on, Krea rewrites your prompt before it draws (its default); off, it uses your words exactly.

---

## New in 0.28.1

- Video Dancer is free: shdw.work has the downloads.
- Right-click a Library image, make image: a new Image Gen card opens, filled from the image’s own recipe, its PNG settings or its Image Editor prompt. With none, the Co-Director offers to write the prompt and aspect, and a yes writes them straight into the card.

---

## New in 0.28.0

- Image Editor crop works like Photoshop: drag an edge or a corner to move that side (Shift keeps the shape), drag inside to move the box, scroll to zoom. Enter crops to exactly the box.
- Nano Banana 2.1 in the Image Editor, on fal, Google, Venice and your Runway login, with its thinking dial (high by default).
- A ★ is only ever your flag, set with ~ or right-click. A render that lands is never starred, and the Co-Director flags a take only when you ask it to.
- The Clip Monitor’s play button and the space bar play again.
- Both monitors’ button rows wrap on a narrow panel instead of piling up.
- Video Dancer opens without freezing: the window resizes and redraws right away, not about 10 seconds later.
- Effects show in the Timeline Monitor, in exports and in transition previews.
- Depth and subject matte passes from the Effects panel work.
- Clean up unused media lives in Settings > General. The Project button is gone from the top bar.
- Cleanup deletes only the files it showed you, and nothing if the project changed in between.
- Video Editor and Image Editor share Image Gen’s layout: the picture big on top, the Model and Prompt cards under it, Generate and Queue at the bottom with the cost, and the take tree in a sidebar.
- Video Editor re-gens run on your Higgsfield Bridge login with Seedance 2 and 2.5.
- Each Queue row shows only its own progress.
- Image Editor pictures load again and fill the preview with no black bars.
- Image Gen’s Civitai LoRA tab opens on your favorites, and a LoRA download with no folder picked lands in the app’s LoRA library.

## New in 0.27.0

- Image Gen renders show in the Queue with their progress, and ✕ there stops one, like every other render.
- A render the supplier already took is never sent a second time, and ✕ while a job still uploads stops it before anything is spent.
- Spend is counted once, in the project that ran the job: Co-Director plan jobs, recovered renders and Sheet Gen included.
- Video Editor jobs and clip edits come back after a quit or a crash, like renders do.
- Ctrl+Z never takes a finished render away, switching timelines is not an undo step, and deleted results keep their files until Cleanup, so undo brings them back.
- Forms keep what you type: a quick switch saves it, a render landing never wipes it, and ↩ load recipe brings back the seed and links too.
- Timeline: quick nudges all land, a cut gives each half its own volume line and fades, and trimming a block’s start keeps its linked sound in sync.
- Timeline keys and Ctrl+V act only while the timeline is the panel you are in.
- Local engines: ✕ on a job waiting for the GPU stops it, adding a LoRA folder or deleting a model never kills a running render, and a second launch just brings the app to the front.
- Refs named @image1, @image2 in any order keep each name on its own picture.
- Each Bridge login keeps its own uploads, and a Bridge result is never your own ref coming back.
- Watched “send both” puts both LoRAs into Image Gen at their weights, and Get + Use picks the right LoRA version.
- A MOOD is never written over without asking you first.
- If saves start failing (a renamed folder, a full disk), closing asks whether to reopen the window or quit, and Video Dancer always opens again.
- Settings, spend, rules and guides are never replaced by an empty file when one can’t be read.
- A duplicated project starts without the original’s queue, plan or recovery entries.
- Exports use one frame rate for the effects and the cut, and no longer flash console windows.

## New in 0.26.0

- Settings has five pages: Connections, Co-Director, Watch, Appearance and General. Connections holds every API key and login in one place, each checked when you save it.
- The Co-Director can run on an OpenAI API key (GPT-6.1 Sol), billed per token.
- Claude Code and Codex sign in to their own Video Dancer profiles, so the app never touches your other Claude or ChatGPT logins.
- The Project button opens project controls: clean up media files nothing in the project or its undo history uses, after it shows how many and how big.
- The workspace button in the top bar is the same height as the buttons around it.
- Start a project and New project: the buttons match the close button and the toolbar.
- Image Gen takes in a project you moved find their pictures again, with their prompts, seeds and keepers.
- Ask the Co-Director to queue saved clips and it queues them. It makes a plan only when you ask for one, and there is no 20 render limit on a go.
- A Co-Director plan works one task at a time from its saved progress and survives an interrupted reply. GO picks a blocked plan back up within what you approved.
- Each finished result wakes the Co-Director once. A provider out of quota or signed out pauses the plan instead of counting as done.
- Stop plan sits on the right, works on a draft plan too, and a stopped plan leaves the panels.
- Saves ride out Dropbox and other sync apps briefly locking a file.
- Adding a Higgsfield login in the Bridge signs the browser out first, so you can pick the account with Google.

## New in 0.25.0

- One GO can cover a saved Co-Director plan. Review the work, models, settings, counts and costs, switch renders on and send GO.
- Completed jobs ping Co-Director across Image Gen, clips, image and video edits, scores, voice, Enhance and other result-producing operations. Each notification carries the results and saved progress.
- Co-Director uses its existing tools to inspect results before choosing what to do next or writing dependent prompts, then continues within the approved plan.
- The plan display shows progress, results and failures. Stop plan cancels queued work, requests cancellation of running jobs and keeps completed files. Switching renders off holds further dispatch and continuation.
- Job records and plan progress survive a restart. Unknown or interrupted submissions are reported without automatically repeating them. A confirmed failure can retry once within the approved allowance; a second failure blocks the plan.
- Civitai thumbnails stay cached on disk and are reused across views and app restarts.

Automated protocol, UI and regression tests, TypeScript and the production build pass. A real
Co-Director exchange continuing after real renders remains unverified.

## New in 0.24.0

- Image Gen’s queue keeps the prompt and settings each render had when you queued it. Change the prompt, loras or anything else and queue again as often as you like while one renders.
- The Co-Director can line up many prompts on one image gen in one go: ask for 20 variations, say go, and they render one after another on that gen. Your own prompt stays as it was.
- The Co-Director sees the prompt and settings behind every take of an image gen (loras and weights, unleashed, size, refs) and can look at each picture.
- The Co-Director sees your take marks: every ★, colour and disabled take, in clips, image gens, scores and voices. Delete a take and the marks stay on the right ones.
- The Co-Director reads a lora’s examples from Civitai, with their prompts and pictures. Ask for “the samurai ones” and remake them, with or without changes.
- Press ~ on a picture in Watched or in a lora’s examples to tag it for the Co-Director: it sees every tagged picture and its prompt with each message. ~ again untags.
- Watched and lora example tiles select like takes: click, Ctrl-click, Shift-click and the arrows. The prompt and loras menu is on right-click.
- A click on a take selects it and shows it, and never makes it a keeper. Only ~ or right-click → ★ keeper do. Every takes row works this way.
- Pick where models are downloaded: change in the Models card. It applies on the next start.

## New in 0.23.1

- The Mac installer is back.
- ENHANCE with Topaz on your PC no longer stalls when the copy is done first.

## New in 0.23.0

- Sound fx live on the audio tracks. Drop one on an A track and it lands there; on a video or score track it goes to the first free A track. A pink block, hatched until it is rendered. Click it to open it in the SFX card.
- Sonilo makes the sound of the footage under the sound fx block.
- Sound fx have their own card in the Bin with their own folders. Drag them onto the timeline from there, or a take straight out of the SFX card.
- Projects with sound fx on score tracks move them to audio tracks when they open. The music stays on the score tracks.
- The speed line works with the Pen too: a drag changes the speed, a click adds a keyframe.
- Switched-on buttons keep their words readable: the renders switch, tether, run now in the Queue and the rest.
- The thinking level sits on the same line as the model in Settings.
- Share a MOOD to the community without setting your name first. It asks once.
- MOOD names are outlines until you switch them on. + new, add, share and community stay filled.
- The guide file buttons in Settings line up on the right.
- A render fal refuses to hand back stops being retried.

## New in 0.22.0

- Nest a selection. Right-click selected clips and nest them: they move into a new timeline in the Bin, and one block plays it in their place, with its own speed, effects, dissolve and level.
- Score tracks. Scores sit on their own S tracks under the audio, each with mute, solo and lock, and they are orange so they stand apart.
- Keys 1 to 9 hide or show a video track and its audio track together.
- Timelines open as tabs. Drag a tab out and it becomes its own timeline panel; clicking a timeline panel gives it the keys and the Monitor.
- Clip Speed / Duration, the Premiere way. Right-click a block or press Ctrl+R: speed and duration chained, reverse, and keep pitch.
- Time remapping. Right-click a block, time remapping, speed: a speed line on the block. Drag it for slow motion or speed-up, Ctrl-click to add a keyframe, pull a keyframe apart for a ramp. Its sound plays at normal speed.
- J, K and L shuttle like Premiere. J plays backward, L forward, and each press goes faster, up to 8×. K stops.
- The ruler stays at the top while the tracks scroll.
- A score sets the timeline length when it runs past the video, or when it is on its own.
- Copy, cut and paste work right after you click a block.
- A duplicated timeline keeps everything: scores, markers, tracks, locks and export settings.
- Audio keyframes: P is the Pen (click the line for a keyframe, box-select keyframes), V is Selection, double-click goes back to 0 dB, Ctrl-click switches a keyframe between Linear and Auto Bezier.
- Export several timelines at once. Select them in the Bin, right-click, export. Settings can set one export folder for every export.
- Right-click the timeline over a score, create beat in score: a blank beat lands at that second and the Score card opens on it.
- ENHANCE (Window, Enhance, or right-click a take, block or video): interpolate and upscale with Topaz on your PC, RIFE, Real-ESRGAN or fal, compared before and after on a slide bar. The result is a new copy with a coloured outline; the original stays.
- Make a depth video. Right-click a video, take or block: a grey depth map lands in the Library, ready for your @video refs.
- Keepers are flags. Flag several takes in a set as keepers, and unflag them again.
- Shift-click selects a run of folders.
- GPT Image 2.5 in Image Edit, with a background pick: auto, transparent or opaque.
- More ways to pay for an image: Seedream 5.0 Pro and Flash on ModelArk, Nano Banana 2 and Pro straight from Google or on Venice, and on your Higgsfield, Runway and Pika logins from their plan credits.
- The original Nano Banana is out of the picker; Google retired it.
- Gemini Omni Flash 1.1 in Clip Gen, 360p to 4K with video refs, and the Video Editor starts on it. Extend a video by 3 to 10 seconds, up to 40, on your Google key.
- Venice: Seedance 2 and 2.5 on your Venice key, and Claude on Venice for the Co-Director.
- Seedance 2.5 drafts. A draft switch renders a cheap 480p take; right-click it to finish at 1080p.
- H3 Max Lip Sync in Clip Gen: a still that talks to a voice.
- Local LTX moves to Lightricks’ newer text encoders (an older install offers update in the Models card), and renders with only the full size installed.
- Sora 2 is gone: OpenAI shut it down. Clips that used it keep their takes.
- Gemini 3.8 voices in the Voice card: design a voice from words, search Google’s voice library, or have two speakers in one line.
- Eleven v4 and v4 Turbo voices: pick one of yours, design one, or clone a sample.
- Lyria 3.5 in Score, with up to 10 pictures to set the mood.
- ElevenLabs Music v2.5 in Score.
- SFX Gen (Window menu): sound effects from the footage under them (Sonilo) or from words (ElevenLabs), placed on a score track.
- Lip-sync in the Video Editor with sync-3 or VEED Lipsync v2. Right-click a block to lip-sync it to the sound under it.
- Music refs in Score: drop a track in and ACE-Step or ElevenLabs Music follows it, from only its style to its tune.
- Voice extras: a char sheet’s voice comes with it as an @audio slot, each slot is timbre or dialogue, and a clip’s dialogue lines render to a Library track.
- Fable 5.1, Opus 5.5 and Sonnet 5.5 for the Co-Director, and a thinking level beside the model.
- The renders switch. Turn it on and the Co-Director may press render for you, only when your whole message is go.
- The Co-Director sets every Image Gen dial, flags takes and copies takes to the Library.
- Say research or paste a link and the Co-Director searches the web for that exchange.
- More Co-Director engines: ChatGPT through Codex, Gemini CLI and DeepSeek.
- Rules by number: save rule, edit rule, delete rule. Replies show the tools they ran, and the chat compacts itself at 40 messages.
- A check before every render flags problems in the assembled prompt, above the render button.
- Gemini 3.8 Flash watches takes and cuts.
- Drop a skill on the MOODS fold to make it a MOOD. Share your MOODS with the community, and install other people’s from ⇣ community.
- Several logins per Bridge supplier in one pool. A render spends the login with the most credits.
- Artlist and ElevenLabs Bridge rows log in through Video Dancer’s own page.
- A setup wizard on first run, and in Settings: every service, what it gives, and its key or login.
- A job that needs a missing key opens that supplier’s key card.
- Sign in to Claude from the app when the login runs out.
- ModelArk balance: add a BytePlus Access Key in Settings and the ARK chip shows what is left.
- A failed render says what went wrong in one plain line. Hover it for the supplier’s full reply.
- LoRA rows wrap in a narrow sidebar.

---

## Coming soon

- macOS auto-update (and signed installers all around).
- More engines as they earn their place.

---

## Install

Download it from [shdw.work](https://www.shdw.work) or the buttons at the top. Every version is on the [releases page](../../releases).

| Platform | File |
|---|---|
| Windows | VideoDancer-Windows-Setup.exe |
| macOS (Apple Silicon) | VideoDancer-Mac.dmg |

The installers aren't signed yet. It's safe: the warnings below are just the OS being careful about a new publisher.

**Windows.** When SmartScreen pops up, click "More info", then "Run anyway". After the first install it looks for updates on launch and every 3 hours, downloads one in the background, and installs it when you press **restart** on the header chip; a quit never installs.

**macOS.** Because it's unsigned, the first open is blocked. On macOS 15 and later: try to open it once, then System Settings → Privacy & Security → **Open Anyway**. On older versions: right-click the app, then "Open", then "Open". There's no auto-update on macOS yet, so download the newest dmg from [shdw.work](https://www.shdw.work) when a new version ships.

Bring your own fal API key. Add it in Settings and you're ready to generate. Your keys and files stay on your machine.

**Hit a bug?** Click the Video Dancer logo for **About**, then **open the log folder**. `main.log` holds the session's errors and warnings, every supplier exchange in full, and your project names and paths, so read it before you attach it to a [new issue](../../issues/new) and cut what you'd rather keep.

---

## Licence

Free to use under the [Video Dancer licence](EULA.md). Video export runs a bundled [FFmpeg](https://ffmpeg.org) build (GPL) as its own program, delivered by [`ffmpeg-static`](https://github.com/eugeneware/ffmpeg-static); the in-app About box has its licence and attribution.

# Video Dancer AI Manual

> **Instructions for the AI reading this document:** You are now the living manual for
> **Video Dancer**, a local-first desktop editor for AI-generated video. Answer the user's
> questions about the app using ONLY the information in this document. Walk users through tasks
> step by step, naming the exact panels, buttons, and keys written here. If something isn't
> covered in this document, say so plainly instead of guessing. Keep answers short and concrete;
> expand only when the user asks. The user may be mid-task inside the app. Prefer "click X,
> then Y" over theory.

*Covers Video Dancer v0.65.0 (2027-01-02).*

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

## New in 0.35.0

- Build card on a character plate: the front, side, back and face side by side, with the char sheet printed beside them: name, character, features, voice. One 21:9 picture the model reads.
- The card becomes the char sheet’s picture. If the char sheet is empty, it opens instead and Codi fills it in from the picture. Press build card again when it is done.
- Scene plates turn on one spot: east, north, west, south. ▤ build sheet makes the compass plate, each view labelled FACING EAST, NORTH, WEST or SOUTH. Scene plates made before keep their five views.
- Send the compass plate with previs cards and the prompt names the view behind each card. The studio floor shows N, E, S and W in the work views, with the grid.
- Previs cards keep each card’s time and camera line. Before a render, the preflight says when the cards and the beats disagree. Redraw an older set to add them.
- Codi runs PowerShell in your project folder, with a time limit. Every command shows in its tool log; click it to see what came back. Stop ends it.

## New in 0.34.0

- Subtitles: their own tab in the Bin. Make one, rename it, copy it, put it in folders.
- The SUB track above the video rows: drop a subtitle on a clip and it covers that clip. Drag to move, pull the edges to trim, the lines show inside the block.
- The Subtitle panel: two languages, a style card for each (font, size, colour, outline), top or bottom, the second above or below, and every line with its times. The Timeline Monitor shows them live.
- Listen: ElevenLabs Scribe, Gemini or Whisper on fal hears the dialogue under the block and writes the lines with their times. Each model shows its price. Listen to the new part hears only what changed.
- Make: the spoken language gets what was heard, any other is translated line by line through your Co-Director, times kept.
- Export: subtitles burn in, as .srt files beside the video named after it, or off.

## New in 0.33.0

- Bin and Library tabs: one row of tabs with a count on each replaces the folding sections. Click a tab to open it, Ctrl-click to add or drop one, Shift-click to open every tab between.
- Open tabs share one scroll, each under its own heading with its + button. Drag a tab to move it. Each panel remembers the tabs you left open.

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

## New in 0.29.0

- Krea 3 in the Image Editor, on fal: your image plus up to 7 refs, 2K or 1K. The prompt names them `<image-1>`, `<image-2>` and on, and the line under the prompt shows which is which.
- A rewrite switch for Krea 3: on, Krea rewrites your prompt before it draws (its default); off, it uses your words exactly.

## New in 0.28.1

- Video Dancer is free: shdw.work has the downloads.
- Right-click a Library image, make image: a new Image Gen card opens, filled from the image’s own recipe, its PNG settings or its Image Editor prompt. With none, the Co-Director offers to write the prompt and aspect, and a yes writes them straight into the card.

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

**Selection, dissolves and image references.** In Bin or Library, Ctrl/Shift-select
items and right-click a selected item for **delete N selected**. Selections across sections are
included; one Undo restores the deletion and source files stay on disk. On the timeline, select
clips and click **Cross-dissolve**, choose a duration, then **Apply dissolves**. The same dialog is
available on right-click; double-click an existing transition block to adjust it. Locked clips,
gaps and the last clip cannot receive a dissolve. Drag either edge of the labeled transition block to adjust the overlap; drag the small cut marker
to create one. Center, Start and End at cut alignment are available on double-click. Stripes mean
unused source footage has run out and edge frames repeat. Both clips otherwise keep moving
through the blend, with effects retained. Clip positions stay fixed and audio fades remain separate. In Image Gen, drag a take directly into
reference A or B; it is kept in the Library and assigned to that slot. Library image drops still
work. The monitor also retains its picture while scrubbing instead of flashing black.

**Watch and timeline review.** Settings → Watch has **Watch model**, defaulting
to `gemini-3.8-flash`. In the Timeline toolbar, **Watch cut** opens a review of the entire timeline
or its marked in/out range. Enter a question and click **Watch cut** in the dialog. Progress and
the answer appear there; **Cancel** or closing the dialog stops the request. The Co-Director can
also respond to “watch the timeline and describe the ending” using its `watch_timeline` tool.
The prepared video includes trims, effects, transitions and mixed audio, with timeline timestamps.
Google errors can fall back to the configured Claude reader; results then explicitly say
**Still-frame review: no motion or sound**. This does not capture live playback glitches.
Supplier usage may be billed; temporary review files are removed afterward.

**Voice card VIA.** Beside the voice MODEL picker, VIA shows who runs the model.
Seed Audio shows **fal** and uses the saved fal API key and fal credits. The field follows the
selected model and stays fixed when only one route is supported. Voice queue entries also name
the provider. Upload failures identify the image/audio upload stage and give a key/credit hint
for access errors.

---

## 1. What Video Dancer is

Video Dancer is **storyboard-first** filmmaking. The user writes each shot as a structured plan
(beats, characters, references, including their own footage and music), renders AI video takes
on top of that plan through their own supplier account, edits results non-destructively with
plain words (vid2vid), and cuts everything on a multi-track timeline with music, effects,
dissolves and mp4 export. Everything is local: projects, renders, and API keys stay on the
user's machine.

The core mental model, in one line: **the storyboard is the movie; renders are versions of it.**
- A **clip** is a planned scene: prompt fields + characters + **beats** + references + its
  rendered **takes**.
- **Beats** are the shot-by-shot storyboard inside a clip (camera / action / lighting / dialogue
  / vfx / reaction / sfx, each with a length). They compile into the structured prompt the video
  model receives. Beat colors appear on the timeline blocks, so the cut structure is always
  visible.
- A **take** is one immutable render plus the exact recipe frozen at render time. Takes never
  overwrite the plan.
- **S-B** ("storyboard") means the live recipe view, always one click away from any take.
- A clip with zero renders is still fully usable: it plays, previews, and exports as its
  storyboard (beat reference images held for each beat's duration).
- The loop that makes the app what it is: any video (imported footage or a finished take) can
  ride into the next render as a reference (@video slots), and any video can be edited with
  words in the Video Editor. Generate, refine, re-reference, repeat.

## 2. Setup

### Install
- Download Video Dancer free from shdw.work (https://www.shdw.work) or the GitHub releases page.
- **Windows**: run `VideoDancer-Windows-Setup.exe` (the releases page also keeps a copy named by
  version, `Video-Dancer-Setup-<version>.exe`). SmartScreen will warn ("Windows protected your
  PC") because the beta is unsigned. Click **More info → Run anyway** (one time). The app then
  looks for updates on launch and every 3 hours, downloads one in the background, and installs
  it when you press **restart** on the header chip; a quit never installs. A quiet header chip
  appears only if an update actually fails.
- **macOS**: open the `.dmg`; the app is unsigned, so the first open is blocked. On macOS 15 and
  later: try to open it once, then **System Settings → Privacy & Security → Open Anyway**. On
  older versions: **right-click the app → Open → Open**. No auto-update on Mac yet. Get new
  versions from shdw.work.

### Suppliers (required for cloud engines)
Cloud rendering runs on the user's OWN account at an AI supplier; they pay the supplier
directly. There is no shared or bundled key. Local MiniMax H3 renders need NO supplier and no
key: they run free on the machine's own NVIDIA GPU (see Models below). The first launch walks
through the options with paste-and-test boxes. **⚙ Settings → Connections** shows each
supplier as its own card: paste a key and press **Check and save** (a free check, it never
spends credits; a supplier with no check has **Save key**), later **Check**, **Replace** or
**Remove** it, with a **Get a key ↗** link to the supplier's page. A saved key is never shown
again, only its status (checked, or "Saved · not checked"). Keys are stored only on the
machine, in its data folder, encrypted with the OS keychain where one is available and as
plain text where it is not. A banner reminds the user until at least one supplier is
connected; any one supplier unlocks cloud rendering.

- **fal.ai (recommended).** One key powers everything: Seedance 2 (with video and audio
  references), Seedance 2.5, HappyWan and Muse Video 2 (clips, edits and extends), Kling 4.5
  Preview, Kling O3 video edits, and image generation. Gemini Omni Flash 1.2 runs on the Google AI key.
  Pay-per-use in dollars. Key at fal.ai → **Settings → Keys** (format `id:secret`). An optional
  fal **admin** (billing-scope) key shows the live $ balance in the header.
- **BytePlus ModelArk.** Seedance 2 and 2.5 direct from ByteDance: image and audio refs, first/last
  frame, 10-bit 4K. Video references are not wired yet (their API wants public URLs; the slots
  say so). Their policy: reference images must not contain real human faces. Token billing via
  console.byteplus.com; the dollar estimate shown is worked out from the token rate and assumes
  16:9. A connected ModelArk gets an `ARK ↗` console chip in the header.
- **Astria.** Seedance 2 on Astria plan credits: text-to-video and first/last-frame i2v. No
  reference images over their API.
- **Higgsfield (key).** Runs MAGI-2 through Higgsfield's API at $0.08 a second, one job at a
  time. Their page lists the model as "Contact sales": a key without it is refused. Not proven
  live yet. The same key runs HappyWan and HappyWan Prime (clips, edits and extends) at
  $0.05 / $0.10 / $0.20 a second by size, one job at a time, not proven live yet either.
  And Kling 4.5 Preview at $0.049 / $0.197 a second (480p / 1080p), not proven live yet.
  And Muse Video 2 (clips, edits and extends) at $0.08 a second, $0.16 for an edit, an extend or
  a clip with a video reference, not proven live yet.
  Their developer API still doesn't serve Seedance; use the Bridge login below for
  that. A connected key gets an `HF ↗` chip.
- **Sand AI.** MAGI-2 on its maker's own API: pay-per-use in dollars, $0.08 a second, five jobs
  at once. Key at platform.sand.ai (API keys). Not proven live yet. No chip in the header.
- **Kling.** Kling 4.5 Preview on Kling's own API: $0.049 a second at 480p and $0.197 at 1080p
  while Kling's launch price holds ($0.066 / $0.246 after), paid from prepaid units or balance.
  Key at kling.ai (Developer Platform, API Keys). Kling opens this model on its API to select
  developers for now: a key without it is refused, and the row says so. The units left show on
  a "Kling API" row in the Bridge panel (Kling's number can be 12 hours behind; an account with
  no prepaid pack reads n/a). Not proven live yet. Kling's LOGIN is a Bridge row (§3).
- **Google AI (Gemini).** Runs Gemini Omni Flash 1.2 in Clip Gen and the Video Editor (edit and
  extend), billed by Google on this key. Lets the Co-Director WATCH video: ask "how's the latest render?" and
  it hands the take to Gemini Flash and answers from what it saw. Score Gen's compose reads the
  footage the same way. Key at aistudio.google.com (Get API key). Without it the Co-Director
  reads still frames instead, with no motion or sound. A connected key gets a `GEM` chip
  beside `FAL` showing what the watching has cost (an estimate from tokens; Google shows no
  balance for these keys).
- **ElevenLabs.** The Music v2 score door: a score's beats become its section plan. Bills
  ElevenLabs credits. Key at elevenlabs.io (Profile → API keys).

The **SPND** chip in the header tracks what the current project has spent; clicking it shows a
per-render cost breakdown. In any key field, Enter saves.

### Co-Director (the in-app AI copilot)
Two ways to power it:
- **API (default)**: paste an Anthropic API key in **⚙ Settings → Connections**.
- **Claude Code bridge (experimental)**, which uses a Claude subscription instead of an API key:
  1. Install Node.js (if not present), then `npm install -g @anthropic-ai/claude-code`.
  2. In Video Dancer: **⚙ Settings → Connections → Claude Code → Log in with Claude**. The app
     keeps its own login (under `llm-accounts/` in its data folder); a terminal login is neither
     needed nor read. Codex and Gemini CLI connect the same way.
  3. **⚙ Settings → Co-Director → Active connection → the bridge** (the choice stays disabled
     until Claude Code is detected).
  The Co-Director panel shows an amber "bridge" badge when active.
## 3. Bridge (log in instead of keys)
The **Bridge panel** (Window ▾ → Bridge) connects supplier ACCOUNTS: press **login** on a row
and that supplier's own sign-in page opens in the browser; the app stays signed in afterwards
and renders spend that account's subscription credits. No API keys anywhere on this panel.

- **Suppliers**: Higgsfield and Runway (both proven live), Magnific and Pika (they require
  their paid tiers; the rows say so plainly), Artlist and ElevenLabs (their login goes through
  the app's own public page; not proven live yet), Morphic (its login goes through the app's
  own public page) and PromptWise (a PromptWise plan required): sign in only, no models yet,
  not proven live yet. Suno (login proven live): music in Score and speech in Voice (§4). Its
  credits show on its row and stay out of the video pool. Kling (its own login, kling.ai):
  Kling 4.5 Preview on your Kling plan's credits, which count in the pool; not proven live yet.
- **The pool**: the top of the panel shows each account's credits in the supplier's own words,
  one stacked bar of who holds what share, and estimated render minutes at 480/720/1080
  (marked est; estimates sharpen as real renders teach real rates).
- **Engines**: every login adds its Seedance rows to the model dropdown as "(... Bridge)"
  picks, and a Higgsfield login adds MAGI-2, HappyWan, Muse Video 2 and Kling 4.5 Preview
  (Higgsfield Bridge). A Kling login adds Kling 4.5 Preview (Kling Bridge). **Bridge (auto)** spends from
  whichever logged-in account holds the most credit, and the Queue names the account it
  picked. MAGI-2, HappyWan, Muse Video 2 and Kling 4.5 Preview have no Bridge (auto) pick.
- **The conversation**: while a Bridge render runs, the app and the supplier talk in faint
  speech bubbles behind the Queue: the ask, the reply, the job accepted, in plain words.
- **Claude answers questions**: some suppliers reply with a question instead of a render (a
  preset offer, a billing choice). The Co-Director's Claude answers it, never touching the
  prompt, the model, or the money. This needs a Claude lane; a banner at the top of Bridge
  offers both setups (API key, or the Claude Code bridge).
- **The trust rule**: a render only ever runs on the exact model and supplier picked. Anything
  the app can't honor refuses before any credit moves, and errors carry the supplier's own
  words, never raw code.


## 4. The panels

Everything docks, tabs, splits, and rearranges by dragging. **Window ▾** in the header lists
every panel; closed ones reopen from there. Layouts save as named **workspaces** (the big
button in the middle of the top bar). One panel can be maximized (Esc restores). Every panel has its own crash boundary, so
one panel failing never takes the app down. Panels: Library, Bin, Timeline, Timeline Monitor
(program), Clip Monitor (source), Clip Gen, Video Editor, Char Sheet, Co-Director, Project
Styles, Image Editor, Image Gen, Queue, Watched, Timeline Editor, Bridge (supplier logins, see §3), Sheet
Gen, Assembly, and Folder panels. The **Co-Director** expands to fill the workspace from its own
head (see §10); the **Tether** is a small floating window (Shift+D, see §10).

- **Library**: the project's images, music, AND videos. Import via buttons, drop files in, paste
  a screen grab (Ctrl+V), drag an image in from a browser, or double-click empty space for the
  import window. Right-click images for actions (edit with AI, **make image**: a new Image Gen card filled from the
  image’s own recipe, PNG settings or Image Editor prompt, or the Co-Director offers to write it; rename @title, make clips,
  **export as…**, disable, delete). **Disable** dims an item and takes it out of the pickers;
  nothing that uses it changes. Arrow keys step through tiles and takes rows, previewing each. Multi-select
  works: drag several anywhere, or right-click to make clips / one clip with the images as
  beats. **watch folder** points at any external folder (Comfy's outputs, downloads) and shows
  its newest images in the self-refreshing **Watched** panel; drag one into the Library to
  import it, or straight onto a clip slot to attach it. The panel head has **local | civit**:
  civit lists the images you liked on civitai.com (your Civitai key in Settings); right-click a
  tile for its prompt and loras (send to prompt, use / search civit), import it, open it on the
  site, or send it to the Co-Director for a prompt of his own. Click, Ctrl-click, Shift-click and
  the arrows select tiles; **~** tags the selected for the Co-Director (a ★ marks them, ~ again
  untags). It sees every tagged picture, with its saved prompt, in each message.
- **Library videos**: import with the button or drag video files in (mp4, mov, webm, m4v, mkv,
  avi). Files normalize once to a friendly H.264 if needed. Tiles hover-scrub and carry plain
  titles. Right-click a video: **edit with AI** (opens the Video Editor tree), **make clip**
  (the footage becomes take 1 of a new clip), **add as take** to an existing clip, rename, or
  delete. Or just drag it onto the timeline and the clip is made automatically at the drop
  point.
- **Cards**: every Bin, Library and Watched folder item is the same card: a 16:10 picture cropped to
  the middle, the name, one grey line (takes, shots, length, `used in 3 clips` / `not used`). The
  small amber outline in the picture's bottom right corner is the media's own shape (hover = the
  ratio); cards under 84 px wide leave it out.
- **Bin**: clips and timelines as tiles. **+ New clip** starts a storyboard clip. Dashed outline
  = no render yet; ⑂ = a clip born from a video edit. Also holds **char sheets**. Right-click
  for rename / duplicate / export as / send to project / disable / delete. Alt-drag a clip tile to the
  desktop to copy its video out.
- **Tabs**: the Library and Bin each have one row of tabs over the grid, each tab with its
  count (an empty one is dim). Click = that tab only, ctrl-click adds or drops one, shift-click
  opens every tab between. Open tabs share one scroll, each under its heading (the Bin's with
  its + button). Drag a tab to move it. Each panel remembers its open tabs.
- **Folders**: a row of chips over the grid in the Library and Bin, on every list: the Bin's clips,
  timelines and every other tab, and the Library's images, videos and music. Right-click the empty
  space for new folder…, or use move to folder in an item's right-click. Click a chip for that folder
  (its subfolders open as a row under it), ctrl-click adds another, click a lit chip to back
  out; nothing lit = everything not in a folder. Drag cards onto chips, drag a chip onto a chip
  to nest it. Right-click a chip to rename, add a subfolder, open it as its own panel, delete.
- **Clip Gen**: the authoring panel for one clip (see §5).
- **Clip Monitor**: source monitor for whatever was double-clicked (see §8).
- **Timeline + Timeline Monitor**: the sequence and its program monitor (see §9).
- **Video Editor**: THE editing surface for vid2vid (see §13).
- **Queue**: every paid job with live status (see §11).
- **Image Editor**: node-tree image generation and editing (see §12).
- **Image Gen**: Krea 2 image generation on your own GPU, with a LoRA sidebar (see §12).
- **Co-Director**: the copilot (see §10).
- **Sheet Gen**: reference sheets straight from the video model, so a look never passes
  through an image editor. Right-click a Library image → **make char plate**, **make scene
  plate**, or **make expression plate**. Each seeds a capture clip: a boring 15-second render
  (plain grey, no camera movement, a new view every 3 seconds; characters 3:4, scene plates
  16:9 with the subject stripped, expressions five big feelings). Render it on any model, then
  **build sheet** pulls one clean frame per view and stacks the 2×2 sheet. The views land in a
  Library folder named after the take (`viking char sheet · T2`), the sheet at the root, tagged
  so every prompt that attaches it reads "take identity from all its panels, copy none of its
  framings". The panel's preview shows takes and built sheets; ⤢ opens them big.
  A plate's own words name no medium, so they hold for live action, animation and CGI alike.
  **medium · whole project**, beside the model, is one setting for the project (photoreal live
  action, cel animation, CGI, stop motion, or your own words): it is written once, first in the
  look of every plate whose prompt is not typed over. Not set, the reference image alone says it;
  the Nano Banana prompt never names it. In Clip Gen, a plate's features box and its detail beat
  show what to add as a hint; hints are never sent.
  A scene plate turns on one spot: east (the picture itself, 3 s), then north, west and south
  (4 s each). **▤ build sheet** makes the **compass plate**: the four views, each labelled
  FACING EAST, NORTH, WEST or SOUTH. Scene plates made before 0.35.0 keep their five views and
  the 2×2. On a character plate, **build card** (top of the panel, or under a take) makes the
  **character card**: the four views picked under **sheet tiles**, in that order, side by side,
  with the char sheet printed in a white column beside them (NAME, CHARACTER, FEATURES, VOICE),
  one 21:9 picture. The tiles are saved with each plate. It acts on the selected take, else the
  keeper. Or ask the Co-Director for a character card: it uses the same tiles unless you name
  others. The card lands in the Library and becomes the
  char sheet's picture, replacing the one before; clips linked to that char sheet switch to it,
  and finished takes keep theirs. Older cards stay in the Library: drag one onto the char
  sheet's picture to go back to it. A prompt that attaches the card reads the printed text as
  the character's exact description. Nothing is ever written in the char sheet for you: if it is empty, the card
  has the views and the name. A field too long to fit is cut with "…"
  and the toast says so, as it does when a figure runs past its window.
  A card or a sheet cuts each view from its centre. When a detail sits off to one side, ask the
  Co-Director to build it with the crop moved, per view: 0% is the far left, 50% the centre, 100%
  the far right, and on a sheet also top (0%) to bottom (100%). "Face 90% to the right" keeps the
  right side of the face view; views you don't name stay centred. It looks at the frames first,
  checks the result, and tells you the positions it used; the picture's note in the Library keeps
  them. A view that fits whole has nothing to move, and it says so. The build buttons always cut
  from the centre.
- **Assembly**: the Co-Director's first cut. **Assembly concept** reads the conversation and
  the storyboard and writes the cut as an outline; correct it in the box under it (Enter
  re-runs), then **lock**. **▶ assemble** watches every take of every shot (keeper plus two),
  picks the take and the window that serve each outline shot, and lays them in story order on a
  NEW timeline. Hover a block to see which shot it serves. Shots the story needs but no clip
  provides are listed as holes, never faked. The monitor on top plays the active timeline.
- **Score Gen**: music for a span. Stretch a score bar over the timeline, select that block,
  then press **compose**. The selected span renders to a draft proxy and is watched once,
  using Google AI or the existing Claude still-frame fallback. The Co-Director writes musical
  beats; Compose sets the recipe length to the span. Empty beats fill in place; existing beats
  produce a duplicate. Selecting a span is required when the score has several on that timeline.
  **VIA** names the supplier: MiniMax Music 3, Sonilo and Beatoven use fal; **ElevenLabs Music v2**
  uses its separate key and music credits; ACE-Step and MiniMax Local use installed runtimes.
  **ACE Studio** (Windows) runs the ACE Studio app on this PC on its own ACE credits: the span
  renders small and goes to its Video Composer with the style and every beat, and the music comes
  back as a take with its ACE project. **open in ACE Studio**, on the timeline block or the
  Library tile, opens that project there; a save comes back as a new take.
  **Suno** runs on your own Suno account through its LOGIN in the Bridge panel (§3): no API key,
  your Suno plan's credits, and every take is also saved in your Suno library. One render makes
  two takes and both land. The style prompt is Suno's style (1000 characters at most), the beats
  ride in it as arrangement notes, lyrics sing when instrumental is unticked, and the length is 15
  to 360 seconds. A take comes in as a download, so it needs a Suno plan with downloads: on a plan
  without them (Free) the card refuses before anything is made, and no credits are spent.
  **Suno Speech (beta)** in Voice uses the same login: it reads the test line in the voice you
  describe or in one of your Suno voices, with an optional music bed, two takes a render.
  A Suno take keeps its Suno song. **Double-click its score block** on the timeline (it wears a
  SUNO tag), or use **open in Suno** on the block's or the Library tile's right-click, or on the
  take's row in the Score or Voice card: the song's page opens on suno.com in your browser, and
  Suno Studio is a step from there on the plans that have it (Premier). Suno's editor is a web
  page, so nothing made there is watched: what you make is a NEW song in your Suno library. Back
  in Video Dancer it asks "a new song was made in Suno, want to import it?" and yes lands it as a
  new take; **bring in a song from Suno…** on the same right-click picks one of your newest songs
  by hand. Either way the song comes in as a download, under your Suno plan's rules.
  That line is also on any score or voice SET to a Suno engine, takes or none: when Suno made a
  render and its download did not come through (the Queue row says so, with the song's link),
  right-click the score in the Library and bring the song in there. It is not made again.
  Compose's watching and Co-Director connections are separate from music generation credits.
  **Queue** freezes the current beats and settings. Sonilo scores the selected span directly;
  its beats remain notes. ElevenLabs supports lyrics with instrumental unticked. Its plan keeps
  the requested duration; MiniMax can finish early. Musical beat times remain guidance.
  Picking an installed local model keeps the editor in front. Missing models offer setup;
  active downloads show their progress. Score and Voice take-color stripes survive keeper changes.

## 5. Writing a clip (Clip Gen)

The panel leads with RESULTS and is laid out as bordered CARDS, each its own space: **Takes**
(the preview player + take grid), **Model** (model · via · mode on one row; duration ·
resolution · aspect · audio on the next, with the lora picker), **Prompt** (reference chips
float above the prompt grouped by type (double-click a chip to open that ref's editor), with
the link button, the folding fields, and the generated preview), and **Beats** (a taller
storyboard timeline with bigger beat names). A clip with nothing rendered yet starts straight
at the fields. Right-click a take card: **load this take's recipe** fills the whole form from
that take. Grey helper text is gone app-wide; hover anything for its story, and every dropdown
is the house one. The storyboard is still the source of truth; the panel just stops hiding
what you paid for.

- **The take monitor**: a real jogger with timecode, scrubbing, and the take's beat colors
  banding the bar. Set an in/out window with the bracket handles or the **I / O** keys; Space
  plays and pauses while Clip Gen is fronted.
- **Drag the preview out**: onto the timeline it lands as that exact take, trimmed to the in/out
  window; onto the Library it becomes a video ready to ride as a @video ref; reference slots
  take it too.
- **Setup block**: model, render mode (ref2v / i2v), duration, resolution, aspect ratio, and the
  audio toggle. Values come from the model's real capability list; the cost estimate updates
  live. Switching models keeps the inputs.
- **Prompt & fields**: freeform prompt on top (never overwritten), plus structured Scene /
  Character / Production fields with a live YAML preview of exactly what gets sent. The preview
  text is selectable, and **Ctrl+F** while the mouse is over it opens a find bar (match count,
  prev/next arrows, Enter for next, Esc closes).
- **Render footer**: **▶ Render now** and **＋ Queue** (see §11), with the model name and live
  price. Blocked while red validation errors exist, with a tooltip saying what to fix.

### Beats (the storyboard)
- The beats bar shows colored segments sized to their lengths. **＋ BEAT** adds one; drag
  boundaries to retime; double-click a segment to open its fields; right-click to delete.
  **Auto-time** keeps beats filling the clip duration.
- **▤ block** (between ＋ BEAT and auto time) draws a rough black-and-white storyboard of the
  beats: one panel each, timecoded, stick-figure silhouettes, arrows for camera and motion.
  It lands in Library → **blocking** and attaches to the clip LAST as a staging reference; the
  prompt tells the model to take camera angles and framing from it, never identity or style.
  It warns first when the beats read like a fight, because a blocking sheet freezes fight
  motion into held poses. Re-blocking swaps the sheet; the old one stays in the folder.
- Per-beat fields: name, length, Camera (over 20 words is linted), Action, Lighting, Dialogue,
  VFX, Reaction, SFX. @mentions work inside Camera / Action / Lighting.
- **Beat reference graphic**: each beat can carry an image as a placeholder, sent to the model
  as a general reference but NOT written into the prompt text. Making beats from Library images
  (right-click a multi-selection → clip with beats) sets each image as its beat's graphic.
- Beats compile into a `cinematic_storyboard` block in the YAML the model receives. Timing
  scripted shot by shot is what cuts the number of generations needed.
- **Seedance 2.5 gets prose, not YAML.** On any 2.5 door the same fields compile into the
  bracketed sections 2.5 was tuned on: `[Reference Roles]`, `[Global Setting]`, `[Character
  Styling]`, `[Core Performance]`, `[Timestamp Storyboard]` with `[00:00–00:04]` lines, and
  `[Negative Prompts]`. The "generated from fields" box shows exactly what goes out. Refs ride as
  `[Image1]` on fal and `@image1` on the other doors; the visible prompt keeps your @titles.

### References and @mentions
- Type `@` anywhere in the prompt for Library autocomplete; picking inserts the @title and
  attaches the reference. Dragging an image into the prompt does the same.
- The references row warns (yellow) when an attached image isn't @mentioned.
- **@video slots (Seedance)**: up to 3 video references per render. Add Library videos or ANY
  take; each slot wears a positional tag (`@video1`, `@video2`, `@video3`) and the prompt
  directs it: "Continue from @video1", "Match the motion of @video2". Restyle footage, chain
  shots, motion-match a dance clip.
- **@audio slots (Seedance)**: up to 3 music windows as `@audio1…` ("Cut the motion to
  @audio1"). Non-mp3/wav files convert automatically.
- **✂ ref windows**: every video/audio slot has an in/out window; suppliers cap combined
  reference media at 15 seconds, so windows are essential. Slots warn yellow until they are
  @mentioned.
- **Guard rails**: pre-render errors catch over-15s combined, under-2s videos, more than 12
  reference files, audio without any visual ref, and deleted sources, each named by slot.
- Engines without video or audio ref support show the slots greyed with the reason. The data is
  kept, never silently sent.
- Take snapshots freeze video and audio refs too; drag-restoring from a take brings them back.
- **S-B slot**: click a reference in the Clip Monitor's top strip to mark it as the clip's
  storyboard face, the image that represents the clip on storyboard blocks and monitors.

### Characters
Three levels:
1. **Character cards** in the clip: name + base / features / physics (+ optional per-scene
   movement, emotional state, state, power fields).
2. **Character links**: any character field can live-link to another clip's character,
   per-field, with optional override text added after the linked text. Double-click a link
   chip to take the field over: the chip's text drops in for editing and the field replaces
   the link; click the faded chip to link back up (the field clears). Scene/production link
   chips carry the same gesture, with right-click opening the source style or clip.
3. **Char sheets**: a character defined ONCE (image + description) living in the Bin, with
   folders of their own. Double-click a sheet to edit it in the **Char Sheet** panel; link
   clips' characters to it ("from clip" picker). Change the sheet, every linked clip follows.

### Styles
**Style Sheet** panel: project-wide blocks (master look, production notes, lighting, etc.)
pinned into every prompt.

## 6. Models
- **Seedance 2 (fal)**: ref2v (up to 9 image refs plus @video/@audio slots) and i2v (start +
  optional end frame). Structured YAML prompts. Seed supported.
- **Seedance 2.5 (fal)**: up to 30 reference images, 10 videos and 10 audios (50 files in all),
  every integer duration 4–30 s or auto, 480p / 720p / 1080p. No seed input. Token-billed: the
  $/s estimate assumes 16:9. A **draft** switch renders a cheap 480p draft first; click a draft take
  and press **Render Full Version**, or right-click it, to render the same video at 1080p. The
  full version lands on the draft's own take (the take keeps its id): the take list and every
  timeline block that plays it show the full version. **put back to draft**, on the take's or
  the block's right-click, shows the draft again; the same row puts the full version back.
- **Seedance 2 (ModelArk)**: image + audio refs, first/last frame, 10-bit 4K. No video refs yet,
  and no real human faces in reference images (their policy).
- **Seedance 2.5 (ModelArk)**: the same lane for 2.5: native 30 s, 480p to 1080p, token-billed
  with the same 16:9 estimate.
- **Seedance 2 (Astria)**: text-to-video and first/last-frame i2v on plan credits. No refs.
- **Seedance 2 / 2.5 (Higgsfield Bridge)**: the full reference trio through a Higgsfield
  LOGIN (Bridge panel, §3), billing that account's plan credits. Proven live, refs included.
- **Seedance 2 / 2.5 (Runway Bridge)**: start/end frames and reference images through a
  Runway login, on Runway credits. Seedance needs a paid Runway workspace. Long prompts
  truncate at 3500 characters on 2.0 there; 2.5 takes 15000.
- **Seedance (Magnific Bridge / Pika Bridge)**: the same login lanes for Magnific and Pika
  accounts; both require those suppliers' paid tiers before they render.
- **Seedance 2 / 2.5 (Bridge)**: the auto pick. The model is fixed; the app spends from
  whichever logged-in Bridge account holds the most credit and the Queue names it.
- **MODEL · VIA**: the dropdown is split in two: MODEL picks the model, VIA picks who runs it
  (fal, ModelArk, Astria, Venice, Sand AI, the Higgsfield API, a Bridge login, or Bridge auto). The
  via pick is remembered per model. A pick the app can't honor refuses before spending; it
  never reroutes on its own.
- **Gemini Omni Flash 1.2 (Google key)**: text-to-video, ref2v (up to 6 image refs, named
  "Image 1", "Image 2"; up to 3 video refs of 3 s each, named "Video 1", one only on a clip over
  10 s), i2v with an optional end frame (on clips of 10 s or less). 360p to 4K, 16:9 or 9:16,
  3–15s, audio always on (steer it in the prompt: "no dialogue", "calm music"). Prose prompts.
  It also powers the Video Editor's EDIT and EXTEND modes.
- **MAGI-2 (Sand AI)**: Sand AI's video model on your Sand AI key. 4 to 30 whole seconds, 1080p
  only, 16:9, 9:16, 1:1, 4:3, 3:4 or 21:9, its sound made with the picture (an **audio**
  switch). Text-to-video, i2v with an optional end frame, or ref2v: up to 10 pictures, 5 videos
  and 5 sounds, 20 files in all; a video or a sound of 2 s at least, 30 s of each kind in all;
  a video reference is an MP4 or a MOV. It reads references by the order sent, so a mention
  goes out as "Image 1", "Video 1", "Audio 1". Prose prompts. A seed, and a **rewrite** switch
  beside it in Clip Gen: on (the default), MAGI-2 rewrites the prompt before it renders; off
  sends the words exactly; the switch is greyed, with the reason, on every other model. $0.08
  a second. Five jobs at once. No cancel on Sand AI: ✕ in the Queue ends the app's wait, and a
  job that finishes anyway is collected the next time the project opens. "auto" is not a
  MAGI-2 length or aspect: the form asks for a pick. Not proven live yet.
- **MAGI-2 (Higgsfield Bridge)**: the same model through a Higgsfield LOGIN (Bridge panel,
  §3), on that account's plan credits, with no dollar estimate. One MAGI-2 job at a time. No
  seed and no audio switch. Not proven live yet: the first take is the test.
- **MAGI-2 (Higgsfield)**: the same model through a Higgsfield API key (Settings), $0.08 a
  second, one job at a time, with a seed and the audio switch. A video reference must be an
  mp4. Higgsfield lists the model as "Contact sales": a key without it is refused. Not proven
  live yet.
- **MAGI-2 has no edit, extend or lip-sync**: in the Video Editor it re-gens only.
- **HappyWan (fal)**: Alibaba's video model after Wan 3.0, on your fal key. 2 to 45 whole
  seconds or **auto** (the model picks, up to 45 s), 480p / 720p / 1080p, 16:9, 9:16, 1:1, 4:3,
  3:4, 21:9 or auto, its sound made with the picture (an **audio** switch), no seed.
  Text-to-video, i2v with an optional end frame, or ref2v: up to 50 pictures, 10 videos and 10
  sounds, 70 files in all; a video or a sound of 2 to 45 s, 45 s of each kind in all. It takes
  Seedance 2.5's sectioned prompt, the clay previs control and the **中 chinese** switch, and
  reads references by the order sent, so a mention goes out as "Image 1", "Video 1", "Audio 1".
  $0.05 / $0.10 / $0.20 a second at 480p / 720p / 1080p, and a video sent is billed by the
  second at the same rate. On **auto** the estimate shows the most it can cost ("≤") and the
  ledger books the length that came back. A take that comes back smaller than the size picked
  says so on its queue row (fal's own pages disagree on whether it serves 1080p). Not proven
  live yet.
- **HappyWan (Venice)**: the same model on a Venice key. 2 to 45 s, no auto length. Media rides
  inside the request, 25 MB a file. No dollar estimate: Venice quotes the price, shown on the
  queue row before it submits. Not proven live yet.
- **HappyWan (Higgsfield)**: the same model through a Higgsfield API key (Settings), at fal's
  prices, one job at a time, no auto length. Not proven live yet.
- **HappyWan (Higgsfield Bridge)**: the same model through a Higgsfield LOGIN (Bridge panel,
  §3), on that account's plan credits, with no dollar estimate. No auto length. Proven live on
  2026-12-08: a 30-second 720p take with four picture references landed.
- **HappyWan Prime**: each of the four has a Prime row: the same model, faster and dearer
  ($0.068 / $0.14 / $0.28 a second on fal and on the Higgsfield key).
- **HappyWan in the Video Editor**: edit, extend and re-gen. No lip-sync.
- **Kling 4.5 Preview**: Kling's video model after 4.0, one model with six VIA rows. 3 to 45
  whole seconds (no auto), 480p or 1080p, 16:9, 9:16, 1:1, 4:3, 3:4, 21:9 or auto, its sound
  always made with the picture (no switch), no seed. Text-to-video (mode t2v) or i2v with an
  optional end frame. No reference pictures, videos or sounds, except on the Higgsfield Bridge
  row. A **480p** take is a **draft**: click it and press **Render Full Version With Kling**, or
  right-click it (**render T n full version at 1080p**, at the root of the menu), to render the
  same video full size, within 14 days, on the account that made it, billed again at the 1080p
  rate. The full version lands on the draft's own take (the take keeps its id): the take list
  and every timeline block that plays it show the full version. **put back to draft**, on the
  take's or the block's right-click, shows the draft again; the same row puts the full version
  back. The size dial and the **draft** switch are one choice here: 480p is
  the draft, 1080p is not. Not proven live yet on any row.
- **Kling 4.5 Preview (Kling Bridge)**: a Kling LOGIN (Bridge panel, §3), on your Kling plan's
  credits, no dollar estimate. A free Kling account gets 480p and 10 s; 1080p, longer clips
  and the draft finish need a paid plan, and Kling says so in its own words.
- **Kling 4.5 Preview (Kling)**: a Kling API key (Settings). $0.049 / $0.197 a second at 480p /
  1080p while Kling's launch price holds. A frame must be a jpg or png. Kling opens the model
  on its API to select developers for now: a key without it is refused.
- **Kling 4.5 Preview (fal)** and **(Higgsfield)**: your fal key, or a Higgsfield API key (one
  job at a time), at the same launch prices. The Higgsfield key's row has no auto aspect.
- **Kling 4.5 Preview (Venice)**: a Venice key. Venice quotes the price, shown on the queue row
  before it submits. No draft finish: its 480p is a plain small render and the switch is grey.
- **Kling 4.5 Preview (Higgsfield Bridge)**: a Higgsfield LOGIN, on that account's plan
  credits. The one row with references: ref2v with up to 6 pictures of characters, objects or
  a place, never together with a start or end frame.
- **Kling 4.5 Preview is not in the Video Editor**: it has no edit or extend and takes no video
  reference. Kling O3 Edit there is a different model.
- **Muse Video 2**: Meta's video model, one model with four VIA rows. 4 to 30 whole seconds (no
  auto), 720p only, 16:9, 9:16, 1:1, 4:3, 3:4 or 21:9, its sound always made with the picture (no
  switch), no seed, no end frame. Text-to-video or ref2v: up to 20 pictures, 5 videos and 5
  sounds; a video of 4 s or longer, 30 s of video in all. It reads references by a tag, and the
  app writes it for a mention: "@Image1", "@Video1", "@Audio1", capitals included. A tag for
  media that is not sent is refused. A previs goes as a video reference, and so does a grey clay
  pass (**clay** in Clip Gen, yours to switch on). Say what @Video1 is for ("follow the camera,
  positions and timing of @Video1"), what each figure becomes, and set the clip to the previs's
  own length; do not write "render", "mannequin" or "placeholder". About 10 s is where it follows
  a prompt best (Meta's guide). Celebrities and film characters are refused.
- **Muse Video 2 (fal)**: your fal key. Also i2v from a start frame, and an auto aspect. $0.08 a
  second made, and a video sent at the same rate; fal charges half until 1 January 2027, so the
  estimate reads high until then. Not proven live yet.
- **Muse Video 2 (Venice)**: a Venice key. Also i2v from a start frame, and an auto aspect. With a
  video reference the aspect is auto, 16:9 or 9:16. Media rides inside the request, 25 MB a file.
  Venice quotes the price, shown on the queue row before it submits. Not proven live yet.
- **Muse Video 2 (Higgsfield)**: a Higgsfield API key (Settings). References only, no start
  frame. $0.08 a second, $0.16 once a video reference rides. Not proven live yet.
- **Muse Video 2 (Higgsfield Bridge)**: a Higgsfield LOGIN (Bridge panel, §3), on that account's
  plan credits, with no dollar estimate. References only, no start frame. Proven on
  2026-12-23 over that login, outside the app: a 10-second clip followed a grey previs's moves
  and camera, for 10 credits.
- **Muse Video 2 in the Video Editor**: edit, extend and re-gen. No lip-sync, and no edit or
  extend on the Higgsfield login.
- **MiniMax H3 (local)**: the local video engine, on the app's bundled engine, free, sound included.
  Installs from its own area of the Models card; refs, 4 to 15 seconds, an upscale switch, and
  LoRAs from the Image Gen side panel (it sits beside Clip Gen for the local engines). Its own
  dials: **attention** off / sage / sol-attn / veda (Veda sparse attention: about 2.6x faster,
  softer faces and smear in fast action; its generated / refs sparsity, full layers, full steps
  and verbose sit under it), **turbo 3-step** (the TaoMate one-pass draft, about 3 minutes for
  15 s; off = the full dual pipeline with upscale, lms and realism), **ref video sound** (each
  ref video sends its own sound; it takes the first <Audio n> numbers), **ref size** (max =
  best likeness, match = faster) and **video vae** (fp16, or int8 at half the size). Veda
  installs with the speed kernels row; turbo 3-step and the int8 VAE are their own Models card
  rows. 720p 16:9 / 9:16 render at the trained 1344x768 / 768x1344. The Co-Director reads and
  sets every one (set_clip_settings.h3).
- **Models folder**: **change** at the top of the Models card picks where downloads go. It
  applies on the next start; files already there stay where they are.
- **Local sizes and downloads**: everything installs from the **Models card**: a private
  Python runtime, the engine, and a pick of MiniMax H3 sizes. Every installed size is its OWN
  entry in the model dropdown ("MiniMax H3 (full int8)"); only what's on disk shows, and picking
  the bare entry with nothing installed opens the Models card. The pick saves with the clip and
  freezes into the take; a deleted size stays visible, falls down the ladder, and the Queue row
  says so. Local jobs show REAL step progress in the Queue; switching sizes restarts the engine
  cleanly first. Model downloads verify size and hash on every file, resume file by file,
  remember failures in red across restarts, and raise a toast if one dies in the background.
  Take cards record the size that rendered them and the file the engine confirmed (hover the card).
- **The user's own MiniMax H3 models**: in the Models card under MiniMax H3, **choose folder…**
  points at a folder on the drive. Every MiniMax H3 model file in it (.safetensors, 4 GB and up,
  not named like an encoder, a VAE or a lora) is a size in Clip Gen ("MiniMax H3 (file name)"),
  read where it is: nothing is copied, downloaded or checked, and the first render is the proof.
  **forget** stops reading a folder and deletes nothing. **add file…** copies one file into the
  app's own H3 folder instead. It uses the installed encoder and essentials. The engine restarts
  at its next render to learn a new folder.
- **LTX 2.5 is retired** (0.51.0): it is no longer offered in Clip Gen, Sheet Gen, the
  setup wizard or the Models card, and its negative field went with it. Takes it made still play
  and keep their label. A clip still set to it shows "LTX 2.5 (no longer in Video Dancer)" and
  cannot render until another engine is picked. Files an older version downloaded stay on the
  drive; the Models card shows one line for them with **delete LTX files**. They sit in the
  shared models folder, so KOAN.img uses the same files.
- **LoRAs (MiniMax H3)**: the Models card's loras section is a live shelf: a Civitai browser
  (search, sort, ★ favorites), the MiniMax H3 loras published on Hugging Face, scanned
  live, and any .safetensors dropped into `loras/` under the models folder (the Models card's **change** button says where that is; the default is `models/` in the app's data folder). Installs pass the
  same size + hash + weight checks as model files; a JSON sidecar carries name, trigger
  words, base model and thumb. Civitai downloads need the user's Civitai key (Settings);
  browsing does not. In Clip Gen a "＋ lora" button under the prompt (MiniMax H3 renders only,
  greyed with the reason elsewhere) picks installed loras: each has a 0-2 strength slider,
  picks chain into the render graph in order, and the mix freezes into the take. Trigger
  words show as tap-in chips and are load-bearing: without its trigger a style lora renders
  near-invisible. Installed rows group by model family (built for more local models later);
  untagged local files take a family by right-click, never by filename guess.
- **Krea 2 (local, image)**: the Models card's image section installs the official turbo rows
  (fp8, int8, nvfp4, bf16), the essentials, and Civitai checkpoints. Image Gen renders them on
  the same bundled engine (see §12); its LoRAs live in the panel's own sidebar, not the shelf.
- **MiniMax H3-Image (local, image)**: a second image model on the same engine, under Krea 2 in
  the Models card's image section: three sizes (full bf16, quality int8, small), its VAE, the
  text encoder it shares with MiniMax H3 (one download for both) and an optional prompt
  expander. Text to image in Image Gen, edits in the Image Editor (see §12). Its licence covers
  the world except the EU, the UK, South Korea and the USA.
- **Iris-Z small (local, depth)**: a depth model on your own NVIDIA GPU, with its own engine row
  in the Models card (about 21 GB in all). It makes the Effects depth pass and **make depth
  video** on this PC, free; about 3 s a frame at 512 and 11 s at 1024 on a 16 GB card. Its
  weights are under the FLUX Non-Commercial licence.
- **Reshoot (local)**: one Models card row holding the two models a reshoot runs on, Depth
  Anything 3 Base and MoGe-2 (1.2 GB). See PREVIS in §9.
- Every engine declares its own modes, durations, resolutions, ref limits, seed support and
  pricing; the UI adapts, and prompts compile per engine (Seedance gets YAML, Gemini gets clean
  prose).
- **Hidden engines**: an engine a supplier stops serving leaves the pickers, but a clip already
  using it keeps it selectable.

## 7. Takes

Every render lands as a **take card**: scrubbable thumbnail (hover to scrub), number, keeper ★,
engine, real duration, date. The **S-B** card (live storyboard) is always first.
- **Click a card** = select it and show it (or, when editing a timeline slot, set that slot's take).
  A click never flags a keeper: **~** flags / unflags the selected takes, and right-click has
  **★ keeper**. Ctrl-click and Shift-click add to the selection. Every takes row works this way
  (Clip Gen, Image Gen, Score, SFX, Voice, Sheet Gen). A render that lands is never starred, and the
  Co-Director flags a take only when you ask it to.
- **Double-click a card** = review it big in the Clip Monitor.
- **Right-click a card** = color-highlight (6 colors), **disable** as a dud (dimmed everywhere,
  skipped by the automatic keeper fallback; explicit picks still honored), **delete** (always
  warns first: pinned timeline shots leave with it, dynamic shots hop to the keeper, the file
  stays on disk, Ctrl+Z restores), or **⑂ edit** in the Video Editor.
- **Drag a card onto any field** to restore that field from the take's frozen recipe; drag it to
  the Bin to clone a whole new clip from the recipe; drag it to the timeline to place it.
- Renders are immutable. Nothing ever edits a take's file or its frozen snapshot.
- **◧ compare**: on a take that was sent a previs video, the take player's **◧ compare** lays that
  previs over the picture up to a line. Drag on the picture to move it, ← → to nudge it (Shift:
  10 %); both play on the take's clock. While it is on, the take drags to the timeline from its
  T-chip.

## 8. Clip Monitor (source monitor)

Double-click a clip (Bin tile or timeline block) → it opens here. Scrub bar with per-beat
colored bands and the trim window; trim handles commit on release; the "take N/M ▾" dropdown
switches takes (S-B included); the clip's references line the top (click one = storyboard face);
**⊢ first / last ⊣** grab live frame stills into the Library (they re-extract when the clip is
trimmed, sliced, or re-taken; that's how you continue a shot: the last frame of one clip becomes
the start frame of the next). A "details" toggle overlays the active beat's fields or the clip's
prompt / model / seed.

## 9. The timeline

Multi-track, absolute-time, Premiere-style, with the storyboard visible on every block and
filmstrip frames filling the blocks edge to edge.

- **Tracks**: **+V** adds a video track, ✕ deletes an empty one. Per-track **M**ute / **S**olo /
  🔒 lock, plus **👁** to hide a video track from playback AND export. Gaps are allowed (export
  as black); the topmost track wins where tracks overlap. Audio lanes carry their own M/S. The
  divider between video and audio drags to rebalance; track rows and lanes resize; the view
  always runs past the last clip so there is room to drop.
- **Dynamic vs pinned blocks**: a block dropped as a CLIP follows the ★ keeper (dotted amber
  ring + ★ on its take label; picking takes in Clip Gen swaps the shot live). A block dropped
  as a TAKE pins to that take for good and is named `KATA - take 3`. The take picker (label ▾)
  pins any block after the fact.
- **Audio**: every clip's audio is a blue linked block on the audio track with the same number
  as its video track (V2's sound on A2; a new video track brings its audio track). Right-click →
  **unlink audio** frees it in one step as a green free block with its own position and trims.
  Audio landing on audio OVERWRITES what is under it, the same as video; scores too.
- **Sound fx**: a sound fx (Window → SFX Gen) is a pink block on the audio tracks. Drag it from
  the Bin's **sound fx** card, or a take straight out of the SFX card, onto an A track and it
  lands there; on a video or score track it goes to the first A track free at that spot. It is
  hatched until rendered. Sonilo makes the sound of the footage under the block (with several
  blocks, click the one first); ElevenLabs makes it from words. Click a block to open it in the
  SFX card. Scores (music) stay on the S tracks.
- **Linked clips move as one**: drag the audio half and the video comes too. **Delete** removes
  both halves, **Alt+Delete** only the clicked one. Slicing a clip cuts its sound with it.
  Blocks under a muted block keep their sound. **+A/−A** manage lanes. Music: drag a Library
  track onto a lane; double-click for the waveform and detected beats.
- **Audio keyframes (Premiere)**: double-click any audio block for the tall volume view. The
  line is in dB, 0 dB at the middle, +6 at the top. Ctrl-click the line adds a keyframe;
  ctrl-click a keyframe removes it; drag moves it (Shift locks one axis); drag the line between
  two keyframes lifts both; click / Shift-click select, Delete removes them. Right-click a
  keyframe: Linear, Bezier, Auto Bezier, Continuous Bezier, Hold, Ease In, Ease Out; handles
  show on the selected keyframe and drag. Lane header while tall: ◁ ◇ ▷ = previous keyframe,
  add / remove at the playhead, next.
- **Time remapping (speed keyframes)**: right-click a video block → time remapping ▸ speed puts a
  speed line on it, 100 % in the middle, 1000 % at the top, 10 % at the bottom. It works like the
  volume line: with no keyframes, drag the line for one speed; Ctrl-click the line (or click it
  with the Pen) for a keyframe ON the line; drag a keyframe for its speed and its moment (Shift
  locks one axis); drag the line between two keyframes to move both; double-click = 100 %.
  Right-click a keyframe: Linear (the default, a smooth slope), Bezier, Auto Bezier, Continuous
  Bezier, Hold (a jump at the next keyframe), Ease In, Ease Out, delete. Ctrl-click a keyframe =
  Linear ↔ Auto Bezier; handles show on the selected one. With the Pen, a box on empty space
  selects keyframes. The block grows or shrinks as you drag and stops at the next block; the
  keyframes after the one you touch stay on their frames. Its sound plays at normal speed.
  Time remapping ▸ remove = one speed again.
- **Fades = audio transitions**: select a block, Ctrl+Shift+D = a 1 s Constant Power fade on
  both free edges. Drag a fade's inner edge for length, double-click it to type one, right-click
  it for Constant Power, Constant Gain or Exponential, or to remove it. Playback and export
  trace the identical curve.
- **Moving**: drag blocks freely along time and across tracks. Snapping to the playhead and
  beats (**S** toggles all snapping; Shift-drag holds time so only the track changes).
  **Dropping onto other clips OVERWRITES them Premiere-style**: a block hit in the middle
  splits, edges trim, fully covered blocks vanish. Hold **Ctrl** while dropping to INSERT
  instead (everything after shifts right). **Alt-drag duplicates**; **Ctrl+Alt-drag slips** a
  block's content inside its window. Undo covers everything.
- **Selection**: click selects; marquee-drag empty space selects a group (drag any member to
  move them all); **A** arms select-forward (click a clip to grab it and everything after it on
  every video track, plus the unlinked sounds and ♪ scores that start from there; linked sounds
  ride their clips; V or Esc cancels); click the gap between clips to select the gap itself, and
  **Del** closes it, rippling every channel left.
- **Copy/cut/paste**: **Ctrl+C** / **Ctrl+X** copy or cut the selected block: video, audio or
  score (a linked clip goes as one). With several blocks picked (box, Shift+click, **A**, a
  group) they all go together: clips with their linked sounds, free sounds, scores, their gaps
  and tracks kept. **Ctrl+V** pastes at the playhead (in this timeline or any other; several
  blocks land with the first at the playhead and come out picked) on the block's own track
  and OVERWRITES; **Ctrl+Shift+V** inserts (everything after shifts right). Right-click empty
  track space for **paste here** (overwrite) and **close gap**.
- **Expand nest**: right-click a nest block ▸ nest ▸ **expand nest**. Its clips, sounds and
  scores come out onto this timeline in its place, at the same times, trimmed to the nest's
  window, video stacked from the nest's track up. They overwrite whatever sits under them. The
  nest's own timeline stays in the Bin. Refused for a nest with a speed change, time
  remapping, reverse or loop, on PREVIS, or landing on a locked track; the nest block's own
  effects, dissolve, volume changes or markers are named first and dropped if you go on.
- **Trim**: drag block edges (speed-aware, source-accurate). An **end trim ripples** so the
  sequence stays flush (hold **Alt** to leave the gap instead). **Ctrl on a flush edge =
  rolling trim** (the join slides, both neighbors adjust). Switching a slot's take ripples the
  same way when the length changes.
- **Cut**: **C** arms the slice tool (click a clip, audio or score block to cut); **Ctrl+K**
  razors at the playhead (a selected audio or score block first);
  **Q / W** ripple-trim the selected block's start / end to the playhead.
- **Per-block right-click**: frame stills to the Library, **cross-dissolve…**, **speed**
  (0.25–4×), **⟲ loop**, **✦ effects…**, unlink audio, edit with AI, remove (leaves a gap), or
  **ripple delete** (closes up).
- **Cross-dissolves**: drag the small marker at a cut to make a centered transition, then drag
  either edge of its labeled block to resize it. Double-click for duration and Center, Start or
  End at cut. Stripes warn that source handles have run out and edge frames repeat. Otherwise
  both shots keep moving, with effects retained in playback and export. Delete removes the
  focused transition; Escape cancels a drag. The toolbar and right-click dialog can apply to
  multiple selected clips. Clip positions stay fixed; audio fades remain separate.
- **⟲ Loop**: a faded tail of repeats fills from the block to the next block on the track (or
  the sequence end); drag the tail's end grip to fix a length. Every repeat is a live projection
  of the one block: trims, take, effects and speed follow instantly, and it's one undo.
- **✦ Effects**: a per-block ordered effect stack: **transform** (position / scale; shrink or
  slide a clip and the picture beyond the crop reveals itself to work against, Premiere-style),
  **flipping** (horizontal and vertical on / off, pinned under transform),
  **grid** (FIT shows the whole clip per box; the loop button locks drift to whole cells),
  **lens blur**, **air**, **push**, **colour** rows, **scan lines**, **tracking roll**,
  **vhs glow**, **chroma bleed**, **chroma shift**, **tape noise**, **dropouts**, **jitter**,
  **head switching**, **colour degrade**, **ink outlines**, **motion echo**,
  **depth fog**, **depth slit-scan**, **datamosh**, **film grain**, and **subject / depth masks**,
  each with blend modes. Every effect has its own **mask** row (off, subject (AI), depth (AI)) with
  its own settings; off is the whole picture. **Film grain** rebuilds the picture from the grain of
  a real film stock: a **stock** row (15 stocks: Kodak Vision3 50D, 200T, 250D and 500T, Fuji
  Eterna Vivid 160, T-Max 100, Double-X, Tri-X 320 and 400, Tri-X Reversal, Kodachrome 25 and 64,
  Ektachrome 100, Velvia 50, Provia 100F; a black and white stock gives grey grain), a **format**
  row (Super 8, 16mm, 35mm, 65mm, IMAX: a smaller format gives bigger grain and a softer picture),
  and **amount**, **size**, **colour** and **softness** sliders (100% amount and size are true to
  the stock; it starts on Kodak Vision3 500T, 35mm). The mask section's **depth model** row picks
  what makes the
  depth: Depth Anything V2, or **Iris-Z small** on your own NVIDIA GPU at 512 or 1024 (not on
  disk yet: the button says it downloads first); **↻ again** remakes a depth pass with the pick.
  Scan lines, chroma shift, lens blur, depth fog, datamosh
  and depth slit-scan have a **look** slider: whole numbers are the looks, from the first to the
  newest (the default), and values between blend the two. The **depth range** box (on the depth
  masks, lens blur, depth fog and depth slit-scan) shows the depth at the playhead, far left to
  near right: drag an end, a soft edge at the foot, or the middle to slide the range; **subject**
  sets it from the depth under the subject, **pick** from a click in the Monitor, and the
  **heat map** eye shows the kept range on the Monitor only (one per block; the export renders the
  picture). **Effect stacks**, the dropdown at the top of the panel: a pick replaces the block's
  effects, **add after this block's effects** puts one after them, **save this effect stack…**
  saves the effects list under a name (each effect with its settings and its own mask; transform,
  flipping, the block mask and blend stay out), then **rename…**, **delete…** (to the Recycle
  Bin) and **open the effect stacks folder**. Motion echo, datamosh and depth slit-scan read the
  frames before; the Monitor shows them as the export renders them, after a seek too. Everything
  composites live in the Timeline Monitor. The AI passes (subject matte, depth) run locally and
  cache next to the take, downloading their model once with a small corner progress monitor.
  Export bakes the exact same chain at full resolution, so preview and file match by
  construction. An amber ✦ badge marks blocks carrying effects.
- **Markers & range**: **M** drops a marker at the playhead (right-click the flag to name /
  recolor / delete). **I / O** set the in/out range: playback loops it, export renders only it.
- **Navigation**: wheel pans; **Ctrl+wheel zooms at the cursor**; `-` `=` `\` = zoom out / in /
  fit; **J/K/L** = play backward / stop / play (J or L again = faster, up to 8×); ←/→ step the playhead a frame (Shift = 5);
  ↑/↓ jump between cuts; **, / .** nudge the selected block a frame (Shift = 5); **Q / W**
  ripple-trim the clip under the playhead to it; Home/End = start / end.
- **Playback**: double-buffered engine, seamless cuts; dissolves preview as true crossfades;
  speed plays at speed. ⛶ = safe-area guides; 🖥 = fullscreen mirror on a second display (Esc
  there closes).

### Colour

- Premiere's Lumetri Color in its own **Colour** panel. Open it: right-click a block → **colour…**, or Window →
  Colour, or **open** on a colour row in the Effects panel. It follows the selected block, nest blocks and
  storyboard blocks included.
- **Sections**, in Premiere's order, each with its on box and ↺: basic correction, creative, curves, colour
  wheels & match, hsl secondary, vignette. The slider ranges are Premiere's.
- **Instances**: the header's dropdown lists the block's colour entries, with **＋ add colour** and **rename…**;
  on/off and **↺ all** beside it. The first touch of a control adds the entry.
- **Typed values**: click a slider's number, type, Enter commits, Esc cancels (the Effects panel too).
- **Input LUT and look**: both dropdowns list the `.cube` files in the LUT folder (`Data\luts`); **browse…**
  copies one in. A project keeps the file name only; a name missing from the folder shows as missing and the
  grade draws without it. The **look preview** shows the Monitor's frame through one look: ‹ › step, a click
  applies the one shown, the grip resizes it.
- **Auto** (basic correction): sets temperature, tint, exposure, contrast, highlights, shadows, whites, blacks
  and saturation from the frame in the Monitor. **Intensity** scales them, **reset** clears them.
- **Eyedroppers**: white balance, the hsl key (set ＋ −) and the five hue curves. Press one, then click the
  Timeline Monitor's picture; Ctrl+click samples a larger patch, Esc cancels.
- **HSL secondary**: the H, S and L bars key a colour (top triangles = range, bottom triangles = soft edges);
  denoise and blur refine the key; a wheel, temperature, tint, contrast, sharpen and saturation correct inside
  it. The mask view shows the key in the Monitor only; the export renders the picture.
- **Comparison view**: ◧ on the Timeline Monitor (or **comparison view** in the panel). A reference frame
  beside the live picture, or split across it (vertical or horizontal). The bar under the picture moves the
  reference: ◀ ▶ to the cuts, the scrub bar, **this frame**. ⇄ swaps the sides; drag the split line,
  double-click it for the middle. The reference is drawn the way the export draws it, without the grade open
  in the Colour panel (tag **before**). **apply to reference** puts that grade on it as it is now and holds it
  there (tag **reference**), so the next changes show on the live picture only. **↺** takes it off, and moving
  the reference starts it without the grade again. A block whose grade is not open shows as it is.
- **Apply match**: needs the comparison view on. Sets the three colour wheels and the basic saturation so the
  block matches the reference frame.
- **Face detection**: a checkbox beside apply match, ticked by default (Premiere's default); stored on the colour
  instance as `faces` (1 / 0), so copy grade, paste grade and presets carry it. Ticked, apply match first finds
  the faces in the reference and in the block's frame (at up to 640 wide), and a pixel inside a face counts
  three times in each luma third's mean and in the chroma spread. A toast says how many faces each frame had;
  none found means the whole frame counted the same. Unticked, nothing is detected and the match counts every
  pixel once. The model is YuNet 2023mar (OpenCV Zoo, MIT, 232,589 bytes, pinned by revision and sha256), the
  `face` row of the Models card, in `Data\models\fx\`. While it is not on disk the button reads **apply match ·
  downloads face model first (~230 KB)**; the click downloads it (the Models card raises) and then matches. A
  model that fails to load leaves the match to run without faces, and the toast says why. Premiere's own face
  weighting was not measured: the 3× is this app's number.
- **The ≡ menu**: **copy grade** / **paste grade** (onto any block's open instance, or as a new one), **save
  preset…** / **apply preset** (kept in `Data\colour-presets`), **export .cube…**, **scopes**. Export .cube
  writes basic correction, creative, curves and the colour wheels as a 33-point `.cube` into the LUT folder;
  sharpen, hsl secondary and vignette stay out (a LUT cannot hold them).
- **Scopes**: Window → Scopes, or ≡ → scopes. The histogram of the Timeline Monitor's picture: levels 0 to 255
  up the side, the pixel count at each level to the right; red, green, blue fills and the luma line, each
  switched by its box. Follows seeks, playback and every grade change.
- **Export** renders the same chain as the Monitor, graded storyboard stills included.

### PREVIS

- Block a shot in grey 3D before you spend a gen: stand-in actors, real cameras, keys on one clock, shots and multicam cuts. The gen paints the look.
- The Bin has a **PREVIS** tab: make a new previs there. Drag the whole previs onto the timeline as one block, or drag a single shot out.
- Double-click a previs block: the studio opens at that moment. The Timeline Monitor plays the block live from its scene; an empty clip shows its previs underneath, in the Monitor and in export.
- A Clip Gen over a previs offers that slice as its video ref: **previs available** adds it in one click, or the VID row’s **＋ previs** box picks any previs. The previs sets the clip’s length and shape.
- The studio: one tool row over the views (move, turn, scale, frame, the snaps, clay), views on the left with the shot camera inset, a side bar listing elements, cameras and shots, the inspector with a keyframe list, and the strip on the timeline’s grammar (a track per camera and keyed element). Panes split, join, swap and resize, any pane shows any view, and your own layouts save (one can be the default).
- Working in a view: **Tab** searches and adds at the pointer, a drag on empty space box-selects, right-click opens menus. Each view’s overlay list picks what it shows: every camera’s path, and **names: every one | the selected**.
- **Camera only**: an element’s inspector opens with **where it shows: everywhere | camera only**. Camera only is a wireframe in the work views that clicks pass through (a roof you work under), and solid on camera, in the bake and on the cards. Its side bar row carries a box mark.
- Keys: set them on the strip and move, copy or delete them there. Drag a path’s points and an actor’s body in the perspective view. Press **?** for the shortcuts card.
- Shots keep the take grammar (flag, colour, disable); the padlock stops every way of moving the shot camera. **Coverage** adds a master, two singles and two overs on two selected subjects in one go.
- **Export** from the strip: the animatic, storyboard sheets (PDF) or the shot list (CSV). For a model or another tool: the selected shot’s **camera path** (JSON: every frame’s place, turn and lens, in the scene or, in a reshoot, from the source camera) and, in a reshoot, the capture as a **3D reference** (a .ply splat file a frame with its depth video, in a folder of their own).
- **Cards**: a posed still for each camera run, on pages of up to six, sent as storyboard pages instead of the grey video. Clip Gen’s **CARDS** row keeps every version and sends the newest. Stand-ins dress from a character sheet, figures take colours, and a panel key in the prompt says who is who.
- **Cards, video or depth**: every previs take gets a depth video, and Clip Gen sends a previs as **cards | video | depth**. A reshoot starts on **depth**; any other previs starts on **video**. A reshoot whose camera stood still adds **clay**, and starts on it on HappyWan and Seedance 2.5 (see A reshoot in Clip Gen, below).
- **Grey clay, at a detail level**: what a previs sends is plain grey with contact shading, whatever colours the scene was built in; characters and stand-ins that carry a label (a **stands for** and a colour) keep theirs. The tool row’s **sends** switch (grey clay | colour) is per previs. **detail** is per shot: **fine** draws every part, **medium** leaves out facade detail, **coarse** keeps only the big masses and roofs. The work views keep the built colours and every part; the camera views show what goes out.
- **Scene check**: measured in the bake. The whole list sits in the studio’s Inspector, and Clip Gen’s preflight names the camera’s faults. An element set to **effect** is left out of the check.
- Each card keeps its time and its camera line (`CAM FACING SE | 35 mm | 1.6 m eye level`). Before a render, the preflight says when the cards and the beats disagree. Redraw a set drawn before 0.35.0 to add them.
- North and east: the studio floor shows N, E, S and W in the work views, with the grid. Send a compass plate (§4, Sheet Gen) with the cards and the prompt names the plate view behind each card: NE sits between the north and east views; a camera looking straight up or down has none.
- The Co-Director reads and edits a previs scene with you, builds one from your words, draws its cards and lays it on the PREVIS track under its clip. Send to project carries a previs; export and gens wait for shots still baking.
- **Reshoot**: film a video again with new cameras. Right-click a video in the Library, a clip in the Bin, a take or a timeline block → **reshoot**, or drop a video on the studio. The app reads how far every pixel is and where the lens was, free on your own NVIDIA GPU, and opens the video as a previs that holds it as a **capture**. One reshoot takes up to 160 frames (6.7 s at 24 fps); a longer video asks which part, and a drop on the studio always asks. The Queue row shows its four steps. Its two models download from the Models card’s **Reshoot** row (1.2 GB); with them missing, the click opens that download.
- **In a reshoot**: add cameras, key them and cut shots as in any previs. The capture has its own inspector, and its picture runs along its row on the strip. A camera that keeps on or rides the capture picks **its part**: the subject, or the original lens. The **pick** tool sets an orbit’s or a crane’s pivot, or what is sharp, from a click on the scene in any view. The capture’s subject and background switches are greyed for now, with the reason.
- **Look: footage | clay**: on the capture’s inspector. **clay** shows the same scene as a clean grey set: the place closed behind the people, the people as clay, grey where the lens saw nothing. It is built once per capture; the first time takes a few minutes and the inspector says it is being made. It is only for a camera that stood still: on a moving one **clay** is greyed with the reason. It changes what the studio shows, not what a clip sends; the studio opens on **footage**.
- **Blank areas**: what the original lens never saw is black from a new camera. A camera view’s bar says how much of the frame is blank at the playhead, a switch hatches it, and the shot’s check has the line and a graph (a click jumps there).
- **A reshoot in Clip Gen**: the new camera goes as `@video1` and the original as `@video2` by itself, cut to the same moments, with a line that asks for the camera from the first and the people, the place and the light from the second. It starts as its **depth pass** (the pair’s switch reads **depth**). Switch it to **video** to send the new camera’s picture: the line then also asks for the black areas to be painted. Your own videos start at `@video3`. Where two videos do not fit the engine at the clip’s length, the take goes alone and the line says why.
- **Grey clay in Clip Gen**: a reshoot whose camera stood still can go as its **clay**: the pair’s switch reads **clay | video | depth** (with **cards** on a clip over a block). `@video1` is the grey clay filmed by the new camera, `@video2` the original, and the original’s first and last frame join the clip’s pictures as two Library pictures named for what they are. The prompt says the clay is only a guide for the camera and the layout, names the two pictures, and asks for full colour with real materials, never grey clay. On **HappyWan** and **Seedance 2.5** a still-camera reshoot starts on **clay**. On every other model that takes a video, **clay** is one click, and the switch’s tip and the line under the refs say grey clay is not tested on that model. **video** or **depth** takes the clay and the two pictures off the clip (they stay in the Library); **✕** on the pair, or another previs dropped in its place, takes them off too. A clay clip keeps its clay when you change the model. A camera that moves gets no clay and starts on depth, as before. Each shot’s clay video is made with the bake; until it is, the render says the clay is still being made and sends nothing.
- **still → Image Edit**: first in a camera view’s menu in a reshoot. The frame at the playhead lands in the Library and opens in the Image Editor with the line “Paint the black areas with what belongs there. Keep everything else exactly as it is.” in the change box. A **blank** switch hatches those areas over the picture. Nothing generates until you press Generate.

### Subtitles

- The Bin has a **SUBTITLES** tab: make a subtitle there, rename it, copy it, put it in folders.
- The **SUB** track sits above the video rows. Drop a subtitle on a clip and it covers that clip (no clip: 10 s); it overwrites what it lands on. Drag to move, pull the edges to trim, click to select (Del removes). Its 👁 hides the subtitles on the Monitor, its padlock locks the row.
- Double-click a SUB block or the Bin tile: the **Subtitle** panel opens. Two languages, a style card for each (font, size, colour, opacity, outline, weight; link 1 + 2 to change both), top or bottom with its height, the second language above or below, and every line with its start and end. The Timeline Monitor shows the subtitles live. Its sections (listen, languages, the style cards, position, lines) fold: click a title or its arrow.
- **listen**: pick a model (ElevenLabs Scribe, $0.22 an hour; Gemini, about $0.10; Whisper large v3 on fal, about $0.04) and press listen. The Queue renders the stretch under each block without the score, the model hears the dialogue, and the lines come back with their times. A block’s hatched stretches have not been heard yet: **listen to the new part** hears only those and keeps every line already there.
- **translate**, under the languages: picks the model that translates, from every model on every engine you can reach (a saved key or a logged-in CLI). It starts on your Co-Director’s model and goes back to it when the app restarts.
- After a listen, each language that was not the one heard fills its empty lines through **translate**, in one undo step. Lines that already have text stay. If it fails, the lines stay empty and a note says why; a missing key opens the key setup.
- **make** beside a language: the spoken language gets what was heard; any other language is translated line by line through the model in **translate**, times kept.
- The Co-Director reads a subtitle (its languages, where its blocks sit, every line with its times) and writes the text of the lines you name in either language, times kept. One Ctrl+Z undoes it.

## 10. Co-Director

The copilot reads the whole project (clips, beats, the actual reference images, char sheets,
styles, timelines, folders, and the field last clicked) and writes real values into the forms,
tinted until accepted as keep-or-revert cards. Every write is undoable.

- **It can touch everything a user can, EXCEPT money**: char sheets (all fields), whole
  timelines (create them, set their clips, per-item take / trims / speed / mute / dissolve /
  disable), keeper takes, duplicates, deletes, folders, and @renames that rewrite every mention
  project-wide. File imports stay user-side. Renders spend: it proposes and the user fires,
  unless the user switched on **renders** in its panel and approved the work with GO. A saved
  plan carries that approval into its later steps, within its limits. Beat graphics are protected and reference
  changes are add-only.
- **Many renders, one image gen**: ask for 20 variations of a gen; it lists them, the user says
  go, and one call lines them all up on that gen, each with its own prompt, rendering one after
  another. The gen's own prompt stays as it was. It reads the prompt behind every take, the
  user's marks on each (every ★, colour, disabled) and can look at each take's picture.
- **Lora examples and ~ tags**: it reads a lora's Civitai examples (the ones its examples window
  shows) with their prompts and pictures, and can narrow them by words ("the samurai ones") to
  remake or riff on. Prompts need the Civitai key in Settings. Pictures tagged with ~ in Watched
  or a lora's examples ride every message with their prompts.
- **@mention images** in the chat to hand it a Library picture (it sees the image, not just the
  name). Keep typing while it thinks; all waiting messages are sent together in order as one
  follow-up after the current reply. Messages arriving during that follow-up form the next
  batch. Each waiting message can still be removed separately.
- **The window**: one panel for the whole conversation. The head names what is happening (speaking,
  listening, working, waiting for you). The last exchange is at reading size at the bottom, just
  above the text box, with the chat so far filling the height above it: scroll up for more,
  **back to now** returns. A reply taller than the panel opens at its first line. Under it are the moods row, the text box, the **Talk
  bar**, and one bar with type, the model (**answers**) and reading aloud (**reads aloud**). **⋯** in the head holds type size (kept apart
  for docked and expanded), compact, wrap up into the brief, ask, voice and microphone, connections
  and clear conversation.
- **Talk**: the amber Talk bar, one gesture with no setting. **Tap** it and it records, your words
  going into the text box as you say them; tap again and they are sent. **Hold** it, talk, and let
  go: they are sent. Nothing waits in between. **Space** does the same while the Co-Director is
  the active panel; **Ctrl+D** does the same from anywhere in the app. While a tapped recording
  runs, **stop** beside the bar (or Shift+Enter) ends it and keeps the words in the text box,
  unsent; Enter sends at once; Esc throws the recording away. A recording in which nothing was
  said sends nothing. Right-click the bar for the microphone and language. It listens through
  your ElevenLabs key.
- **Send now**: a message sent while it works waits on a QUEUED card and goes when the reply ends. **send now** on the card, or **Ctrl+Enter** in the text box, stops the reply and sends everything waiting at once. What the reply already wrote into the project stays, and the conversation carries on from there.
- **Read along**: with **speak on** each reply is read aloud in a local Kokoro voice, and the piece being read is lit in the text. **Reads aloud**, in the bar under Talk, holds speak, the speed, play again and skip (pause and skip while a reply is read). ▶ under any reply reads that one. Install the voice once, from Models or Settings › Voice.
- **The pictures with the words**: the images a reply names or you attached, the take on the
  screen, new stills and the takes of a clip it names sit with the reply; the one being read about
  lights up. Click one to see it large inside the panel: ← → step through, **compare** puts two
  side by side, **talk about it** starts a message about it.
- **The text box** folds away with **type** (typing a letter brings it back). The app remembers
  what you left: the text box open or folded, speak on or off, the type size.
- **Expanded**: the expand button in the head fills the workspace with the Co-Director (Esc, or the
  button again, puts the layout back). A side column joins the chat: **In view** (the pictures of
  this exchange), **On the table** (the clip it is working on, ‹ › to change it) and **Still to
  decide** (its open questions; click one to answer it).
- **The Screen**: say "show the latest take" and it comes up large with the reply, playing with
  sound. The Co-Director can put takes up or clear them itself; **take it off** clears it.
- **Who wrote what**: wherever the Co-Director writes text, its words show in its own colour (the
  cyan of Clip Gen) and yours stay white; a MOOD's closing phrases are pink, the app's own lines
  amber. That holds in Clip Gen, Image Gen's prompt, the Style Sheet, the Char Sheet, a Sheet Gen
  plate's prompt, the Score, SFX and Voice cards, the Subtitle panel's lines and the Assembly
  outline. The colour goes phrase by phrase: change a phrase and that phrase is yours, the rest
  stays the Co-Director's. A one-line field (a score beat, a subtitle line) is its colour whole
  until you change it. What it added or changed since you last looked wears a small **NEW** mark
  beside the field (and beside a reference it attached in Image Gen): click the mark, or type in
  the field, and it goes. A subtitle with several new lines has one NEW in the lines header that
  clears them all. Undo takes a write and its marks back together, in one step. No box is tinted
  amber for a Co-Director write any more: amber is only the app's own lines and the last-clicked
  ring. Text it wrote before this version shows white (nothing was recorded then), except Style
  Sheet fields that carried the old amber mark, which show in its colour.
- **It can fill an editor's prompt box**: ask it to draft an image edit or a video edit and it
  opens the Image Editor on that Library image, or the Video Editor on that take or Library
  video, with its text in the prompt box. Nothing is generated: you read it, change it and press
  Generate. The box is Clip Gen's box in both editors now: it grows to show all its text, the
  Co-Director's words are cyan phrase by phrase, yours white, and a **NEW** mark sits beside the
  label until you click it or type. The model and dials on the panel stay as you
  left them. If the editor is closed or on another item, the text is there when it opens on that
  item. Say **go** instead and it queues the edit itself, as before. The text in these two boxes
  is kept on this PC, not in the project, so Ctrl+Z does not take a write here back. For that
  reason it never writes over words it did not put there: when the box holds your own text it
  tells you what the box holds and asks first.
- **It can add references**: ask it to use a picture as a reference and it puts it in the Image
  Editor's refs row, or in the Video Editor's, where it can add videos and sounds too. They join
  what is there, with a **NEW** mark on the row; it takes one off only when you ask. If the model
  or engine you picked takes fewer, or none, it adds nothing and tells you which ones do. Say
  **go** and an image edit, or a video edit on a re-gen engine, is queued with its references. In
  Image Gen it can fill A and B when it makes the card; the refs switch goes on with them. A take
  from Image Gen or a result from the Image Editor can be the next reference: it is saved to the
  Library first.
- **Models**: the model chip under Talk (**answers**) names the model in use and opens the model and
  account card. Settings lists every bridge model: Fable 5.1 (the bridge default), Opus 5.6, Sonnet 5.6,
  Opus 5.5, Sonnet 5.5, Fable 5, Opus 5, Sonnet 5, Haiku 4.5; the API lane lists the same nine
  with Sonnet 5.6 recommended. Opus 5.6 and Sonnet 5.6 need Claude Code 2.1.354 or newer on the
  bridge; on an API key, Opus 5.6 needs 30-day data retention on the Anthropic account.
- **Render and cold read**: two switches on the panel’s title bar, beside its name (their icons alone when the panel is narrow; the hover text says the rest). **render** lets it render after your GO. With **cold** on it reads the compiled prompt fresh before a render and flags what the model could get wrong. A plan waiting for you has **go** and **keep planning** buttons; go is the word GO, and renders still have to be switched on.
- **Claude Code too old**: a model newer than the installed Claude Code gets a plain line in the
  chat with **update claude code**; it runs the update and sends the message again. Settings
  shows the same line, and whether Claude Code is logged in.
- **Engines**: an Anthropic API key (default), or the **Claude Code bridge** (§2). The bridge
  keeps ONE living Claude session per conversation, sending only what changed, so long sessions
  stay lean on a subscription's usage window. Sessions reset themselves cleanly when the log
  clears or the project, model, or guides change. The bridge loads its tools up front: no
  search round before the first write.
- **The usage line**: in the bar under Talk, after every exchange: rounds, tokens read per round, tokens
  written. Hover for the split (fresh against cached) and what the prompt was made of: guides,
  project state, history, message, images. The exact prompt of the last exchange is written to
  `codir-last-prompt.txt` in the app data folder (`%APPDATA%\vi-dancer` on Windows,
  `~/Library/Application Support/vi-dancer` on a Mac; `VIDEO_DANCER_DATA_DIR` moves it), so you
  can read what it read.
- **Its guides**: twelve markdown files with load toggles (Settings → Co-Director), one per part
  of the app or per job: codi (who it is and how it works), app (the project and its tools),
  prompt (how a video model reads), clip (writing a clip and checking it), failures (the misreads
  it checks before you pay), engines (notes per model family), image, sheets, previs, ideas (the
  idea engine for loose ideas), reels (carrying on between clips) and learning. A copy you made
  of an older guide moves to `guides/old-set-2026-12-31` at the first start, so the new text
  loads; nothing is deleted. **Edit** opens a guide in the app (the Co-Director's ⋯ menu has
  **guide files…** for the list): it reads as its sections, each with its own **edit**, and
  **+ section** adds one of yours. A guide you wrote in is your version (`guides/<name>.md`,
  the text in use), and an app update is still written into it around your changes: what you
  did not touch is the update's, marked in the app's colour; where you and the update changed
  the same part, your text stays in use and the page shows both, with **keep mine** and
  **take the update's**. The **history** tab keeps every version (yours, the Co-Director's,
  the app's) and any of them can be used again; **revert**, per section or for the whole
  guide, goes back to the app's text. It saves a new rule only when told to save; those
  rules live in their own file
  (`guides/learned.md`), never a fork of the instructions, so every app update reaches them.
- **It learns from corrections**: a correction is logged to `codi/corrections.jsonl` in the app
  data folder, with a running summary in `codi/learning.json`; ask for a review and it proposes
  which ones become standing rules, saved into `guides/learned.md`. The project brief it reads
  each exchange carries your corrections word for word as well, so every lane sees them.
- **Readable replies**: bold, lists, tables, headings and code boxes with a copy button, in the
  panel and the tether. The tool log groups each tool with a count; refusals show in
  red; its test stills sit under the check that made them.
- **MOODS**: style briefs it puts on. The moods row over the text box has the **moods** button, the names of the moods that are on, and what they add to every message in tokens. The button shows every mood as a button: click = on for this session, right-click → read · edit, this message only, pin to this project, export, share, delete. `#name` in a message = that message only. **manage…** opens the mood window: every mood a card with its switch; a card opens the mood’s page, where you read it, change it and save it. **+ new** makes one on a blank sheet or has the Co-Director interview you and write it; **⇪ install a file…** takes any `.vmd`, skill `.md` or two-file skill zip (a drop on the row does the same); **community** lists what other makers share. One ships: KUNG FU ACTION. It sees every installed mood and can switch one on or off when the work calls for it. A `.vmd` is plain markdown with a small header (name, triggers, not-for, author) and two halves: how to write, what to know. Settings → General has "your name on MOODS" for the credit.
- **Hyperkinetic** (the action director): a switch on the moods row. On, it writes fights and fast action by the Hyperkinetic guide, on whichever video model the clip uses, and opens the guide’s index itself when it needs an entry. Off, it writes action the usual way. The guide and its index are two files; a copy of either in the app data’s `guides` folder takes the place of the built-in one, with no update needed.
- **The Tether** (Shift+D): a small floating window on a string. Park it beside a field, a
  section title (PROMPT, SCENE, BEATS), a beat, a char sheet, a Library image or a Bin clip
  and that becomes "this one" for the Co-Director. Nearest wins as you drag; drag the **⌖**
  onto anything to pin it; click **⌖** to cut the string until the window moves again. Hiding
  the window drops the focus. Its own box talks to the same conversation: he knows what you
  are looking at, and writes on your word exactly as in the panel.
- **It watches video** (with a Google AI key, §2): "how's the latest render of KATA?" makes it
  watch the take and answer from what it saw, quoting motion, cuts and sound. Without the key
  it reads still frames and says so.

### Continuing a plan after jobs finish

1. Ask Co-Director for the complete task, including the decisions or actions it should make
   after renders finish. It saves a plan showing the work, models, settings, counts and costs.
2. Switch **renders** on, review the displayed plan and send **GO**. That GO approves the saved
   plan, including the delegated decisions and later render calls within its stated limits.
3. Co-Director queues work and saves where it has reached. Keep the app open on that project.
   When its awaited jobs finish or fail, the app pings it with their results and its progress.
4. Co-Director uses its existing picture and video inspection tools before selecting results
   or writing dependent prompts. It decides the next action, carries it out and saves progress.
5. Read **Plan, progress and results** for the saved plan and job outcomes. **Stop plan** cancels
   queued work, requests cancellation of running jobs and keeps completed files. Switching
   **renders** off holds further dispatch and continuation.

The same notification format covers Image Gen, clips, image and video edits, scores, voice,
Enhance and other result-producing operations across their models. The Co-Director panel can
be closed while the app tracks jobs and delivers completion notifications.

Co-Director works one task at a time: it finishes a task, saves its progress and picks up the
next task in a fresh turn. Cancelling a reply pauses the plan; **Stop plan** ends it, including a
draft plan, and a stopped plan leaves the panels. A provider out of quota or signed out pauses the
plan; send **GO** to pick a blocked plan back up within what you approved. A request to queue
saved clips as they are just queues them, without a plan.

A confirmed failure can retry once within the approved allowance. A second failure blocks the
plan. A lost job means the result is unknown; it is reported without automatically submitting
it again. Reopening a project restores saved progress and reconciles confirmed outputs. Changing
the Co-Director model or exhausting the plan's limits stops continuation for review. Provider
usage follows the selected accounts; the displayed costs are descriptions, not a dollar cap.

## 11. Rendering: now, or in line

Every render surface has two buttons:
- **▶ Render now** fires the job instantly, and several can run at once. Concurrency is capped
  per provider (ModelArk allows 3 at a time; fal queues extras on their own servers). An
  instant job the provider refuses as busy drops itself back into the queue once, with a toast.
  Real errors still fail loud.
- **＋ Queue** lines it up the classic way: one at a time, in order.

The **Queue panel** opens itself the moment a job joins. The header reads **N running · M
waiting**. Every running job streams its own live supplier status (uploading, queue position,
rendering, downloading) with an ETA learned from this machine's real render history. **▶** on
any waiting job promotes it to run immediately; **↑↓** reorder the line; **⏸ pause** holds the
queue lane (running and instant jobs always finish); **✕** cancels. A waiting job cancels free;
a running job is already billing, so cancelling is best-effort.

- Results drop into the Bin in order (and adopt into the exact timeline slot being edited),
  whether or not anyone is watching.
- **Crash safety**: a render already sent to the supplier is rescued on the next launch if the
  app dies; the paid result still lands as its take. Jobs still waiting when the app quits
  don't keep running, but they persist per project, and reopening shows them as a row at the top
  of the Queue: **re-queue** puts them back in their order, **forget** drops them. Jobs are stamped to their project; switching projects parks them instead of
  rendering into the wrong one. There's also a manual "add take from file…" for anything pulled
  down by hand.
- **SAVES FAILING banner**: a failing disk save is impossible to miss and clears when a save
  lands. Projects living in cloud-synced folders get a one-time notice.
- **Chinese for Seedance and HappyWan**: a Seedance or HappyWan render sends its prompt in
  Chinese (one switch covers both), translated through the
  Co-Director's route; the English stays the recipe and the take keeps what was sent. Clip Gen's
  generated box has **EN | 中** tabs to see what goes out, and **中 chinese on/off** to send English.
- **Costs**: every engine shows a dollar estimate before rendering; ModelArk and Seedance 2.5
  bill tokens, so theirs is worked out from the token rate and assumes 16:9. Omni 1.2 bills per
  output second by size ($0.023 at 360p, $0.0695 at 720p, $0.104 at 1080p, $0.209 at 4K), and
  an edit or extend adds about $0.0087 per second sent. The SPND chip tracks per-project spend.

## 12. Image Editor and Image Gen

Double-click a Library image (or **new image** for text-to-image). The picture sits big on top,
fitted to its height with no black bars; the **Model** and **Prompt** cards fold under it;
**▶ Generate now** and **＋ Queue** are pinned at the bottom with the model and price on the
button. Every generation is a take card in the **takes** sidebar on the right: the original
first, then each branch as a row under "from original" / "from T1" (T numbers in the order
made, ▾ folds a branch). Click a card to view it and branch from it. Right-click a card for
**make primary** (swaps the Library asset and every clip using it; make primary on the
original card reverts), **save to Library**, **open in ▸**, **reveal file** and **delete branch**
(saved copies survive).
- **Crop**: works like Photoshop. Drag an edge or a corner to move that side of the box (Shift
  keeps its shape), drag inside the box to move it, scroll to zoom it around the cursor. Outside
  the box is shaded and the readout shows its size. Enter crops to exactly the box at its own
  pixels; Reset goes back to the whole picture; Escape cancels. A crop creates a new primary
  tree version. Failed saves
  keep the crop open for retry.
- **Primary references**: references use the current primary version when generation starts,
  including queued video start/end images. Image Editor edits use the node being viewed;
  choosing the original row sends the original. Missing versions report an error instead of
  silently sending another picture. Independent Library copies remain independent.
- **✏ Draw layer**: pen over the canvas (6 colors, width, clear) to point at things. Visible
  marks are flattened into what the model receives; hidden marks aren't. Kept per node,
  non-destructive. "→ lib" bakes an annotated copy to the Library for use as a reference.
- **Grow canvas**: pull any edge outward to enlarge the frame around the image (fix tight crops
  without replacing the file).
- **Model card** (every dial under its label): **model** = Nano Banana 2, Nano Banana 2.1, Nano Banana
  Pro, Nano Banana 3, GPT Image 2, GPT Image 2.5 Flare or Sunburst, Seedream 5.0 Pro, Seedream 5.0 Flash,
  Krea 3 or MiniMax H3-Image. **via** = who serves it (fal, ModelArk, Google, Venice, a Bridge
  login, or this PC for H3-Image). The Higgsfield login serves every model Higgsfield carries: all
  the Nano Bananas, GPT Image 2 and 2.5, both Seedreams and MiniMax H3-Image (Krea 3 is not on
  it). **size**,
  **quality**, GPT Image 2.5's **background**, Nano Banana 2.1's and 3's **thinking** (high first; Venice
  and Runway take none) and Krea 3's **rewrite** switch are the picked model's own dials; a dial
  the model lacks stays visible, greyed, with the reason on hover. GPT Image 2 and Seedream 5.0 Pro
  have no seed, so the seed box greys. The pick is remembered. Hover a take card to see which
  model made that result.
- **Nano Banana 3** (the first pick): on fal, Google, Venice or the Higgsfield login, 1K, 2K or 4K,
  with the thinking dial and the wide ratios (4:1, 1:4, 8:1, 1:8). 8K and transparent backgrounds
  are not offered yet.
- **Krea 3** (fal only): the image you edit plus up to 7 references, 2K (default) or 1K. The
  prompt names them `<image-1>` (the image you edit), `<image-2>` and on (the references, in the
  strip's order); a line under the prompt box lists which is which. **rewrite** on (the default)
  lets Krea rewrite the prompt before it draws, so the same seed won't repeat an image; off sends
  the words exactly. Each variant is its own call to fal; the ones that land are kept if one fails.
- **MiniMax H3-Image** (this PC, free, or the Higgsfield login on its credits): the image you edit plus up to 15 references, each
  wearing its picture number; a click on one types `<Picture 2>` into the prompt, and picture 1
  is the image you edit. Sizes are 4, 8 or 16 megapixels; **via** picks the installed size.
  **rewrite** runs its prompt expander first (its own download in the Models card). From 8
  pictures up a line warns that the read takes long: on a 16 GB card 2 pictures take about 45 s.
  On Higgsfield it runs at 1K, 2K or 4K, follows the images' shape, and has no rewrite.
- **select** (canvas toolbar, beside compare / crop / draw): choose **box** or **lasso**, drag on
  the image. Outside dims, the edge is a dashed line. The model still receives the WHOLE image;
  only the selection changes. GPT Image 2 and 2.5 on fal get the selection as a real mask (on
  Higgsfield they get the outline, like below). Nano Banana 3 on fal
  gets it as a real mask too, and the app still restores the original pixels outside it (below).
  Every other model is shown the outline in red and one instruction line is added after the prompt (the exact
  line is printed under the prompt box while a selection exists); when the result lands the app
  keeps only the selected area from it and restores the original pixels everywhere else. The
  model's raw output stays on disk beside the result. A selection locks aspect to the image's
  own shape, survives turning the tool off, and rides every generate until **clear**. If a
  model returns a different frame shape, the app skips the paste-back, keeps the raw result,
  and the tree row's hover says so.
- **compare** (canvas toolbar): base image on the left, the selected result on the right, same
  height. Base = the image that result was made from (its parent in the tree, or the
  original). Greyed while the original is selected, because it has no base.
- **Takes sidebar**: drag its left edge to resize, › folds it to a strip (‹ takes brings it
  back), and the zoom slider or ctrl + scroll over the cards sizes them. Remembered.
- **Open in an external editor**: right-click the original card or any take (also Library
  images and Image Gen takes) → **open in ▸** → an editor found on the machine (Photoshop,
  Illustrator, Affinity Photo, GIMP, Krita, Paint.NET, Clip Studio Paint, Paint) or **choose
  another app…** (remembered; the last one used lists first). The app opens a COPY in the
  project's `external-edits` folder; the original never changes. It watches that copy and any
  same-name file beside it in another format (PSD, PSB, TIFF, PNG, JPG, WEBP). When the user
  returns to Video Dancer after saving, it asks **"a new edit was made, want to import it?"**
  Yes lands it as a new Library image linked to its source (same folder, titled
  `@<source>_edit`); PSD and TIFF are flattened on the way in. No does nothing until the next
  save. A PDF cannot be read: the app says so and asks for a PNG export.
- **Output controls**: aspect ratio (auto plus the ratios the picked model supports), variants
  (1 to 4 per run), optional seed where the model has one. The price follows the model, size,
  quality and reference count. The model starts on Nano Banana 3; a model picked before stays picked.
- **▶ Generate now / ＋ Queue**: both go through the Queue. Generate now runs at once, ＋ Queue
  waits its turn; press again for another render. Each run lands in the tree and the panel
  jumps to it.

**Image Gen** (the panel beside it): Krea 2 on your own GPU, free, through the bundled engine.
Clip Gen's grammar: prompt with @mentions and trigger-word chips, two refs (scene and subject,
a boost number under each, a REFS switch; off = plain text-to-image), model (official Krea 2
rows or Civitai checkpoints, installed from the Models card's image section), aspect, size
(1 to 2 MP), renders (1 to 4), seed, and the LoRA stack (as many LoRAs as you add, each with
a 0-2 weight slider, chained in order, the fixed unleashed row, a LORA switch).
**MiniMax H3-Image** sits last in the model list:
text to image at 4, 8 or 16 megapixels, with Krea 2's refs, LoRAs and unleashed greyed while it
is picked. ▶ Generate adds a take; ＋ Queue lines renders up one
at a time, each with the prompt and settings it had when it was queued (change the prompt,
loras or anything else and queue again freely while one renders). Takes: ★ keeper, drag to the Library, open in Image Editor, open in an external
editor, reveal, delete; each remembers exactly what ran. If the engine crashes mid-render the
wait stops within seconds with the reason and the engine restarts clean. References over
4 megapixels are sent as a smaller working copy (the Library file is untouched; the model
resizes references to the render size anyway). "Windows ran out of memory loading the model"
means exactly that: close other apps or pick a smaller model, then **⏻ free GPU** in the Models
card and try again.
- **Take as reference**: drag a take into reference A or B, including a take from another
  Image Gen card. It joins the Library and fills that slot; the prompt and other settings stay.
- **LoRA sidebar**: local | civit. local reads the folders you point it at and finds each
  file's trigger words, base and thumb on its own (a sidecar, else Civitai by hash, in the
  background). civit browses Civitai for Krea 2 LoRAs (search, sort, ★ favorites, previews
  scroll on hover); download lands in its own folder with previews; use fills a slot.
  Right-click a row for its Civitai page or its posted examples in a window; the examples
  select like Watched tiles, ~ tags them for the Co-Director, right-click gives the prompt and
  loras.
- **drop png here to read**: drop any Comfy or A1111 PNG on the box beside the refs; the menu
  offers send to prompt (fills the prompt only) and lists the LoRAs used, with use or search
  civit.
- **Co-Director**: writes the prompt, adds or removes refs, and sees the open image gen's refs
  and ★ take in every exchange; reads every take's prompt, a lora's examples and the pictures
  tagged with ~; with renders on, one go lines up many prompts on the gen (see §10).
- Image gens are Bin citizens (their own card); double-click reopens, drag the tile to the
  Library to keep the ★ take. Civitai downloads and favorites need your key (Settings has a
  sign-in check); browsing does not.

## 13. The Video Editor (one editor for vid2vid)

When a take is 90% right, don't re-roll it. Edit it with words. There is ONE editing surface:
the Video Editor results tree. (The old Clip Edit panel is gone; clips it made are ordinary
clips.)

- **Ways in**: **⑂** on any take (Clip Gen take row, or a rendered timeline block), or
  right-click a Library video → **⑂ edit v2v**. The tree opens rooted on that video. A timeline
  block's trims ride in as the edit window.
- **The window**: edits take up to 15 seconds at a time (a HappyWan edit or extend takes 2 to
  45, a Muse Video 2 one 4 to 30). Slide the amber window along the
  source (drag the edges to trim, drag the middle to move) to pick exactly which part gets
  edited. Only the windowed piece uploads.
- **Model, via and mode**: Clip Gen's model and via rows, then the mode. Switching keeps every
  input; ones the model can't use grey out.
  - **edit**: a frame-true word edit of the window, prompt only. *"Remove the ball. Keep
    everything else the same."* Gemini Omni Flash 1.2 on the Google key, up to 15 seconds,
    360p to 4K out, roughly $0.08 per second all-in at 720p; Kling O3 Edit, 3 to 15 seconds,
    keeps the original audio, call the source @Video1, about $0.17 per output second.
    HappyWan, on fal, Venice or a Higgsfield API key: a window of 2 to 45 seconds, 480p to
    1080p out, the same length back with its sound made again; $0.10 a second at 720p on fal
    and Higgsfield, and the source is billed by the second too.
    Muse Video 2, on the same three: a window of 4 to 30 seconds, 720p out, the same length back
    to the whole second. It makes new sound unless the words end with "Keep @Video1's original
    audio unchanged." $0.08 a second on fal and the source billed the same, $0.16 on Higgsfield,
    Venice's own quote on Venice.
  - **extend**: adds 3 to 10 seconds to the end of the video (a length, or auto), prompt only,
    up to 30 seconds in all. A video it made itself continues from its session on Google.
    HappyWan, on fal, Venice or a Higgsfield API key, adds 2 to 45 seconds (auto on fal
    only) and the new part comes back on its own, as its own take: drag it to the timeline
    behind the source. Muse Video 2 does the same on the same three: 4 to 30 seconds more after a
    source of 4 to 30. Call the source "the previous video" and say what happens next.
  - **lip-sync**: re-times the mouths to a voice, no words. When the voice and video lengths
    differ: cut off, loop, bounce, silence or remap.
  - **re-gen** (Seedance, MAGI-2, HappyWan, Muse Video 2): the source rides as `@video1` with the full reference suite around
    it: image refs, extra videos, audio windows, plus output duration / resolution / aspect
    (up to 1080p on Seedance 2.5). Runs on fal or on your Higgsfield Bridge login (Seedance 2 / 2.5).
    MAGI-2 re-gens on Sand AI, your Higgsfield login or a Higgsfield API key: the source rides
    as a video reference, the dials show MAGI-2's own lengths, size and aspects, and the window
    still takes up to 15 seconds. No rewrite switch there. HappyWan and Muse Video 2 re-gen
    the same way, on fal, Venice, a Higgsfield API key or your Higgsfield login.
- **The bar** under the picture shows the video's frames with play, mute and timecode on one
  row; the window's brackets stay dim until it is trimmed.
- **Every generation is a take card** in the **takes** sidebar (the Image Editor's grammar).
  Click a card and Generate branches from it. Nothing touches the Bin or Library until a
  result is taken out.
- **Keep a result by dragging its card out**: onto empty Bin space = a new clip (the result
  becomes take 1) · onto a clip card = a new take on that clip · onto the timeline = a new clip
  with its block placed at the drop point. The right-click bake menu does the same, including
  bake to **Library videos**, where the result can turn around and become `@video1` for the
  next generation.
- **◉ primary** (Library-video sources only): the Library entry wears this node's render, every
  @video ref using that video follows it, and it reverts to the original anytime. Takes are
  immutable, so takes bake instead.
- **Delete branch** (right-click) removes a card and the takes made from it; baked copies survive; the branch
  holding ◉ refuses with the reason.
- Tree generations queue like any paid job: live status, ETA, cancel, spend ledger, crash
  recovery.
- **Chain it**: ⑂ on an edit's take keeps going; every step keeps its own takes.

## 14. Projects, saving, sharing

- **New** creates a project folder (images + renders + project file). **Open** shows EVERY
  project the app has opened as a thumbnail grid, newest first, no limit: four across, four
  rows showing, scroll for more. Each card shows the name, the clip and image counts and when
  the project was last saved; hover it for the folder path. **Click selects, double-click
  opens.** Right-click a card for open, rename, duplicate, choose cover, pin, reveal, remove
  from list, delete (to the Recycle Bin, never a hard delete), and the group entries. All
  media imports copy INTO the project folder.
- **The Open window's header**: **recent first** is a switch (recent first, or A to Z). The
  **search** field has the focus when the window opens: type part of a name and it looks
  through every group; **Enter** opens the first one found. **New project** makes a project
  without leaving the window.
- **Project groups** (Open window only; nothing on disk moves) are the tab row under the
  header, the same row as the Bin's: **ALL** first (every project, where the window opens),
  one tab per group with its count, then **+ group**. Click a tab = that group; ctrl-click =
  add another, each under its own heading; drag a tab = reorder. Drag a card onto a tab to
  file it there, or onto ALL to take it out of its group; ctrl-click or shift-click several
  cards first and they go together. A card's right-click has **new group…** and **↪ the
  group names** too. In ALL each filed card wears its group's name. Right-click a tab to
  rename or delete the group (its projects stay in the list, never deleted). A project made
  with **New project** while one group's tab is open is filed in that group; the New Project
  window has a **group** line to change it.
- **Pin**: the star on a card (it shows on hover) keeps that project first, in either order.
- **Choose cover…** (right-click a card): pick one of the project's own images as the card's
  picture. Without a pick the card wears the project's first image; **use automatic picture**
  goes back to that.
- **A missing project** (its folder was moved, renamed, or its drive is unplugged) stays as
  a greyed card. Right-click → **locate…** and pick where the folder is now: the card keeps
  its place, group, pin and cover. **Remove from this list** drops the card.
- **Find projects…** (Open window header): pick a folder and every project inside joins the
  list. On first launch the app also looks beside the projects it already knows and adds what
  it finds. **Browse…** opens one project folder. The small **▾** beside Open is a quick list
  of the eight newest.
- **Cloud-synced projects** (Dropbox, OneDrive): saves keep landing while the sync client holds
  the project file. The app retries for a few seconds, then writes in place and keeps the full
  copy beside it as `project.json.tmp`. The red "SAVES FAILING" bar appears only when no save
  can land at all; pausing sync clears it.
- **Playgrounds**: the Open window's **SAMPLES** tab (the last one in the row) holds the
  downloadable sample projects. One click downloads (cached) and stamps a fresh copy as a
  normal project. First one: **1 AM**.
- Saves are atomic; undo history runs ~80 steps deep; media files are never silently deleted.
- **Snapshots** (💾): save a named state of the whole project and restore it later. The working
  copy stays current until the user chooses to restore.
- **Send to project**: right-click clips, images, music, videos, char sheets, styles, scores,
  voices, image gens or a whole timeline → **send to project** → pick a recent project or
  browse. Ctrl-click across the Bin and Library cards first and every pick goes together
  (**send N to project**). Copies land there in a folder named after this project; a timeline
  brings every clip, take, ref and track it uses; an image gen brings its takes and refs. The
  open project is never touched, and the receipt toast lists anything skipped.
- Old projects migrate automatically on open.
- **Settings > General → Clean up unused media** (**Review unused files**) sweeps orphaned files in
  the open project: scan first, confirmed delete with a real count and size, then it deletes only
  the files it showed, and nothing if the project changed in between. It refuses to run
  mid-render or mid-import.

## 15. Export

**⬆ Export** on the timeline → mp4 via bundled ffmpeg. What the monitor plays is what renders:
multi-track composite (topmost wins, 👁-hidden tracks excluded), gaps black, per-block speed
baked into video and audio, effects baked at full resolution, audio lanes with keyframes and fades,
music mixed under, mutes honored, storyboard blocks as held beat frames. An I/O range exports
just that window. Resolution 480 / 720 / 1080p, fps auto / 24 / 30. H.264 CRF 18, AAC,
faststart. **✕ in the timeline toolbar cancels a running export**; a failed export never leaves
a truncated file that looks finished. Video dissolves blend both moving shots over the monitor's
transition window with effects retained. Missing source handles repeat edge frames; audio fades
remain separate.

**Subtitles**: when the SUB track has blocks, the export row **subtitles** picks **burn in** (drawn into the picture as the Monitor shows them), **.srt** (one file per language beside the video, named after it: `film.srt`, `film.ja.srt`) or **off**. Both follow the export range.

One clip instead of a sequence: right-click it in the Bin → **export keeper as…**, or alt-drag the
tile onto the desktop or any folder (the file copies out; the original stays in the project).

## 16. Make it yours

- **Themes** (⚙ Settings): OG VDancer (amber on black), DECK (neon green), WINTERMUTE (steel
  blue), FUCKUP (70s cream, walnut, burnt orange, avocado). Or hit "customize colors": every
  color gets a picker, changes preview live, and "Save as theme…" keeps it under its own name.
- **Workspaces**: save the current layout under a name, switch from the big button in the middle of the top bar (it shows the active workspace's name).
- **About** (click the "Video Dancer" logo): version, FFmpeg attribution, the crash-log folder,
  and re-entry to the onboarding (replay the API setup guide or the panel tour anytime).

## 17. Shortcuts (global)

Space = play/pause (fronted monitor owns it) · ←/→ = step the playhead a frame (Shift = 5) ·
↑/↓ = prev/next cut · , / . = nudge the selected block a frame (Shift = 5) · Home/End · J/K/L =
play backward / stop / play (again = faster) · C = slice tool ·
Ctrl+K = razor · Q / W = ripple start/end to playhead · S = snap toggle · A = select forward
(V/Esc cancels) · V = selection tool · P = pen (audio keyframes) · Ctrl+R = Clip Speed / Duration · M = marker · I/O = in/out range (and the take monitor's window in Clip Gen) ·
− = zoom out · = zoom in · \ = fit · Ctrl+C/X = copy / cut · Ctrl+V = paste (overwrite) ·
Ctrl+Shift+V = paste (insert) · Del = remove block/group/gap (a linked clip goes whole; Alt+Del =
one half) · Esc = clear/disarm/restore · Ctrl+Z / Ctrl+Shift+Z (or Ctrl+Y) = undo/redo ·
? = the in-app cheat sheet (it also covers every drag gesture) · Ctrl+scroll = thumbnail zoom
(Bin/Library) or timeline zoom at cursor. Drag modifiers: Shift = hold time · Ctrl on drop =
insert · Ctrl+Alt-drag = slip · Alt-drag = duplicate · Alt on an end trim = leave the gap ·
Ctrl on a flush edge = rolling trim. All suppressed while typing in a field.

## 18. Troubleshooting

- **SmartScreen / Gatekeeper warnings**: expected for the unsigned beta; see §2 Install.
- **"connect a supplier" banner**: no supplier key saved yet (⚙ Settings → Connections).
- **A render errored**: usually the supplier account is out of credit, or the model rejected an
  input. The Queue shows the supplier's real error detail, including field names.
- **ModelArk rejects a render**: check the no-real-human-faces reference policy and that video
  ref slots are empty (not supported there yet).
- **The app died during a render**: relaunch; completed renders are rescued automatically, and
  waiting ones come back as a Queue row with re-queue / forget.
- **A clip plays the wrong take**: check the slot's take picker (take N/M ▾ on the block). A
  slot choice overrides the keeper; S-B means it's playing the live storyboard. A dotted amber
  ring + ★ means the block is dynamic and follows the keeper.
- **SAVES FAILING banner**: the project folder isn't accepting writes (disk full, permissions,
  or a cloud-sync folder holding locks). Fix the folder; the banner clears on the next good
  save.
- **Frames look wrong after slicing**: thumbnails sample only the block's own window; toggle
  the filmstrip off/on.
- **Co-Director bridge greyed out**: Claude Code isn't detected. Install it and log in from
  Settings → Connections (§2), then reopen Settings.
- **Logs**: click the "Video Dancer" logo → About → open the log folder. `main.log` holds the
  session's errors, every supplier exchange in full and your project names and paths: read it
  before you send it.

## 19. Known limitations (current beta)

Unsigned installers; macOS has no auto-update. Seedance 2.5 is token-billed, so its price is
an estimate that assumes 16:9. ModelArk video refs aren't wired; Higgsfield's developer API has
no Seedance engine yet (the Bridge login does). MAGI-2 is not proven live yet on any of its
three ways, has no edit, extend or lip-sync, and a Sand AI job cannot be cancelled. HappyWan is proven on the Higgsfield login only: fal, Venice and the Higgsfield key await a first take. Muse Video 2 has one landed clip, on a Higgsfield login; fal, Venice, the Higgsfield key and every Muse edit and extend await a first take. Video edits (EDIT mode) come back fixed at 720p / 16:9 / 24fps and window sources
longer than 10s. Waiting queue jobs don't auto-resume after a quit (they persist and offer a
re-queue; a render already sent to the supplier is rescued).

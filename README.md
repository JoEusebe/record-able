Non-paid sponsor:
--
![showcase](https://cdn.modrinth.com/data/cached_images/c492ccf06e399d32da83829fcdb591655fcea2d0_0.webp)
[My dis and mod's co-owner resource pack!](https://packsmc.com/pack/partisans-pvp-overlay-c7dc10be)
--

## Record-able

A lightweight screen recording mod for Fabric that lets you record, clip, edit and share your gameplay without leaving the game. Supports Minecraft 1.20.2 through 26.4 and newer across four build variants, on PC and on Android launchers (Zalith, Pojav, FCL).

**[Download the latest version](https://github.com/JoEusebe/record-able/releases/latest)** | [Report a bug](https://github.com/JoEusebe/record-able/issues) | [Discord](https://discord.gg/wa4QDeCz8s)

### What does it do?

Record-able captures video and audio straight from your Minecraft session. No external software needed, no performance tanks. FFmpeg is downloaded on demand instead of being bundled, so the jar stays small.

## Which file do I need?

| Minecraft | File | Java |
| :- | :- | :- |
| 1.20.2 to 1.20.4 | `legacy` | 17 |
| 1.20.5 to 1.21.11 | `sandwich` | 21 |
| 26.1 to 26.3 | `modern` | 25 |
| 26.4 and newer | `future` | 25 |

1. Install Fabric Loader and Fabric API for your Minecraft version.
2. Download the matching jar from the [latest release](https://github.com/JoEusebe/record-able/releases/latest) and put it in your `mods` folder.
3. Start the game. The welcome tour sets up the rest, FFmpeg included.

## What's new in V1-0.11.6H1

- Minecraft 26.4 support (new `future` jar)
- Recording Aspect (9:16, 1:1 and more) with a crop editor
- HEVC and AV1 recording on the graphics card
- Hide Elements: chat, HUD, boss bar and scoreboard left out of recordings (1.21.6+)
- Replay Buffer saves have sound
- Optional Direct GPU Encoding and Deferred GPU Motion
- Android Phone Encoder Test
- The panic key now blacks out recordings, clips and replays too
- If the graphics card encoder refuses to start, another one takes over and the reason is shown

The full list is in the [release notes](https://github.com/JoEusebe/record-able/releases/tag/V1-0.11.6H1).

## Key features!

- Hardware encoding (NVIDIA NVENC, AMD AMF, Intel QuickSync, Apple VideoToolbox) picked automatically, with software x264 as the fallback
- H.264, HEVC and AV1 on graphics cards that support them
- MP4, MKV, MOV and WebM output
- Performance Preset slider, Record Quality presets and custom bitrate
- Recording Aspect: record in 9:16, 1:1, 4:5, 21:9 or your own shape, and place the crop yourself
- Game audio with precise A/V sync, so long recordings never drift into slow motion
- Microphone and Push-to-Talk with a mic indicator, noise suppression, and separate game and mic tracks
- Simple Voice Chat integration (optional): proximity chat goes into your recordings
- Pause and resume, bookmarks, and a max file size with auto-stop
- Record Menus & Inventories: chests, chat and the pause menu show up in your videos
- Crash recovery: unfinished recordings are found on the next launch and repaired
- Renderer detection for OpenGL, Vulkan (VulkanMod), Zink, MobileGlues, GL4ES and ANGLE, with the right capture route for each
- Optional GStreamer video backend, and HandBrake compression after recording
- Experimental and off by default: Light Recording (NV12) and Direct GPU Encoding, both for 1.21.6+ with OpenGL

### Auto-Clips and Clip Now

Record-able can save clips by itself when something noteworthy happens:

- **Kills**: melee, projectiles, modded weapons, end crystals and bosses, plus a death message fallback for servers that hide health
- **Deaths, dimension changes and advancements**
- **Custom triggers**: chat phrases, entering a chosen dimension, low health
- **Kill Montages**: pre-roll, the kill and post-roll in one clip
- **Clip Now** (like Medal): one key saves the last 30 seconds whenever you want

Each trigger has its own clip length and a cooldown.

### Replay Buffer

Save the last 10 seconds to 5 minutes of gameplay, with sound, at any time. The buffer is compressed as it captures and kept on disk, so it will not eat your memory.

### Deferred Capture

Capture at a low frame rate to keep the game smooth, then render a smooth video afterwards, with optional motion smoothing. Sessions you do not render right away wait in the Pending Renders list. Deferred GPU Motion does the smoothing on the graphics card (NVIDIA RTX 30 or newer).

### Video Collection and Player

- Browse every recording and clip with search, sorting, tags and a clip type filter
- Lock, tag or delete several videos at once
- Built-in player with a waveform seek bar, kill, death and bookmark markers, frame stepping and trim
- Export presets for Discord, X, YouTube Shorts, WhatsApp or a small file

### Video Editor

A CapCut-style multi-clip timeline editor right in the game (desktop):

- Split, trim, rearrange and duplicate clips, change speed, reverse, fade
- Effects, captions, images and GIFs with animations
- YouTube Poop tools: Freeze, Stutter, Scratch, Chop, Shuffle and a one-click Remix!
- Export at 1080p, 720p or vertical 9:16. The original is never changed

### Camera Overlay and PNGtuber

- Show your webcam, a VTuber app's virtual camera, an app window, a video file or a network stream in your recordings and clips
- Green or blue background removal, any size and place, and phone cameras on Android
- PNGtuber avatars that talk when you talk, made from your Minecraft skin or your own pictures

### Element Editor, Overlays and Watermarks

- Drag, resize and align every overlay element, with YouTube and TikTok safe area guides
- Watermark editor with images, text and animated previews

### Streamer Mode and Censoring

- Censor bars that follow parts of the screen (chat, F3, scoreboard, hotbar, player list and more)
- Hide Elements: leave chat, the HUD, the boss bar or the scoreboard out of the video (1.21.6+)
- Hide F3 coordinates, and a chat censor for coordinates, IP addresses and your own words
- Panic key that blanks your screen and your recording instantly

### Plugins

- **Filter Extension Pack**: 13 live filters (Pixel Art, ASCII, VHS, CRT, Noir, Night Vision and more)
- **Share Extras**: copy a clip to the clipboard, open upload pages, or send it to Discord through your webhook
- Your own filter files (.json, no coding) or Java plugins in the plugins folder

### Sharing

Upload straight from the game to [re.share-abl.ink](https://re.share-abl.ink/) (up to 4 GB, 7, 30 or 60 day links) or Litterbox (up to 1 GB, 72 hours). Uploads go in chunks with retries, so big files survive a shaky connection.

### Themes, Accessibility and Help

- Menu themes, a Fit Screen GUI mode, and High Contrast, Plain Panels and No Theme Animations options
- Capture Diagnostics with a setup advisor, one-click fixes and an encoder benchmark
- Create Bug Report and Upload Log, with private details removed first
- Setting profiles you can save, load, or link to a world or server

## How does FFmpeg work?

On first launch, Record-able offers to download FFmpeg for you from trusted sources (gyan.dev, johnvansickle.com, evermeet.cx, and Maven Central for Android). Downloads are checked with SHA-256 or MD5 where the source publishes a hash. Nothing is downloaded until you click. One-time setup, then you're good to go.

## System requirements (because ofc)

- Fabric Loader and Fabric API
- The Java version from the table above
- FFmpeg (downloaded on first use when prompted)
- Mod Menu (optional)

## Controls

| Key | Action |
| :- | :- |
| `-` (minus) | Start or stop recording |
| `=` (equals) | Pause or resume |
| `F9` | Settings |
| `F12` | Video Collection |
| `F8` | Clip Now (switch it on in settings first) |
| `K` | Watch Last Clip |
| `V` | Push-to-Talk |
| `O` | Recording settings |
| `P` | Pending renders |

Every key can be changed in Minecraft's controls menu. There are more to bind there, such as the panic key, save replay buffer, add bookmark, censor overlay, Recent Clips and next profile. The pause menu has buttons for the most used ones.

## Technical details for the power-users!

Uses OpenAL loopback for audio capture with microsecond-precision timestamps to prevent A/V drift. Frames are scaled on the graphics card, and encoding runs on a background thread with a bounded queue, so a slow encoder drops frames instead of freezing the game. Custom FFmpeg parameters are supported if you want full control, and a performance line in the log every 10 seconds tells you what is slowing a recording down.

Video uploads use SNI pinning and trusted-chain fallback for reliable TLS connections on all platforms, including HTTPS-inspecting proxies and mobile JVMs.

## Source code

The source for each variant is attached to the [latest release](https://github.com/JoEusebe/record-able/releases/latest): the `-src.zip` files are projects you can build, and the `-sources.jar` files are for reading along in your IDE.

## Compatibility

Replay Mod and Flashback are supported: replay playback can be auto-recorded, Record-able pauses while Replay Mod exports, and steps aside while Flashback exports with sound. ViaFabric, ViaFabricPlus and the other Via mods are supported too.

A built-in compatibility checker warns you at startup if a known conflicting mod is detected.

That said, running multiple recording mods side by side can still cause visual or audio quirks, so your mileage may vary. (Shout-out to each respective mod's authors)

Also: high quality, high FPS, high resolution and long recordings eat up a lot of memory, CPU and disk (so better be careful!)

# Disclaimer:

For complete clarity, this project was and is AI assisted.

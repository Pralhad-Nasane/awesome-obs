# Awesome OBS Studio [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<div align="center">

<a href="https://obsproject.com">
	<img src="assets/banner.png" width="95%" alt="Awesome OBS Studio">
</a>

> Open-source software for video recording and live streaming.

</div>

## Contents

- [Plugins](#plugins)
- [Scripts](#scripts)
- [External Tools & Utilities](#external-tools--utilities)
- [Themes & Distributions](#themes--distributions)

## Plugins

### Official & Core Plugins

- [OBS Browser](https://github.com/obsproject/obs-browser) - CEF-based browser source plugin for embedding web content in OBS.
- [OBS WebSocket (Built-in)](https://github.com/obsproject/obs-websocket) - Lets external apps and scripts control OBS remotely.

### Streaming & Production

- [Advanced Scene Switcher](https://github.com/WarmUpTill/SceneSwitcher) - Automates scene switching and actions using custom rules.
- [Aitum Multistream](https://github.com/aitum/obs-aitum-multistream) - Integrated multi-platform streaming inside OBS.
- [Aitum Vertical](https://github.com/aitum/obs-vertical-canvas) - Vertical 9:16 canvas for TikTok, YouTube Shorts, and Instagram Reels.
- [Autostarter](https://github.com/DaviBe92/Autostarter) - Auto-launch programs like chatbots and tools when OBS starts.
- [Directory Watch Media](https://github.com/exeldro/obs-dir-watch-media) - Auto-update media source based on folder contents.
- [Downstream Keyer](https://github.com/exeldro/obs-downstream-keyer) - Add persistent overlays across all scenes for consistent branding.
- [Multiple RTMP Outputs](https://github.com/sorayuki/obs-multi-rtmp) - Stream to multiple platforms simultaneously.
- [SE.Live (StreamElements)](https://github.com/StreamElements/obs-streamelements-core) - Integrates Twitch, YouTube, and Facebook chat, alerts, and activity feeds.
- [Source Dock](https://github.com/exeldro/obs-source-dock) - Pop any source out into a movable dock.
- [VDO.Ninja](https://github.com/steveseguin/vdo.ninja) - Bring remote video feeds into OBS over WebRTC with low latency.

### Recording & Output

- [Branch Output](https://github.com/OPENSPHERE-Inc/branch-output) - Transmit individual sources via RTMP/SRT independently for multi-destination streaming.
- [DistroAV (NDI)](https://github.com/DistroAV/DistroAV) - Send and receive video over IP via the NDI protocol for dual-PC setups.
- [OBS Teleport](https://github.com/fzwoch/obs-teleport) - Open-source NDI alternative for network video transmission between OBS instances.
- [Replay Source](https://github.com/exeldro/obs-replay-source) - Instant replay playback using a buffered memory source.
- [RTSP Server](https://github.com/iamscottxu/obs-rtspserver) - Plugin for streaming OBS output to RTSP clients.
- [Source Record](https://github.com/exeldro/obs-source-record) - Record individual sources or scenes without affecting the main stream.
- [Virtual Display](https://github.com/MolotovCherry/virtual-display-rs) - Create virtual displays for extended desktop, useful for VR and multi-monitor streaming setups.

### Visual Effects & Filters

- [3D Effect](https://github.com/exeldro/obs-3d-effect) - Transform sources in 3D space with rotation and perspective effects.
- [Composite Blur](https://github.com/FiniteSingularity/obs-composite-blur) - Blur filter supporting Gaussian, Box, and Bokeh algorithms with alpha channel handling.
- [Freeze Filter](https://github.com/exeldro/obs-freeze-filter) - Instant freeze frame effect for any video source on demand.
- [Move Transition](https://github.com/exeldro/obs-move-transition) - Create smooth, animated scene transitions for sources.
- [OBS Color Monitor (Scopes)](https://github.com/norihiro/obs-color-monitor) - Color grading and monitoring tools with waveform, vectorscope, and parade scopes.
- [Retro Effects](https://github.com/FiniteSingularity/obs-retro-effects) - Collection of retro-style filters including CRT, VHS, and vintage effects.
- [ShaderFilter](https://github.com/exeldro/obs-shaderfilter) - Apply custom GLSL/HLSL shader filters to any source with shader programming support.
- [ShaderFilter Plus](https://github.com/Limeth/obs-shaderfilter-plus) - Rust-based rewrite of obs-shaderfilter with performance improvements.
- [StreamFX](https://github.com/Vhonowslend/StreamFX-Public) - Effects plugin providing 3D transforms, blur, shaders, and glow filters.
- [StreamFX FreeFX Fork](https://github.com/xoxfaby/obs-StreamFX) - Community-maintained fork of the StreamFX effects plugin.
- [Stroke Glow Shadow](https://github.com/FiniteSingularity/obs-stroke-glow-shadow) - GPU-accelerated stroke, glow, and shadow filters for masked sources.

### AI & Machine Learning

- [Background Removal](https://github.com/royshil/obs-backgroundremoval) - AI-powered virtual green screen using neural network segmentation to remove backgrounds without physical green screen.
- [CleanStream](https://github.com/royshil/obs-cleanstream) - AI-powered profanity filter that removes unwanted words from live audio streams.
- [Face Tracker](https://github.com/norihiro/obs-face-tracker) - AI-powered face tracking that auto-crops and centers speaker using face detection for dynamic camera focus.
- [LocalVocal](https://github.com/royshil/obs-localvocal) - Fully offline Whisper-based subtitles and translation with no cloud required, supporting multiple languages.
- [OBS Captions Plugin](https://github.com/ratwithacompiler/OBS-captions-plugin) - Closed captioning using Google Speech Recognition API.

### Audio

- [Audio Monitor](https://github.com/exeldro/obs-audio-monitor) - Audio monitoring filter for routing audio to specific output devices.
- [GStreamer](https://github.com/fzwoch/obs-gstreamer) - Integration for custom audio and video processing pipelines.
- [OBS-ASIO](https://github.com/Andersama/obs-asio) - Native ASIO driver support for OBS providing low-latency audio for musicians.
- [Tuna](https://github.com/univrsal/tuna) - Real-time "Now Playing" music info from media players including Spotify, VLC, MPD, and more.
- [Waveform](https://github.com/phandasm/waveform) - Real-time audio spectrum analyzer and waveform visualizer.
- [Win-Capture-Audio](https://github.com/bozbez/win-capture-audio) - Capture audio from specific applications to isolate audio from individual programs instead of entire system.

### Camera & Video Sources

- [DroidCam OBS](https://github.com/dev47apps/droidcam-obs-plugin) - Use Android/iOS phones as wireless webcam sources in OBS.
- [iOS Camera Source](https://github.com/wtsnz/obs-ios-camera-source) - H.264 video streaming from iPhone cameras over USB.
- [OBS Kinect](https://github.com/SirLynix/obs-kinect) - Use Kinect depth sensors for virtual green screen and body detection.
- [RemoteCam](https://github.com/Ruddle/RemoteCam) - Stream an Android camera to desktop as an OBS source or v4l2 webcam.
- [Spout2 Plugin](https://github.com/Off-World-Live/obs-spout2-plugin) - Spout2 integration for GPU texture sharing between applications on Windows.

### Input & Interaction

- [Input Overlay](https://github.com/univrsal/input-overlay) - Visualize keyboard, mouse, and gamepad inputs on stream.
- [MIDI Control](https://github.com/nhielost/obs-midi-mg) - Control OBS with MIDI controllers and devices.

### Overlays & Browser Sources

- [All-Chat](https://github.com/caesarakalaeii/all-chat) - Open-source multi-platform chat overlay that merges Twitch, YouTube, Kick, TikTok, and Discord chat into a single OBS browser source. Renders 7TV/BTTV/FFZ emotes natively.
- [Bongobs Cat Plugin](https://github.com/a1928370421/Bongobs-Cat-Plugin) - Bongo Cat animation overlay synchronized with keyboard/mouse input.
- [CrossChat](https://github.com/RandyNorthrup/crosschat-obs) - Multi-platform stream chat window with replies, moderation and browser sources.
- [Meme Box](https://github.com/negue/meme-box) - Manage and trigger media clips via browser source interface.
- [Pogly Standalone](https://github.com/PoglyApp/pogly-standalone) - Real-time collaborative stream overlay editor with SpacetimeDB backend.

## Scripts

### Lua Scripts

- [Advanced Timer](https://github.com/cg2121/obs-advanced-timer) - Timer script with multiple modes and custom formatting.
- [Auto Execute Commands](https://github.com/rse/obs-scripts) - Execute commands on OBS startup/shutdown, part of rse/obs-scripts collection.
- [Lenscorrector Professional](https://github.com/The-Geek-Freaks/Lenscorrector-Professional) - Lens distortion correction filter with alignment grids and camera profiles.
- [Libre Macros](https://github.com/upgradeQ/OBS-Libre-Macros) - Macro engine for scene and source automation.
- [Lumetric Corrector](https://github.com/The-Geek-Freaks/lumetric_corrector) - Color correction and grading filter with presets and 3D LUT support.
- [OBS Bounce](https://github.com/insin/obs-bounce) - Animate sources with DVD-logo style bouncing or physics movement.
- [Vignetter](https://github.com/The-Geek-Freaks/Vignetter) - Vignette filter with four shapes, color blend modes, and presets.
- [Zoom to Mouse](https://github.com/BlankSourceCode/obs-zoom-to-mouse) - Automatically zooms display capture to follow mouse cursor with smooth interpolation for tutorials.

### Python Scripts

- [Auto-Fullscreener](https://github.com/The-Geek-Freaks/Auto-Fullscreener) - Opens fullscreen projectors on a chosen display at startup or by hotkey.
- [Countdown Timer with Sound](https://github.com/KernFerm/countdown-timer-obs) - GUI countdown timer with Pygame/Tkinter interface that imports .mp3/.wav sounds and plays them at specific times.
- [Date Time](https://github.com/deadbraindev/obs-date-time) - Real-time date and time display that updates text sources with current timestamp.
- [Now Playing (Linux)](https://github.com/shock59/now-playing) - Displays Spotify/media player song title, artist, and album artwork for Linux using browser source (requires PyGObject, PyYAML, Tornado, websockets, playerctl).
- [Random Scene Switcher](https://github.com/deadbraindev/obs-scene-switcher) - Random scene selection at intervals.
- [Random Text Generator](https://github.com/revenkroz/obs-random-text) - Display random text from lists with hotkey support, optional sound effects, and animations.

### Scripting Resources

- [OBS Lua Reference](https://github.com/midnight-studios/obs-lua) - Lua scripting reference and examples for OBS.
- [OBS Scripting Reference](https://github.com/upgradeQ/Streaming-Software-Scripting-Reference) - OBS Python API documentation and scripting examples.

## External Tools & Utilities

### Remote Control & Automation

- [Bitfocus Companion](https://github.com/bitfocus/companion) - Production automation and OBS control with Stream Deck integration.
- [Kruiz Control](https://github.com/Kruiser8/Kruiz-Control) - Event-driven automation scripting for OBS and Twitch.
- [OBS Blade](https://github.com/Kounex/obs_blade) - Flutter-based mobile app for controlling OBS via WebSocket from Android/iOS.
- [OBS Command](https://github.com/grigio/obs-cmd) - Command-line interface for controlling OBS Studio via obs-websocket v5.
- [OBS-Web](https://github.com/Niek/obs-web) - Browser-based remote control panel with touch-friendly control from mobile devices.
- [OSC for OBS](https://github.com/jshea2/OSC-for-OBS) - Open Sound Control protocol integration for hardware controller support.

### WebSocket Libraries

- [obs-websocket-dotnet](https://github.com/BarRaider/obs-websocket-dotnet) - C# library for obs-websocket integration.
- [obs-websocket-js](https://github.com/obs-websocket-community-projects/obs-websocket-js) - Official JavaScript/Node.js library for obs-websocket.
- [obs-websocket-py](https://github.com/Elektordi/obs-websocket-py) - Python library for obs-websocket v4 protocol.
- [obsws-python](https://github.com/aatikturk/obsws-python) - Modern Python SDK for obs-websocket v5.

### Utilities

- [NOALBS](https://github.com/NOALBS/nginx-obs-automatic-low-bitrate-switching) - Automatically switch scenes based on stream bitrate to handle connection issues.
- [NohBoard](https://github.com/ThoNohT/NohBoard) - Standalone keyboard visualization tool as an alternative to Input Overlay plugin.
- [TikTok Stream Key Generator](https://github.com/Loukious/TikTokStreamKeyGenerator) - Direct TikTok stream key generation for OBS.

## Themes & Distributions

- [Catppuccin](https://github.com/catppuccin/obs) - Pastel theme in Latte, Frappé, Macchiato, and Mocha variants from the Catppuccin palette.
- [Prism Live Studio](https://github.com/naver/prism-live-studio) - OBS fork adding beauty effects, built-in multistreaming, and a simplified interface.

## Contributing

[Contributions welcome!](contributing.md)

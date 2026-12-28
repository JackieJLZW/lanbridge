# Changelog

All notable public releases of **LanBridge** (`lanbridge.cc` / `兰桥远控` `lanbridge.com.cn`) are documented in this file.

---

## [4.6.4] (Build 190) — 2026-12-28

### Added & Improved
- **Weak-Network Recovery & macOS Keyframe Resilience:** Improved WebRTC weak-network recovery with damped H.264 bitrate ramp-back and macOS host VideoToolbox keyframe resilience under packet loss.
- **Manual Switch-to-Relay Prompt Under Extreme UDP Loss:** Added an optional one-click Switch-to-Relay prompt during sustained extreme UDP packet loss, paired with refined relay bitrate guardrails.
- **Web Multi-Device Tab Switching Fix:** Fixed an issue where multi-device tabs in the web controller could require multiple clicks to switch during periodic state updates.

---

## [4.6.0 – 4.6.3] (Builds 186–189) — 2026-12-26 – 2026-12-27

### Added & Fixed
- **Unified Web Workbench & Connection Triage:** Merged the web remote workbench for smoother multi-device navigation and added guided LanMate connection triage cards.
- **Cross-Platform Input, Display & Mobile Web Fixes:** Restored macOS host remote click edge cases, fixed mobile web touch fullscreen layout, improved zero-path Windows display recovery, and clarified headless virtual-display prompts.

---

## [4.5.4] (Build 184) — 2026-12-24

### Improved & Fixed
- **Remote Smoothness & Input Responsiveness:** Fixed remote-control stutter and input lag in certain scenarios across desktop and web controllers.
- **Web Session & Saved Passcode Persistence:** Improved web login session persistence and saved device passcode handling, alongside general stability fixes.

---

## [4.5.3] (Build 183) — 2026-12-23

### Improved & Fixed
- **Streaming Stability & Audio Continuity:** Stabilized macOS and Windows `4:4:4 True Color` and idle throttling, improved LAN/Internet audio continuity, and hardened mobile/desktop web fullscreen and Safari zoom behavior.

---

## [4.5.2] (Build 182) — 2026-12-18

### Improved & Fixed
- **Static-Desktop Idle Efficiency:** Dramatically reduced idle bandwidth and CPU usage when controlling static desktops across Windows and macOS.
- **Anti-Bufferbloat & Keyframe-Storm Resilience:** Strengthened WebRTC transport stability under competing high-throughput background downloads.
- **Windows Remote-Preview Auto-Fit & True Color UI:** Fixed Windows remote-preview auto-fit across window resize, toolbar collapse, and multi-DPI display changes, and refreshed the desktop and web `4:4:4 True Color` toolbar button.

---

## [4.5.0 – 4.5.1] (Builds 180–181) — 2026-12-18

### Added & Improved
- **Lossless `4:4:4 True Color` & Public `1080p 60 FPS`:** Added static lossless `4:4:4 True Color` sharpening for razor-sharp code and UI text (Free includes a 3-minute preview per session; VIP unlocks always-on `4:4:4`), alongside public `1080p 60 FPS` streaming (with public `4K 30 FPS`) across both desktop and web controllers.
- **Wireless Extended Display for Windows Hosts:** Turn an iPad or browser tab into a wireless second monitor for a Windows host with zero capture card or tablet app install (Free: LAN `1080p` 15-minute right-side extension; VIP: LAN/public `4K 30` / `1080p 60` unlimited with 4-edge position memory and safe layout restore).
- **1→5 Zero-Install E2EE Spectator Links & Single-Window Privacy Isolation:** Share one encrypted host stream with up to 5 browser viewers without sign-in (`#k=` fragment key stays client-side), and isolate sharing/control to a single target application window so private chats and desktop notifications stay off-screen.
- **Headless Cross-Machine P2P File Transfer Tiering & Gamepad Mapping:** Clarified headless file transfer tiers (Free: up to `100 MB` per file via relay; VIP: unthrottled LAN/P2P transfers with SHA-256 chunk verification, auto-resume, and `>1 GiB` browser streaming writes), added customizable transparent touch gamepads & Bluetooth controller mapping, expanded Watchman alerts to 5-channel image Webhooks, and boosted macOS host streaming smoothness (`v4.5.1`).

---

## [4.2.10] (Build 178) — 2026-12-14

### Improved & Fixed
- **Web 4K HEVC Packet-Reordering Smoothness:** Significantly improved web 4K HEVC playback smoothness under public-network packet reordering.
- **macOS Fullscreen Spaces & Windows VM Black-Screen Fixes:** Fixed remote black screens on macOS fullscreen Spaces as well as Windows VMs and hosts without hardware video encoders.
- **macOS Upfront Permission & Accessibility Guidance:** Added clear first-run macOS permission guidance and Accessibility prompts, along with general stability fixes.

---

## [4.2.9] (Build 177) — 2026-12-13

### Improved & Fixed
- **4K Clarity & Input Responsiveness:** Further improved 4K remote image clarity and mouse/keyboard input responsiveness.
- **Web HD, Fullscreen, Folder Transfer & Installer Reliability:** Enhanced web high-definition streaming stability, true fullscreen experience, folder transfer reliability, and Windows installer compatibility, along with general stability fixes.

---

## [4.2.8] (Build 176) — 2026-12-12

### Fixed & Improved
- **4K Direct-Connection Black Screen Fix:** Fixed 4K direct-connection black screens on public sessions.
- **Constrained-Uplink Streaming Optimization:** Improved remote streaming smoothness and adaptive quality on constrained uplinks, along with general stability fixes.

---

## [4.2.7] (Build 175) — 2026-12-12

### Added & Improved
- **VIP 4K Internet Clarity:** Added a VIP 4K quality option (up to `3840px` at `30 FPS` on desktop and web controllers when host display supports it; LAN `1080p` supports `45 / 60 FPS`).
- **Direct 2K HD Watchman Peek:** Upgraded zero-connection Watchman Peek to open high-definition views directly, alongside remote clarity, streaming smoothness, and web control responsiveness improvements.

---

## [4.2.5 – 4.2.6] (Builds 173–174) — 2026-12-11

### Improved
- **Connection & Control Polish:** Optimized remote connection speed, streaming smoothness, clipboard/settings workflows, and web/cross-platform privacy screen, picture-in-picture, and floating control experience.

---

## [4.2.4] (Build 172) — 2026-12-09

### Added & Improved
- **Unified Notification Email System:** Improved the notification email mechanism with unified account settings to bind, verify, and manage a notification email address for billing receipts, Watchman alerts, and support message notifications.
- **UI Refinements & Stability Fixes:** Refined cross-platform workspace/remote UI interactions and fixed known stability issues.

---

## [4.2.3] (Build 171) — 2026-12-08

### Fixed & Improved
- **Windows BlazorWebView Teardown Crash Fix:** Fixed crashes on Windows when disconnecting remote sessions or closing secondary windows during WebView teardown.
- **Windows Desktop WebView Performance & Responsiveness:** Significantly accelerated Windows desktop WebView loading and UI responsiveness via in-process static asset caching, coalesced layout synchronization, parallel environment startup, and hardened focus/dialog boundaries.

---

## [4.2.2] (Build 170) — 2026-12-08

### Fixed & Improved
- **Windows WeChat IME (WeType) & Remote Toolbar:** Fixed Windows desktop input issues with WeChat IME (WeType) and blank black remote toolbars.
- **macOS Release Boss Key, Stealth PiP & Safari Input:** Fixed the macOS Release global Boss Key AOT initialization failure, Stealth PiP slider alignment, and Safari nested remote text input.
- **Fullscreen Controls & Floating Dock:** Stabilized the web fullscreen floating dock layout and upgraded desktop fullscreen controls to edge-collapsing, four-edge draggable handles that avoid covering remote screen corners and title bars.

---

## [4.2.1] (Build 169) — 2026-12-08

### Fixed & Improved
- **Congested-Network WebRTC Smoothing:** Improved remote streaming smoothness under congested links and competing downloads by smoothing PLI recovery and eliminating duplicate macOS keyframes.
- **Mobile Web IME & UI Polish:** Fixed mobile web system IME triggering password autofill prompts, excessive top spacing on the disconnected Connect page, and unwanted hover tooltips over the remote screen; unified the login language picker and shared Porcelain & Ink Watchman styles across desktop and web.

---

## [4.2.0] (Build 168) — 2026-12-05

### Added
- **AFK Watchman & Local Read-Only OCR Alerts:** Monitor Windows and macOS hosts for process exits, screen freezes, and on-device read-only OCR keywords (zero cloud AI token cost) with in-app and email alerts. Permanent Free accounts include 1 process-exit alert rule plus 540p eco watch and custom quick-tap controls; VIP unlocks up to 8 process rules, freeze detection, local OCR keyword scanning, and email alerts.
- **Zero-Connection Peek & 2×2 Watch Wall (VIP):** Glance at up to 4 online Windows or macOS hosts on a single 2×2 Watch Wall without taking a remote-control session slot, with one-click zero-connection Peek and a 960px HD lightbox.
- **Stealth PiP & One-Click Unattended Mode (VIP):** Switch remote windows into a translucent always-on-top mini window with Boss Key hide/restore, and combine persistent privacy black screen with input lock and Windows 1080p virtual display for unattended hosts.
- **Post-Update What's New Cards:** Added visual release highlight cards after client upgrades.

### Fixed
- **Windows Chinese IME Composition:** Fixed remote Chinese IME candidate selection interruptions on Windows hosts.
- **Non-H.264 Host Black Screens & Stability:** Fixed blank remote screens on hosts without hardware H.264 encoders and improved overall connection stability.

---

## [4.1.0] (Build 167) — 2026-12-02

### Added & Improved
- **Cross-Platform Remote-Control Network QoS & Anti-Bufferbloat Recovery:** Added OS/Wi-Fi WMM/DSCP traffic prioritization and loss-guarded WebRTC bandwidth recovery across Windows and macOS, keeping remote sessions smooth and low-latency even while background uploads or downloads saturate the link.
- **One-Time 3-Day VIP Trial & Automatic Live 2K Upgrade:** Eligible free accounts automatically unlock a one-time 3-day VIP trial and seamlessly step up to live 2K resolution once a public high-DPI session stabilizes (across both native desktop and web clients).

---

## [4.0.6] (Build 166) — 2026-12-01

### Added & Improved
- **Monthly Rolling LanMate AI Quotas:** Upgraded official LanMate model allowances from weekly to rolling monthly cycles—**480K input / 24K output tokens per month** on the permanent Free tier and **4.8M input / 240K output tokens per month** on VIP (smoothly migrated from existing weekly allowances).
- **macOS LanMate Local Capability Parity:** Added a non-sandboxed standard-user command and process inspection/close bridge on macOS matching Windows diagnostic parity while preserving strict user click-approval boundaries.
- **Hardened macOS H.264 Screen-Capture Pipeline:** Upgraded the macOS host hardware video encoding pipeline to prevent frame stalls and stutter under heavy CPU/GPU or emulator workloads.

---

## [4.0.5] (Build 165) — 2026-11-30

### Added & Fixed
- **Unified Interactive Capture Remote Screen Editor:** Upgraded Capture Remote Screen across Windows, macOS, and web browsers—defaults to full-screen selection with custom crop, rectangle, arrow, pen, text, mosaic redaction, undo/redo, one-step clipboard copy, and PNG export.
- **Mobile Web Touch & Fullscreen Polish:** Enhanced mobile touch editing with a fullscreen orientation-lock reminder.
- **macOS ScreenCaptureKit Stability Fix:** Resolved ScreenCaptureKit timeout zombie streams and retry storms that could cause intermittent blank screens on macOS hosts.

---

## [4.0.2] (Build 162) — 2026-11-28

### Added & Improved
- **LanMate Browser Automation (`0.15.0`):** Upgraded structured page interaction (paired with Chrome/Edge extension `0.15.0` / compatible `0.14.15+`) for higher reliability on rich-text editors, complex multi-step web forms, and tab reuse.
- **Administrator Elevation Support:** Added macOS administrator elevation support for approved privileged troubleshooting tasks and refined Windows elevation prompts and session boundaries.
- **Web Remote Virtual Trackpad & Fullscreen:** Adapted virtual trackpad geometry and cursor behavior across fullscreen, browser zoom levels, and mobile orientation changes.
- **Mobile Web Keepalive Stability:** Improved background audio/session keepalive handling when switching briefly away on mobile browsers.
- **Visual Refresh:** Updated the sketch-style LanMate (`小兰`) assistant mark across desktop and web workspaces.

---

## [4.0.1] (Build 161) — 2026-11-27

### Fixed
- **macOS Nested Text Forwarding:** Fixed remote text input forwarding edge cases on macOS hosts.
- **Touch Shortcuts Mutex:** Prevented conflicting modifier states when toggling mobile web touch shortcut bars.
- **Windows Installer Lineage Guard:** Hardened process lineage checks against recycled Windows PIDs during upgrades.

---

## [4.0.0] (Build 160) — 2026-11-22

### Highlights
- **4.0 Desktop & Web Workspace Redesign:** Unified device search, quick reconnection from session history, and streamlined remote toolbar for screenshots, clipboard/file paste, and display quality controls.
- **Mobile Browser Touch & Trackpad Modes:** Switch seamlessly between direct touch-to-click and precision virtual trackpad control from phone and tablet browsers, plus Safari Picture-in-Picture support.
- **Dedicated WebRTC File Channel (`webrtc-file-v1`):** Up to 1 GiB single-file transfers in the web file manager with progress cancellation and manual resume upon reconnecting to the same host.
- **Offer Help (`我来帮你`) Referral Flow:** Create short-lived remote assistance invitations from desktop or web; earn one calendar month of VIP the first time you connect to and view a newly invited user's screen.

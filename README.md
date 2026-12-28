# LanBridge — Cross-Platform Remote Desktop, Browser Controller & Approval-Gated AI Troubleshooting

[![Website](https://img.shields.io/badge/Website-lanbridge.cc-6d28d9)](https://lanbridge.cc/)
[![Chinese Edition](https://img.shields.io/badge/%E4%B8%AD%E6%96%87%E5%AE%98%E7%BD%91-%E5%85%B0%E6%A1%A5%E8%BF%9C%E6%8E%A7%20lanbridge.com.cn-4f46e5)](https://lanbridge.com.cn/)
[![Latest Release](https://img.shields.io/badge/Release-v4.6.4%20(Build%20190)-1e293b)](https://github.com/JackieJLZW/lanbridge/releases/latest)
[![Host OS](https://img.shields.io/badge/Host%20OS-Windows%2010%2B%20x64%20%7C%20macOS%2014%2B%20Apple%20Silicon-0f766e)](https://lanbridge.cc/)
[![Controller](https://img.shields.io/badge/Controller-Desktop%20App%20%7C%20Web%20Browser-2563eb)](https://lanbridge.cc/international/production/browser-remote-desktop.html)

**[English](./README.md) | [简体中文（兰桥远控）](./README-zh.md)**

**LanBridge** is a cross-platform remote desktop, file transfer, and approval-gated AI computer-troubleshooting tool for **Windows 10+ (x64)** and **macOS 14+ (Apple silicon / ARM64)**. Install LanBridge on the computer you want to control, then connect from another computer, tablet, or phone using a native desktop app or any modern web browser.

> **Note:** This is the official public documentation, release notes, security & permission reference, and issue-tracking repository for **LanBridge** by **Hangzhou Jianlan Zhiwei Technology Co., Ltd.** Report connection bugs, display/input edge cases, or feature requests in [Issues](https://github.com/JackieJLZW/lanbridge/issues).

---

## Why LanBridge?

- **`v4.6.4` Weak-Network Resilience, `4:4:4 True Color`, Wireless Extended Display & E2EE Spectator Links (`2026-12-28`):**
  - **Weak-Network & Web Workbench Upgrades (`v4.6.0–v4.6.4`):** Improves weak-network recovery and macOS host keyframe resilience under packet loss, adds an optional one-click Switch-to-Relay prompt during sustained extreme UDP packet loss, refines relay bitrate guardrails, fixes web multi-device tab single-click switching, and improves mobile web touch fullscreen & Windows display recovery.
  - **Lossless `4:4:4 True Color` & Public `1080p 60 FPS`:** Crisp subpixel RGB text sharpening (Free: 3 min/session preview; VIP: unlimited) alongside public `4K (30 FPS)` and `1080p 60 FPS` across desktop and web controllers.
  - **iPad / Browser Wireless Extended Display (Windows Hosts):** Turn a tablet or browser into a wireless second Windows screen without a capture card (Free: LAN `1080p` 15 min right-side; VIP: LAN/public unlimited with 4-edge memory).
  - **1→5 Zero-Install E2EE Spectator Links & Single-Window Isolation:** Stream once from the host to up to 5 browser viewers with client-side `#k=` keys, or isolate a single target app window so notifications and desktop apps stay hidden (Free: `2/mo` spectator & `3/mo` single-window previews; VIP: unlimited).
- **AFK Watchman, 2×2 Watch Wall & Multi-Channel Image Alerts:** Keep an eye on long builds, unattended boxes, or home workstations without burning cloud AI tokens or remote session slots. Free accounts include **1 process-exit alert rule** plus **540p eco watch & 2 touch gamepad presets**; VIP unlocks the full **Unattended & Watchman suite**—monitoring up to **8 processes**, screen-freeze detection, **on-device read-only OCR keyword alerts (zero AI token cost)**, email + **5-channel image Webhooks**, a **zero-connection 2×2 Watch Wall** (up to 4 online PCs/Macs with direct **2K HD Zero-Connect Peek**), **Stealth PiP** translucent mini-window with `Alt+H` Boss Key hide/restore, and one-click Unattended privacy blackout.
- **Control From Any Browser Tab (Zero Controller Install):** Once LanBridge is installed and signed in on your host Windows PC or Apple silicon Mac, open `https://lanbridge.cc/app/` from another laptop, iPad, or phone to view the screen, control mouse/keyboard, switch between direct touch and virtual trackpad modes (plus transparent touch gamepads & Bluetooth controller mapping), or pop the remote screen into **view-only Safari Picture-in-Picture** (VIP).
- **Native WebRTC P2P + Automatic Relay Fallback + Network QoS:** Establishes low-latency end-to-end encrypted P2P sessions directly when possible (with symmetric-NAT port prediction and automatic direct recovery after jitter) and falls back automatically to encrypted relays behind strict firewalls—no port forwarding, Tailscale setup, or self-hosted relay servers required. Cross-platform WMM/DSCP QoS prioritization and anti-bufferbloat recovery keep sessions responsive under load.
- **Transparent Free Tier — Zero "Commercial Use Suspected" Cutoffs:** Use LanBridge for free without pop-up ads or 5-minute session lockouts when helping family or checking your home workstation:
  - Up to **1080p (1920px wide) at 30 FPS** over the internet (**4K at 30 FPS** over LAN between native desktop apps)
  - Dedicated headless **file transfer** (Free: up to **100 MB** per file, no resume, `1 MB/s` relay; VIP unlocks unthrottled LAN/P2P transfers with SHA-256 chunk verification, auto-resume & `>1 GiB` browser streaming) & clipboard sync
  - Real-time **remote system audio**, **watermarked privacy screen**, **1 process-exit alert + 540p eco watch**, built-in previews of `4:4:4 True Color` (3 min/session), Windows wireless extended display (LAN 15 min), E2EE spectator (`2/mo`), and single-window isolation (`3/mo`), 1 active controlled device at a time, and a rolling monthly **LanMate AI** starter allowance (`480K` input / `24K` output tokens per month)
- **Approval-Gated AI Fix-It Helper (`LanMate`):** Remote access is only half the battle when an app crashes on launch, a Windows/macOS update stalls, or a disk fills up. LanMate inspects logs, processes, and storage **read-only first** (with macOS standard-user command & process inspection parity with Windows), explains its findings in plain language, and requires **explicit user approval** before running commands or changing settings—you can pause, stop, or take over manually at any moment.
- **Windows Pre-Login Service & LAN Wake-on-LAN Relay:** Connect at the Windows sign-in screen after a reboot when the LanBridge system service and a persistent verification code are enabled. Wake a sleeping Wake-on-LAN host remotely via another online LanBridge device on the same local network signed in to your account.
- **VIP Power Features (`$7.90/mo` or `$79/yr` tax-inclusive launch price):** Control **2 devices simultaneously**, stream **Public 4K (30 FPS) and 1080p 60 FPS** across desktop and web, unlock always-on lossless **`4:4:4 True Color`**, unlimited **Windows wireless extended display**, unlimited **5-viewer E2EE spectator links** & **single-window isolation**, **unthrottled LAN/P2P file transfer (`>1 GiB` streaming + SHA-256 auto-resume)**, unlimited custom touch gamepads + Bluetooth controller mapping, the full **4-host 2×2 Watch Wall + direct 2K HD Peek + local OCR + 5-channel image Webhooks + Stealth PiP + Unattended blackout**, **view-only Safari Picture-in-Picture**, local task recording, an on-demand **1080p headless Windows virtual display** when no physical monitor is plugged in, and `4.8M` input / `200K` output monthly AI tokens.

---

## Downloads & Public Entry Points (`v4.6.4` · Build `190`)

| Edition / Component | Supported Environment | Official Link |
| --- | --- | --- |
| **International Website & Downloads** | Windows 10+ (x64) & macOS 14+ (Apple silicon `arm64`) | [https://lanbridge.cc/](https://lanbridge.cc/) |
| **Browser Remote Desktop Guide** | Chrome, Safari, Edge, Firefox (Desktop / Tablet / Mobile) | [Browser Remote Desktop](https://lanbridge.cc/international/production/browser-remote-desktop.html) |
| **Web Workspace & Controller** | Browser controller (`controller-only`) | [https://lanbridge.cc/app/](https://lanbridge.cc/app/) |
| **LanMate Support Browser Extension** | Optional Chromium bridge (`v0.15.0` / `0.14.15+`) for desktop web tasks | [Chrome Web Store](https://chromewebstore.google.com/detail/lanmate-support/nlfilddfaafkgfgjgpamojhmmclbcjfb) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/lanmate-support/ppobgmdfdagnkmfoiinbeanmibfiellb) |
| **Mainland China Edition (`兰桥远控`)** | Simplified Chinese edition & domestic relay pool | [https://lanbridge.com.cn/](https://lanbridge.com.cn/) |

> **Important Scope & Platform Boundaries:**
> 1. **Host installation required:** The computer *being controlled* must run **Windows 10+ (x64)** or **macOS 14+ (Apple silicon)** with the LanBridge desktop client installed, signed in, and online.
> 2. **Browsers are controllers only:** Due to browser OS sandboxing, web browsers can control prepared Windows/Mac hosts, but a browser tab itself cannot be remotely controlled.
> 3. **Linux & Intel Mac hosts:** Not currently supported as controlled hosts.

---

## How LanBridge Compares

| Capability | LanBridge (`v4.6.4`) | TeamViewer / AnyDesk (Free) | Chrome Remote Desktop | Self-Hosted RustDesk |
| --- | --- | --- | --- | --- |
| **Windows 10+ x64 & Apple Silicon Mac Hosts** | Yes | Yes | Yes | Yes |
| **Control From Any Browser Without Installing a Client** | Yes (Desktop & Mobile + VIP Safari PiP) | Paid tiers / limited web client | Yes (Google account bound) | Community web preview / native preferred |
| **Zero False "Commercial Use" Session Cutoffs** | Yes (Explicit Free vs. VIP limits) | Frequent automated lockouts | Yes | Yes |
| **Zero VPS / Port-Forwarding Setup** | Yes (WebRTC P2P + managed relay) | Yes | Yes | Public relays vary; private server needs Docker/VPS |
| **2×2 Watch Wall & Local Read-Only OCR Alerts** | Yes (Free 1 process rule; VIP 4-PC Wall + local OCR) | No | No | No |
| **Built-In Approval-Gated AI Troubleshooting** | Yes (`LanMate` read-only first + explicit approval) | No | No | No |
| **Headless Windows Virtual Display (No Dummy Plug)** | Yes (VIP 1080p virtual display) | Enterprise / higher tiers | Partial | Supported |
| **Pricing** | **Free tier**; VIP `$7.90/mo` or `$79/yr` | High annual business plans | Free | Free / self-hosted VPS cost |

---

## Documentation & Policies

- [Setup, Headless Display & Permissions Guide](./docs/browser-remote-control-guide.md)
- [Security & Permission Architecture](./SECURITY.md)
- [Release Changelog](./CHANGELOG.md)
- [International FAQ](https://lanbridge.cc/international/production/faq.html) · [Pricing](https://lanbridge.cc/international/production/pricing.html) · [Privacy Policy](https://lanbridge.cc/international/production/privacy.html) · [Terms](https://lanbridge.cc/international/production/terms.html) · [Refund Policy](https://lanbridge.cc/international/production/refund.html)

## Support & Feedback

- **Bug Reports & Feature Requests:** [Open a GitHub Issue](https://github.com/JackieJLZW/lanbridge/issues)
- **Email Support:** `support@lanbridge.cc` (International) · `support@lanbridge.com.cn` (Mainland China)

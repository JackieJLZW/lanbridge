# LanBridge — Cross-Platform Remote Desktop, Browser Controller & Approval-Gated AI Troubleshooting

[![Website](https://img.shields.io/badge/Website-lanbridge.cc-6d28d9)](https://lanbridge.cc/)
[![Chinese Edition](https://img.shields.io/badge/%E4%B8%AD%E6%96%87%E5%AE%98%E7%BD%91-%E5%85%B0%E6%A1%A5%E8%BF%9C%E6%8E%A7%20lanbridge.com.cn-4f46e5)](https://lanbridge.com.cn/)
[![Latest Release](https://img.shields.io/badge/Release-v4.2.10%20(Build%20178)-1e293b)](https://github.com/JackieJLZW/lanbridge/releases/latest)
[![Host OS](https://img.shields.io/badge/Host%20OS-Windows%2010%2B%20x64%20%7C%20macOS%2014%2B%20Apple%20Silicon-0f766e)](https://lanbridge.cc/)
[![Controller](https://img.shields.io/badge/Controller-Desktop%20App%20%7C%20Web%20Browser-2563eb)](https://lanbridge.cc/international/production/browser-remote-desktop.html)

**[English](./README.md) | [简体中文（兰桥远控）](./README-zh.md)**

**LanBridge** is a cross-platform remote desktop, file transfer, and approval-gated AI computer-troubleshooting tool for **Windows 10+ (x64)** and **macOS 14+ (Apple silicon / ARM64)**. Install LanBridge on the computer you want to control, then connect from another computer, tablet, or phone using a native desktop app or any modern web browser.

> **Note:** This is the official public documentation, release notes, security & permission reference, and issue-tracking repository for **LanBridge** by **Hangzhou Jianlan Zhiwei Technology Co., Ltd.** Report connection bugs, display/input edge cases, or feature requests in [Issues](https://github.com/JackieJLZW/lanbridge/issues).

---

## Why LanBridge?

- **AFK Watchman, 2×2 Watch Wall & Unified Notification Email (`v4.2.x`):** Keep an eye on long builds, unattended boxes, or home workstations without burning cloud AI tokens or remote session slots. Free accounts include **1 process-exit alert rule** plus **540p eco watch & quick-tap controls**; VIP unlocks the full **Unattended & Watchman suite**—monitoring up to **8 processes**, screen-freeze detection, **on-device read-only OCR keyword alerts (zero AI token cost)**, unified account notification email settings for billing, alerts, and support messages (`v4.2.4`), a **zero-connection 2×2 Watch Wall** (up to 4 online PCs/Macs with direct **2K HD Zero-Connect Peek**), **Stealth PiP** translucent mini-window with Boss Key hide/restore, and one-click Unattended privacy blackout.
- **Control From Any Browser Tab (Zero Controller Install):** Once LanBridge is installed and signed in on your host Windows PC or Apple silicon Mac, open `https://lanbridge.cc/app/` from another laptop, iPad, or phone to view the screen, control mouse/keyboard, switch between direct touch and virtual trackpad modes on mobile, or pop the remote screen into **view-only Safari Picture-in-Picture** (VIP).
- **Native WebRTC P2P + Automatic Relay Fallback + Network QoS (`v4.1.0`):** Establishes low-latency end-to-end encrypted P2P sessions directly when possible and falls back automatically to encrypted relays behind strict NATs or firewalls—no port forwarding, Tailscale setup, or self-hosted relay servers required. Cross-platform WMM/DSCP QoS prioritization and loss-guarded anti-bufferbloat bandwidth recovery keep remote control responsive even when background transfers saturate your connection.
- **Transparent Free Tier + One-Time 3-Day VIP Trial — Zero "Commercial Use Suspected" Cutoffs:** Use LanBridge for free without pop-up ads or 5-minute session lockouts when helping family or checking your home workstation (eligible free accounts also unlock a one-time 3-day VIP trial with automatic live 2K step-up on high-DPI displays):
  - Up to **1080p (1920px wide) at 30 FPS** over the internet (**4K at 30 FPS** over LAN between native desktop apps)
  - Dedicated WebRTC/relay **file transfer** (up to **1 GiB** per file from the web file manager, with manual resume on reconnect) & clipboard sync
  - Real-time **remote system audio**, **watermarked privacy screen**, **1 process-exit alert + 540p eco watch**, 1 active controlled device at a time, and a rolling monthly **LanMate AI** starter allowance (`480K` input / `24K` output tokens per month)
- **Approval-Gated AI Fix-It Helper (`LanMate`):** Remote access is only half the battle when an app crashes on launch, a Windows/macOS update stalls, or a disk fills up. LanMate inspects logs, processes, and storage **read-only first** (with macOS standard-user command & process inspection parity with Windows), explains its findings in plain language, and requires **explicit user approval** before running commands or changing settings—you can pause, stop, or take over manually at any moment.
- **Windows Pre-Login Service & LAN Wake-on-LAN Relay:** Connect at the Windows sign-in screen after a reboot when the LanBridge system service and a persistent verification code are enabled. Wake a sleeping Wake-on-LAN host remotely via another online LanBridge device on the same local network signed in to your account.
- **Unified Interactive Remote Screenshot Editor & Cross-Platform 4K Stability (`v4.0.5–v4.2.10`):** Capture Remote Screen across Windows, macOS, and web browsers with full-screen default selection, custom crop, rectangles, arrows, pen, text, mosaic redaction, undo/redo, one-step clipboard copy, and PNG export—paired with hardened macOS H.264/HEVC capture, congested-network WebRTC smoothing, Windows Chinese & WeChat IME (WeType) input fixes, edge-collapsing four-edge fullscreen handles, `v4.2.4` unified notification email settings, `v4.2.7–v4.2.9` VIP **4K** internet clarity & direct **2K HD Peek**, and `v4.2.10` web 4K HEVC packet-reordering smoothness, macOS fullscreen Space & Windows VM/software-encoder black-screen fixes, and macOS upfront permission/Accessibility guidance.
- **VIP Power Features (`$7.90/mo` or `$79/yr` tax-inclusive launch price):** Control **2 devices simultaneously**, stream up to **4K (3840px at 30 FPS)** over the internet on desktop and web (when host display supports it) and **1080p at 45/60 FPS** over LAN, unlock the full **4-host 2×2 Watch Wall + direct 2K HD Peek + local OCR + Stealth PiP + Unattended blackout**, **view-only Safari Picture-in-Picture**, local task recording, an on-demand **1080p headless Windows virtual display** when no physical monitor is plugged in, and `4.8M` input / `240K` output monthly AI tokens.

---

## Downloads & Public Entry Points (`v4.2.10` · Build `178`)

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

| Capability | LanBridge (`v4.2.10`) | TeamViewer / AnyDesk (Free) | Chrome Remote Desktop | Self-Hosted RustDesk |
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

# Browser Remote Control, Headless Display & Permissions Guide

This guide covers setting up a **Windows 10+ (x64)** or **macOS 14+ (Apple silicon)** host for browser-based remote desktop control, headless Windows setups, and system permissions.

---

## 1. Quick Start: Controlling Your PC or Mac From a Browser

1. **Prepare the Host Computer (Required Once):**
   - Download and install the LanBridge desktop app on the Windows 10+ (x64) PC or macOS 14+ (Apple silicon) Mac you want to control:
     - Global / English: [https://lanbridge.cc/](https://lanbridge.cc/)
     - Mainland China (`兰桥远控`): [https://lanbridge.com.cn/](https://lanbridge.com.cn/)
   - Sign in and keep the desktop client running online.
2. **Connect From Any Modern Browser:**
   - On another laptop, tablet, or phone, open [https://lanbridge.cc/app/](https://lanbridge.cc/app/) (or [https://lanbridge.com.cn/app/](https://lanbridge.com.cn/app/)).
   - Select your online computer or enter its Device ID, then complete connection verification using your verification code or interactive approval on the host.
3. **Mobile Touch vs. Virtual Trackpad:**
   - On phone and tablet browsers, use the remote toolbar to toggle between **Direct Touch** (tap directly where you want to click) and **Virtual Trackpad** (precision cursor dragging, right-click, and fullscreen/zoom adaptation).
   - On iOS/iPadOS Safari, enable **Picture-in-Picture** to keep an eye on long-running builds, downloads, or repairs while switching apps.

---

## 2. macOS Host Permissions (`macOS 14+` Apple Silicon)

macOS enforces strict TCC (Transparency, Consent, and Control) privacy gates for remote desktop hosts:

- **Screen & System Audio Recording:** Required to capture the Mac's display and optional system audio stream (`System Settings > Privacy & Security > Screen & System Audio Recording`).
- **Accessibility:** Required if you want remote mouse clicks and keyboard input forwarded to macOS (`System Settings > Privacy & Security > Accessibility`).
- **On-Demand Folder Access / File Provider:** When browsing Mac folders from the web file manager, macOS displays a native folder picker on the host to scope directory access explicitly.

---

## 3. Windows Pre-Login Access & Headless Virtual Display

- **Connecting at the Windows Sign-In Screen After Reboot:**
  - Enable the **LanBridge System Service** in Windows client settings and configure a **persistent verification code**.
  - After a restart, LanBridge exposes only the Windows sign-in screen and unlock input until an OS user session signs in.
- **Headless Windows (`1080p` Virtual Display — VIP):**
  - Mini PCs and home servers running without a physical HDMI/DisplayPort monitor often drop GPU desktop rendering or lock to low fallback resolutions.
  - With the optional virtual display driver pre-installed, VIP accounts can enable an on-demand `1080p` virtual display during remote sessions without buying an HDMI dummy plug. When the last virtual-display session disconnects, LanBridge cleans up the temporary virtual output automatically.
- **Wake-on-LAN (`WoL`):**
  - Ensure Wake-on-LAN is enabled in your PC's BIOS/UEFI and NIC properties.
  - To wake a sleeping host across networks, keep at least one other online LanBridge device signed into the same account on the host's local network to relay the magic packet.

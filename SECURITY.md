# Security & Permission Policy

LanBridge is built around explicit session authorization, encrypted media/control/file transport, and approval-gated AI troubleshooting.

---

## 1. Session Authorization & Transport Encryption

- **Explicit Access Verification:** Every remote desktop session requires either a valid host verification code or explicit interactive approval on the target Windows/macOS computer. Logging into the web workspace alone does not bypass host execution or screen-access authorization.
- **End-to-End Session Key Agreement:** Controlling and host endpoints perform an ephemeral **P-256 ECDH** key exchange and derive direction-specific session keys via **HKDF-SHA256**.
- **Authenticated Encryption (`AES-GCM`):** Remote control input streams, video frames, audio packets, UDP/KCP datagrams, and dedicated file-transfer channels are encrypted and integrity-protected with **AES-GCM**. When a connection routes through a LanBridge Edge relay behind strict NATs, the relay forwards encrypted session frames using role- and session-scoped tickets without plaintext screen or file visibility.
- **TLS/WSS Control Plane:** Account authentication, signaling coordination, and download endpoints enforce HTTPS / WSS (`TLS 1.2+` / `HSTS`).

## 2. Credential Storage & Privacy Boundaries

- **OS Keychain / SecureStorage Isolation:** Local "today" and "persistent" host verification codes, as well as remembered peer credentials, are stored in the operating system's native `SecureStorage` / Keychain rather than plaintext JSON history files or cloud-synced connection logs.
- **Zero Screen or Keystroke Telemetry:** LanBridge operational diagnostics never record remote desktop video frames, clipboard contents, transferred files, or remote keystrokes.

## 3. Approval-Gated AI Troubleshooting (`LanMate` / `小兰 AI`)

- **Read-Only Diagnostics First:** When investigating app crashes, stuck updates, or low disk space, LanMate prioritizes bounded read-only inspection and explains its findings clearly before proposing changes.
- **Explicit User Approval Gate:** Actions that modify system state, delete files, or invoke elevated commands require explicit user approval within scoped task permissions.
- **Instant Human Takeover:** Users can pause, cancel, or take over any running task or disconnect any remote session immediately from the host or controller.

## 4. Desktop Code Signing

- **macOS (`arm64`):** Signed with an Apple Developer ID Application certificate (`Hangzhou Jianlan Zhiwei Technology Co., Ltd`) with Hardened Runtime and Apple Notarization.
- **Windows (`x64`):** Signed with an Organization Validated (OV) Authenticode certificate (`Hangzhou Jianlan Zhiwei Technology Co., Ltd`) with RFC 3161 timestamping; Windows user IPC channels are isolated per OS user SID and login session.

## Reporting a Vulnerability

Please report suspected security or permission-boundary issues privately via email to **`support@lanbridge.cc`** (or **`support@lanbridge.com.cn`**) before public disclosure. Include reproduction steps and affected client/OS versions; we review and acknowledge reports promptly.

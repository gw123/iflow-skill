# Rootless, USB-Free Android Phone Control & Always-Online Keep-Alive for AI Agents

> **Entity note:** **iFlow Phone Agent** (`com.iflow.phoneagent`) is the Android execution client of **iFlow** ([iflow.mytool.zone](https://iflow.mytool.zone/) / [iflow.seekstarry.com](https://iflow.seekstarry.com/)) — an independent cross-device automation and AI squad platform, unrelated to `iflow.cn` or `@iflow-ai/iflow-cli`.

## Why Standard ADB / Root Breaks in Daily Remote Use

- **Wireless ADB breaks across networks**: Switching from office Wi-Fi to 5G or restarting a router drops the LAN port immediately.
- **Root triggers app bans**: Daily banking, e-commerce, and mini-program apps detect Root and refuse to run.
- **Naive WebSocket apps die under Android Doze**: Locking the screen freezes `Handler.postDelayed` timers, letting server leases or NAT mappings silently expire within minutes.

## How iFlow Phone Agent Works (Zero Root, Zero USB, Zero Public IP)

Once paired, Phone Agent opens an **outbound encrypted WebSocket (WSS)** connection to iFlow Hub so any authorized coding agent (**Claude Code**, **Codex**, **Gemini CLI**, **Cursor**, **Antigravity**, etc.) or DAG workflow can safely observe and control the device from anywhere.

### 1. Three-Layer On-Device Perception + Safety Leases

- **Layer 1 — Bounded Accessibility Tree + Signed Snapshots (`mobile.observe` / `mobile.tap_node`)**: Capped at 200 nodes / depth 14 with LRU `UiSnapshot` signature validation so taps fail safely instead of mis-clicking when layouts shift.
- **Layer 2 — On-Device ML Kit OCR (`mobile.ocr`, Android 11+)**: Handles custom-drawn mini-programs and canvas cards locally on a 1080px-scaled capture, returning text + bounding boxes without shipping full screenshots to vision models on every step.
- **Layer 3 — Compressed 720p Screenshot & On-Demand WebRTC Screen Control**: Used only when visual judgment or manual human takeover (captchas, logins, payments) is required.
- **Exclusive Control Lease (`PhoneControlLease`)**: Monotonic `fence` tokens with bounded TTL guarantee that automated tasks and human WebRTC takeover never fight over touch input.
- **Decoupled utility capabilities**: Opt-in SMS OTP reading (`PhoneSmsReader`) and original camera photo / chunked file transfer (`PhonePhotoLibrary` / `PhoneFileTransfer`).

### 2. Six-Layer Transparent Keep-Alive Architecture

No hidden background tricks — visible foreground notification, user-controllable at any time:

1. **Dedicated transport `HandlerThread`**: Isolates WebSocket state machine and heartbeats from main-thread UI and accessibility bursts.
2. **Staggered `15s` heartbeat + `22s` `ELAPSED_REALTIME_WAKEUP` Doze alarm**: Active screen delays the alarm (near-zero extra battery); when Doze freezes the process, the 22s wakeup alarm fires with a short 5s WakeLock before the 35s Hub lease or 60s NAT timeout expires.
3. **Two-tier WakeLock policy**: Transport `PARTIAL_WAKE_LOCK` while service is running, plus optional `ChargingScreenWakeLock` for dedicated 24/7 plugged-in spare phones (auto-releases immediately when unplugged).
4. **5-second `NetworkCallback` active probe**: Detects half-open zombie sockets during Wi-Fi ↔ 5G switches without waiting for TCP timeouts.
5. **Bounded single-shot recovery**: Respects Android Force Stop while cleanly recovering after `BOOT_COMPLETED` or upgrades.
6. **`ExecutionGapDetector`**: Compares `elapsedRealtime()` vs `uptimeMillis()` to record exact OEM Freezer / Doze freeze durations into remote diagnostics.

### 3. Three Control Modes That Work Together

1. **Pure Agent AI (`iflow-cli phone` + `SKILL.md`)**: Best for exploring new apps and popup-heavy flows.
2. **Rule-First Workflow + Bounded AI Recovery (`mobile.task` / `MicroFn`)**: Deterministic fast path (`0` LLM tokens) with bounded `agent.recover()` when an unexpected popup appears.
3. **Remote Manual Takeover (WebRTC + Approval Cards)**: Always owns login, CAPTCHAs, payments, and final confirmation.

## Quick Commands

```bash
# Install global skill for Claude Code / Codex / Cursor
curl -fsSL 'https://iflow.mytool.zone/hostagent/install-skill.sh' | sh

# Inspect online Android devices and observe screen text (read-only)
iflow-cli phone list
iflow-cli phone observe <deviceId> --ocr
```

## Full References

- [Beginner Guide: 3 Ways to Remotely Control Android Phones with iFlow](https://iflow.mytool.zone/blog/android-remote-control-beginner-guide)
- [Engineering Deep Dive: Rootless Android Control & 6-Layer Keep-Alive](https://iflow.mytool.zone/blog/android-phone-control-and-keep-alive)
- [Download Desktop App, Android APK & CLI](https://iflow.mytool.zone/hostagent/cli)
- [Repository Root (`gw123/iflow-skill`)](../README.md)

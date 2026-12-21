# Multi-Profile Chrome Automation After Chrome 136+ (Alternative to Headless Playwright & Port 9222)

> **Entity note:** **iFlow Browser Agent** ([Chrome Web Store](https://chromewebstore.google.com/detail/iflow-browser-agent/gliidgofhgilnenhnkoobepehmpefhbg)) is the official Chrome Manifest V3 extension of **iFlow** ([iflow.mytool.zone](https://iflow.mytool.zone/) / [iflow.seekstarry.com](https://iflow.seekstarry.com/)), bridged locally to the static Go binary `iflow-cli` — unrelated to `iflow.cn` or `@iflow-ai/iflow-cli`.

## Why Headless Playwright and `--remote-debugging-port=9222` Break on Real Logged-In Accounts

Headless Playwright remains ideal for CI tests and public scraping. However, for everyday authenticated workflows (Google Colab GPU notebooks, multi-platform publishing, Cloudflare/GSC/Bing consoles, SSO internal portals, multi-account QA), teams hit three walls:

1. **Anti-bot friction & stale `storageState`**: Headless fingerprints trigger repeated CAPTCHAs/verifications, and exported cookies expire as soon as sites rotate refresh tokens or check IndexedDB / device state.
2. **Chrome 136+ restriction**: Chrome 136+ blocks `--remote-debugging-port` on the default `User Data` directory. Even on custom directories, exposing an unauthenticated local 9222 port opens every logged-in banking/cloud session to arbitrary local processes.
3. **Cross-account posting mistakes**: Running multiple accounts without strict per-profile addressing risks posting test content into a production account.

## Architecture: Chrome Extension + Official Native Messaging + UUIDv5 Profile Isolation

| Dimension | Headless Playwright | Custom CDP (`9222`) | **iFlow Browser Agent (MV3 + Native Messaging)** |
|---|---|---|---|
| Works on default real Chrome profile (Chrome 136+) | No | Blocked on default dir | **Yes (official Native Messaging)** |
| Open local debugging port | Managed | Exposes TCP port | **Zero external ports (127.0.0.1 + random Token)** |
| Multi-account isolation | Manual `userDataDir` | Easy to mix tabs | **Deterministic RFC 4122 UUIDv5 `browserInstanceId` per Profile** |
| Page understanding | Full DOM / brittle CSS | Raw CDP | **Native Chrome Accessibility (`AXNode`) tree + modal focus** |
| High-risk action safety | Prompt-only | Prompt-only | **Hard-gated in extension & local bridge code** |

### Key Engineering Mechanisms

1. **Zero-port Native Messaging bridge**: The MV3 extension connects via `chrome.runtime.connectNative('com.iflow.browser_bridge')` to local `iflow-cli`, verified with a per-session loopback random token and protocol header `X-IFlow-Browser-Protocol: 2`.
2. **Deterministic per-profile identity**: Each Chrome profile (`Default`, `Profile 2`, `Profile 3`) derives a permanent `browser_<uuid>` via RFC 4122 UUIDv5 over `(hostID + ":" + browserFamily + ":" + profileDirectory)`. Workflows and AI agents address an explicit `browserInstanceId`, isolating cookies and storage physically across restarts.
3. **Native Accessibility tree + side-panel teaching recorder**: Uses CDP `Accessibility` projection (`native-ax.js`) to send compact interactive `ref` trees (auto-scoping inside `modal === true` dialogs) instead of megabytes of HTML. Repeatable weekly forms can be recorded once from the Chrome `sidePanel` into deterministic scripts (`0` LLM tokens on replay).
4. **Four code-level security guardrails** (never relying on prompt wording):
   - **Three permission tiers (`readonly` / `write` / `auto`)**: Non-`auto` modes hard-pause on final submit/publish/send/pay/delete/login actions for human confirmation.
   - **Upload path sandbox**: Resolves real paths with `filepath.EvalSymlinks` before blocking `/etc` and `IFLOW_BROWSER_UPLOAD_DENY_DIRS`.
   - **Protected-page denylist**: Rejects `chrome://`, extension pages, and Chrome Web Store developer consoles.
   - **Signed offline updates + permission-escalation gate**: Verifies Ed25519 signature + SHA-256 and requires human confirmation whenever `AddedPermissions` increases.

## Quick Setup

1. Install **iFlow Browser Agent** in each Chrome Profile you want to isolate: [Chrome Web Store](https://chromewebstore.google.com/detail/iflow-browser-agent/gliidgofhgilnenhnkoobepehmpefhbg)
2. Install iFlow Desktop App or `iflow-cli` + global skill:
   ```bash
   curl -fsSL 'https://iflow.mytool.zone/hostagent/install-skill.sh' | sh
   iflow-cli browser instances
   ```

## Full References

- [Multi-Profile Chrome vs Playwright / CDP Comparison](https://iflow.mytool.zone/help/chrome-multi-profile-automation)
- [Engineering Deep Dive: 6 Real Logged-In Chrome Workflows & Security Architecture](https://iflow.mytool.zone/blog/chrome-extension-multi-profile-control)
- [Repository Root (`gw123/iflow-skill`)](../README.md)

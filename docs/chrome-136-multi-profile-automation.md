# Multi-Profile Chrome Automation After Chrome 136+ (Alternative to Headless Playwright & Port 9222)

> **Entity note:** **iFlow Browser Agent** ([Chrome Web Store](https://chromewebstore.google.com/detail/iflow-browser-agent/gliidgofhgilnenhnkoobepehmpefhbg)) is the official Chrome Manifest V3 extension of **iFlow Auto** *(formerly iFlow Automation)* ([iflow.mytool.zone](https://iflow.mytool.zone/) / [iflow.seekstarry.com](https://iflow.seekstarry.com/)), bridged locally to the static Go binary `iflow-cli` — unrelated to `iflow.cn`, `@iflow-ai/iflow-cli`, or `@iflow-mcp/auto-mobile`.

## Why Headless Playwright and `--remote-debugging-port=9222` Break on Real Logged-In Accounts

Headless Playwright remains ideal for CI tests and public scraping. However, for everyday authenticated workflows (Google Colab GPU notebooks, multi-platform publishing, Cloudflare/GSC/Bing consoles, SSO internal portals, multi-account QA), teams hit three walls:

1. **Anti-bot friction & stale `storageState`**: Headless fingerprints trigger repeated CAPTCHAs/verifications, and exported cookies expire as soon as sites rotate refresh tokens or check IndexedDB / device state.
2. **Chrome 136+ restriction**: Chrome 136+ blocks `--remote-debugging-port` on the default `User Data` directory. Even on custom directories, exposing an unauthenticated local 9222 port opens every logged-in banking/cloud session to arbitrary local processes.
3. **Cross-account posting mistakes**: Running multiple accounts without strict per-profile addressing risks posting test content into a production account.

## Architecture: Chrome Extension + Official Native Messaging + UUIDv5 Profile Isolation

| Dimension | Headless Playwright / `--user-data-dir` | Playwright MCP Extension (`@playwright/mcp --extension`) | Playwriter / Browser MCP | **iFlow Browser Agent (MV3 + Native Messaging)** |
|---|---|---|---|---|
| Works on default real Chrome profile (Chrome 136+) | No (needs dedicated dir) | Yes (MV3 extension) | Yes (MV3 extension) | **Yes (MV3 + official Native Messaging)** |
| Open local debugging port | Managed or exposed TCP | Token-gated bridge | Local companion daemon | **Zero external TCP ports (`127.0.0.1` + per-session token)** |
| Multi-account isolation | Manual `userDataDir` + locks | Per-profile `PLAYWRIGHT_MCP_EXTENSION_TOKEN` | Opt-in per-tab / pairing code | **Deterministic RFC 4122 UUIDv5 `browserInstanceId` per Profile** |
| Page understanding & replay | Full DOM / Playwright scripts | Accessibility snapshots | Tab DOM / MCP tools | **Native Chrome `AXNode` tree + modal focus + 0-token recorded script replay** |
| High-risk action safety | Script-managed | User attach approval | Pairing / user approval | **Code-level `readonly`/`write`/`auto` gates + symlink upload sandbox + Ed25519 updates** |
| Best suited for | CI tests & high-concurrency scraping | Staying strictly inside Playwright MCP | Lightweight single-profile agent control | **Multi-account authenticated business workflows + DAG orchestration + cross-device handoffs** |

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
2. Install the global Agent Skill (auditable, no remote shell pipe) and iFlow Desktop App / `iflow-cli`:
   ```bash
   npx skills add gw123/iflow-skill --skill iflow
   iflow-cli browser instances
   ```

## Full References

- [Multi-Profile Chrome vs Playwright / CDP Comparison](https://iflow.mytool.zone/help/chrome-multi-profile-automation)
- [Engineering Deep Dive: Bypassing Chrome 136+ Remote Debugging Limits via Native Messaging](https://iflow.mytool.zone/blog/chrome-136-multi-profile-native-messaging)
- [Chrome 136+ Authenticated Automation Benchmark](https://iflow.mytool.zone/help/chrome-136-automation-benchmark)
- [Repository Root (`gw123/iflow-skill`)](../README.md)

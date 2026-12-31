<div align="center">
  <img src="assets/opencodex-banner.svg" alt="OpenCodeX — neon purple terminal app icon in a futuristic developer workspace" width="100%" />
  <h1>OpenCodeX</h1>
  <p><strong>Your local OpenCode assistant, right inside Chrome.</strong></p>
  <p>
    <a href="https://github.com/fsimonsec/OpenCodeX/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/fsimonsec/OpenCodeX?style=for-the-badge&color=8b5cf6&label=STARS" /></a>
    <img alt="Chrome Manifest V3" src="https://img.shields.io/badge/Chrome-Manifest%20V3-7c3aed?style=for-the-badge" />
    <img alt="OpenCodeX version" src="https://img.shields.io/badge/release-1.3.21-9333ea?style=for-the-badge" />
  </p>
  <p>
    <a href="https://github.com/fsimonsec/OpenCodeX/issues">Report a problem</a>
  </p>
</div>

OpenCodeX is a Chrome side-panel extension that connects to your local [OpenCode](https://opencode.ai/) service. It brings your OpenCode conversations and browser-assisted workflow into one compact workspace, without sending your prompts to a separate hosted OpenCodeX backend.

## Features

- **Native Chrome side panel** — keep the assistant beside the page you are working on.
- **Live streaming chat** — follow responses as they arrive.
- **Provider-aware model picker** — discover and select chat models exposed by your connected OpenCode providers.
- **Account and connection switching** — change connections without rebuilding your browser workspace.
- **Image attachments** — include images in supported conversations.
- **Browser tools through MCP** — let OpenCode use the extension's browser tools when the task calls for browser context or interaction.
- **Workspace tab groups** — browser actions are scoped to the OpenCodeX workspace instead of unrelated tabs.
- **Dark violet interface** — designed around a black-and-purple developer theme.

## Requirements

- Google Chrome 116 or newer.
- OpenCode installed and available as the `opencode` command.
- A local OpenCode managed service. The default OpenCodeX server URL is `http://127.0.0.1:49374`.
- Python 3 for the Linux/macOS setup script. Windows users can use the included PowerShell script.

## Quick installation

### 1. Download and extract

Download the **OpenCodeX v1.3.21 ZIP package** and extract it to a permanent folder. The package contains the extension directory and platform setup scripts. Keep the extracted folder in place after installing the extension.

> The ZIP package is distributed separately from this documentation repository. See the project maintainer's release/package announcement for the downloadable archive.

### 2. Configure OpenCode CORS

Run the setup script from the extracted project folder.

**Linux / Ubuntu / macOS**

```bash
cd OpenCodeX/extension
bash scripts/setup.sh
```

**Windows PowerShell**

```powershell
cd OpenCodeX\extension
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
```

The script derives the extension ID from the public key in `manifest.json`, adds only the matching `chrome-extension://...` origin to OpenCode's `service.json`, preserves existing settings and CORS entries, creates a timestamped backup before changing an existing file, and restarts the managed service when a change is made. It does not add `*` or broaden the server's network binding.

> **Important:** Keep the included `manifest.json` and its `key` field unchanged. The key keeps the extension ID stable, which is required for the CORS entry to match.

### 3. Load the extension in Chrome

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked**.
4. Select the extracted `OpenCodeX/extension` directory — the folder that directly contains `manifest.json`.
5. Pin OpenCodeX from the Extensions menu if you want quick access.
6. Open the OpenCodeX side panel.

### 4. Connect to OpenCode

The default server address is:

```text
http://127.0.0.1:49374
```

Check the managed service from a terminal:

```bash
opencode service status
opencode service get cors
```

The CORS list must contain this exact extension origin:

```text
chrome-extension://obegfobkbaoioohafebjhlffbeidcepf
```

Your list may contain additional origins; the setup script preserves them.

If OpenCodeX asks you to authenticate, run:

```bash
opencode pair
```

Use the fresh one-time pairing URL or code in OpenCodeX Settings. Pairing links expire after five minutes and can only be used once.

## Troubleshooting

| Symptom | What to do |
|---|---|
| **HTTP 403 / CORS error** | Run the platform setup script again, then check `opencode service get cors`. Confirm the exact extension origin above is present. |
| **HTTP 401 / unauthorized** | Run `opencode pair` and complete pairing with a fresh one-time link. |
| **Cannot connect** | Run `opencode service status`. Confirm the service is running and that the URL in OpenCodeX Settings matches the local endpoint. |
| **Extension ID does not match** | Restore the original package and keep the `manifest.json` `key` unchanged. Run setup again. |
| **Service configuration is invalid** | The installer intentionally stops without overwriting malformed JSON. Restore a valid backup of `service.json`, then rerun setup. |

OpenCode's CORS setting is not an authentication mechanism. Keep OpenCode pairing/authentication enabled and do not replace the allowlist with a wildcard.

## Browser permissions

OpenCodeX requests the Chrome permissions declared in its manifest to provide side-panel, tab, script, debugger, storage, alarm, and tab-group functionality. Host access is broad because browser tools may need to work with the page the user explicitly asks OpenCodeX to inspect or interact with. Browser actions are scoped to the OpenCodeX workspace; unrelated tabs are not intended to be used as the active workspace.

## Feedback and contributions

If you enjoy using OpenCodeX, I would be happy if you **⭐ star the repository**. If you run into a problem, please [open an issue](https://github.com/fsimonsec/OpenCodeX/issues) and describe what happened, how to reproduce it, and (when possible) include the relevant extension or OpenCode logs. Your feedback helps me identify problems and fix them in upcoming updates.

Please do not include API keys, pairing links, passwords, private page content, or other secrets in an issue.

## Author

**Created by [Simon (@fsimonsec)](https://x.com/fsimonsec).**

---

<div align="center">
  <sub>OpenCodeX — built for a smoother local OpenCode workflow.</sub>
</div>

# OpenCodeX — Installation Guide

## 1. Download and extract

Download **[OpenCodeX v1.3.21](OpenCodeX-1.3.21.zip)** and extract it to a permanent folder.

## 2. Configure the OpenCode service

### Linux / Ubuntu / macOS

Open a terminal in the extracted `OpenCodeX/extension` directory and run:

```bash
bash scripts/setup.sh
```

### Windows PowerShell

Open PowerShell in `OpenCodeX\extension` and run:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\setup.ps1
```

The setup script derives the extension ID from the public key in `manifest.json`, adds only the matching Chrome extension origin to OpenCode's CORS configuration, preserves existing settings and origins, creates a timestamped backup before changing an existing configuration, and verifies the resulting allowlist.

## 3. Load OpenCodeX in Chrome

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Click **Load unpacked**.
4. Select the extracted `OpenCodeX/extension` folder — the directory containing `manifest.json`.
5. Open the OpenCodeX side panel.

## 4. Connect to OpenCode

Use this default local service URL:

```text
http://127.0.0.1:49374
```

Verify your service and CORS configuration:

```bash
opencode service status
opencode service get cors
```

The CORS allowlist must include:

```text
chrome-extension://obegfobkbaoioohafebjhlffbeidcepf
```

If the extension requests authentication, run `opencode pair` and complete pairing with a fresh one-time link or code.

## Troubleshooting

- **HTTP 403 / CORS error:** Run the setup script again and confirm the exact extension origin appears in `opencode service get cors`.
- **HTTP 401 / unauthorized:** Run `opencode pair` and use a fresh one-time pairing link.
- **Cannot connect:** Check `opencode service status` and confirm the server URL in OpenCodeX Settings.
- **Extension ID mismatch:** Keep the original `key` field in `manifest.json`; it makes the extension ID stable.

Keep the extracted extension folder in place after loading it in Chrome. Do not remove or change the manifest `key`.

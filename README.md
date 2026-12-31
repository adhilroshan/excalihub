# ExcaliHub

A Chrome extension (Manifest V3, v1.1.5) that saves your [Excalidraw](https://excalidraw.com) drawings directly to a private GitHub repository, with an integrated file browser sidebar and optional AI chat/diagram assistance via OpenRouter.

## Current Status

**Active / Feature-rich (v1.1.5).** Core GitHub save/load workflows, sidebar file management, thumbnail caching, theme toggling, keyboard shortcuts, and OpenRouter AI chat with canvas tools (using port-based streaming and OpenAI function-calling format) are implemented.

## Key Features

- **One-Click & Quick Save** — Save drawings from the popup or press `Ctrl+Shift+S` (`Cmd+Shift+S` on macOS) from anywhere in Chrome while Excalidraw is active, with toast notifications and conflict detection (Overwrite, Rename with `_v2` suffix, or Cancel).
- **Saved Files Sidebar** — Browse, search, sort (by name or size, ascending/descending), preview with cached thumbnails (7-day TTL via `OffscreenCanvas`), load, and delete `.excalidraw` files directly from Excalidraw.
- **GitHub OAuth Device Flow** — Authenticate without storing passwords; tokens are saved in `chrome.storage.local`.
- **AI Chat & Diagram Tools (OpenRouter)** — Optional AI chat panel with port-based streaming, dynamic model selector (fetched from OpenRouter), and canvas interaction tools (`canvas_read`, `canvas_apply`, `canvas_delete`, `canvas_modify`) in OpenAI function-calling format.
- **Theme Support & Modern Settings UI** — Dark/light theme toggle across the sidebar, popup, and redesigned options page.
- **Customizable Storage** — Configure GitHub owner, repository, branch, and folder path.

See [FEATURES.md](FEATURES.md) for the detailed feature summary.

## Tech Stack

- Chrome Extension **Manifest V3** (vanilla JavaScript, HTML, CSS)
- **GitHub REST API & OAuth Device Flow**
- **OpenRouter API** (optional AI chat & diagram generation)
- Browser APIs: `chrome.storage`, `chrome.runtime` ports, `chrome.commands`, `chrome.alarms`, `OffscreenCanvas`

## Installation (Manual / Unpacked)

> Chrome Web Store listing is not yet published.

1. Clone this repository:
   ```bash
   git clone https://github.com/adhilroshan/excalihub.git
   ```
2. Open Chrome and navigate to `chrome://extensions/`.
3. Enable **Developer mode** (top right).
4. Click **Load unpacked** and select the `excalihub` directory.

## Setup

### 1. Create a GitHub OAuth App

1. Go to [GitHub Developer Settings](https://github.com/settings/developers) → **OAuth Apps** → **New OAuth App**.
2. Set **Homepage URL** and **Authorization callback URL** to `https://excalidraw.com`.
3. Enable **Device Flow** for the app.
4. Copy the **Client ID**.

### 2. Configure the Client ID

1. Open `background.js` and replace the placeholder value:
   ```javascript
   const CLIENT_ID = "YOUR_CLIENT_ID_HERE";
   ```
2. Reload the extension in `chrome://extensions/`.

### 3. Connect GitHub & Configure Repository

1. Click the ExcaliHub extension icon and select **Connect GitHub**.
2. Open `github.com/login/device`, enter the displayed code, and authorize.
3. Open **Settings** and configure:
   - **Owner**: GitHub username or organization
   - **Repository**: Target repository name (must already exist)
   - **Branch**: Branch to save to (default: `main`)
   - **Save path**: Folder path in the repo (default: `drawings/`)
4. (Optional) Add an OpenRouter API key and select a preferred model in Settings to enable the AI chat panel.

## Project Structure

```text
excalihub/
├── manifest.json       # Extension manifest (MV3, v1.1.5)
├── background.js       # Service worker (GitHub API, OAuth, thumbnails, OpenRouter AI)
├── content.js          # Excalidraw sidebar, thumbnails, search/sort, AI chat panel
├── popup.html / .js    # Extension popup UI (save & conflict handling)
├── options.html / .js  # Settings page (repo config, theme, AI model & key)
├── icons/              # Extension icons (16, 48, 128px)
├── docs/plans/         # AI integration design & implementation plans
├── FEATURES.md         # Feature update summary
├── CONTRIBUTING.md     # Contribution guidelines
├── SECURITY.md         # Security policy
└── LICENSE             # MIT License
```

## Permissions

- `storage` — Persist auth token, settings, sort preferences, and cached thumbnails
- `activeTab` & `scripting` — Interact with the active Excalidraw tab
- `tabs` — Query for open Excalidraw tabs
- `alarms` — Background scheduling support
- Host permissions: `https://excalidraw.com/*`, `https://api.github.com/*`, `https://github.com/*`, `https://openrouter.ai/*`

## Security

- No GitHub passwords are stored; authentication uses GitHub OAuth Device Flow.
- Tokens and optional OpenRouter API keys are stored locally in `chrome.storage.local`.
- The OAuth Client ID in `background.js` is intentionally public and not a secret.
- See [SECURITY.md](SECURITY.md) for reporting vulnerabilities.

## Known Gaps / Next Steps

- Chrome Web Store publishing is not yet complete.
- Manual edit of `CLIENT_ID` in `background.js` is currently required for self-hosted setups.
- Automated tests / build pipeline are not present (plain unpacked JS extension).

## Contributing & License

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Licensed under the [MIT License](LICENSE).

## Support

- **Bug Reports / Feature Requests:** [GitHub Issues](https://github.com/adhilroshan/excalihub/issues)
- **Questions:** [GitHub Discussions](https://github.com/adhilroshan/excalihub/discussions)

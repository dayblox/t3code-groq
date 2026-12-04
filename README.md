# T3Code-Vertex

Single-file C# on-launch patcher and launcher for **T3 Code (Windows)** that redirects OpenAI cloud voice transcription to **Google Cloud Vertex AI** (`gemini-3.5-transcribe` on `global` by default), with native custom dictionary support (`audioTranscriptionConfig.customVocabulary`), automatic OAuth2 JWT token minting/caching from a GCP service account JSON, and optional custom icon and app name overrides that survive T3 Code auto-updates.

Zero external dependencies — compiles on any Windows 10/11 machine using the built-in `.NET Framework 4.x` `csc.exe`.

## Features

- **Vertex AI Cloud Voice (`gemini-3.5-transcribe`):** Patches `resources/server.asar` so T3 Code's OpenAI cloud voice provider sends audio directly to Vertex AI `generateContent` (`https://aiplatform.googleapis.com/v1beta1/projects/{project}/locations/global/publishers/google/models/gemini-3.5-transcribe:generateContent` by default).
- **Native Custom Dictionary (`customVocabulary`):** Passes T3 Code's speech hints and custom dictionary words (`speechCustomWords`) as a deduplicated `audioTranscriptionConfig.customVocabulary` array (up to 1,000 terms) — and preserves T3 Code's post-transcription alias replacement and filler-word cleanup.
- **Native Language & Code-Switching:** Maps explicit language settings to `audioTranscriptionConfig.languageCodes`, and omits `languageCodes` when set to `auto` so `gemini-3.5-transcribe` auto-detects languages and handles bilingual code-switching (e.g., French + English).
- **Built-In GCP Service Account Auth:** Signs RS256 JWTs with Node's built-in `node:crypto`, exchanges them at `https://oauth2.googleapis.com/token`, and caches the OAuth2 access token in memory (~59 min) with automatic refresh on expiry or HTTP 401.
- **Flexible Model & Region Support:** Works with `gemini-3.5-transcribe` (default) on `global`, `us`, `eu`, or any regional endpoint, and also supports general Gemini models like `gemini-2.5-flash` / `gemini-2.5-flash-lite` via `--model`.
- **Branding-Only Mode (`--skip-asar`):** Skip `server.asar` transcription patching completely when you only want custom icon and/or app name overrides.
- **Automatic Update Survival:** Uses a `<20ms` fast-path state cache (`%LOCALAPPDATA%\T3Code-Vertex\state.txt`). Whenever T3 Code auto-updates, the next launch automatically re-patches and re-syncs everything.
- **Merged Taskbar & Start Menu Shortcuts:** `--create-shortcut` creates a Desktop shortcut and syncs the Start Menu shortcut with a dedicated `AppUserModelID` (`com.t3tools.t3code.vertex` by default), preserving `ToastActivatorCLSID` and taskbar grouping.
- **Safe Backups & Restore:** Automatically backs up `server.asar`, `app.asar`, and the original Start Menu shortcut before patching. `--dry-run` tests patching on a temp copy without touching your install; `--restore` reverts everything. Automatically migrates cleanly from any prior legacy Groq patch using `server.asar.bak`.

## Quick Start

1. Place your GCP service account JSON (e.g. `vertex-key.json`) somewhere permanent on Windows (such as `%LOCALAPPDATA%\T3Code-Vertex\vertex-key.json` or `C:\Tools\vertex-key.json`).
2. In T3 Code (**Settings → Voice**), select **OpenAI** as the transcription provider and enter any non-empty placeholder key without spaces (for example `vertex`) — or enter the full path to `vertex-key.json` directly if it has no spaces.
3. Create a merged shortcut (and sync Start Menu):
   ```powershell
   .\T3Code-Vertex.exe --create-shortcut --credentials "C:\path\to\vertex-key.json"
   ```
   Or omit the path after `--credentials` to pick the JSON file with a Windows dialog, and optionally add `--icon` / `--name`:
   ```powershell
   .\T3Code-Vertex.exe --create-shortcut --credentials --icon --name "My Editor"
   ```
4. Pin the created shortcut to your Taskbar or Start Menu and launch T3 Code from it.

> **Project ID:** Auto-detected from `project_id` inside `vertex-key.json` (or override with `--project <id>` / `GOOGLE_CLOUD_PROJECT`).

## Usage Examples

### Standard Vertex AI (`gemini-3.5-transcribe` on `global`)

```powershell
# Create a merged shortcut with Vertex AI + custom icon & name
.\T3Code-Vertex.exe --create-shortcut --credentials "C:\Tools\vertex-key.json" --icon --name "My Editor"

# Patch and launch directly
.\T3Code-Vertex.exe --credentials "C:\Tools\vertex-key.json"
```

### Smart Mode or Regional Endpoint

```powershell
# Enable Vertex SMART mode (disfluency/filler removal + self-correction) on EU multi-region
.\T3Code-Vertex.exe --create-shortcut --credentials "C:\Tools\vertex-key.json" --location eu --mode smart
```

### Alternate Gemini Model (e.g., `gemini-2.5-flash`)

```powershell
.\T3Code-Vertex.exe --create-shortcut --credentials "C:\Tools\vertex-key.json" --model gemini-2.5-flash
```

### Branding-Only Run (Icon / Name Only, Skip Transcription Patch)

```powershell
.\T3Code-Vertex.exe --create-shortcut --skip-asar --icon "C:\path\to\icon.ico" --name "My Editor"
```

## CLI Options

| Flag | Description |
|---|---|
| *(none)* | Patch if needed, sync Start Menu shortcut, and launch T3 Code |
| `--credentials [path]`, `--key [path]` | Path to GCP service account JSON (`vertex-key.json`). Omit `path` to open a file picker. Also checks `T3CODE_VERTEX_CREDENTIALS`, `GOOGLE_APPLICATION_CREDENTIALS`, `%LOCALAPPDATA%\T3Code-Vertex\vertex-key.json`, or a JSON path / base64 JSON entered in T3 Code's OpenAI API key box. |
| `--project <id>` | GCP project ID (optional; auto-detected from `project_id` in service account JSON or `GOOGLE_CLOUD_PROJECT`) |
| `--location <region>` | Vertex AI location (default: `global`; e.g. `global`, `us`, `eu`, `us-central1`, or `GOOGLE_CLOUD_LOCATION`) |
| `--model <id>` | Vertex AI model (default: `gemini-3.5-transcribe`; e.g. `gemini-2.5-flash`, `gemini-2.5-flash-lite`) |
| `--mode <smart\|verbatim>` | Optional `audioTranscriptionConfig.mode` for `gemini-*-transcribe` models |
| `--api-version <ver>` | Vertex AI REST API version (default: `v1beta1`) |
| `--url <url>`, `--vertex-url <url>` | Optional full `generateContent` endpoint URL override (or `T3CODE_VERTEX_URL`) |
| `--skip-asar`, `--no-asar` | Skip `server.asar` transcription patching (icon/name branding-only mode) |
| `--skip-icon` | Skip custom icon patching and shortcut icon override |
| `--skip-name` | Skip custom window title and shortcut name override |
| `--create-shortcut` | Create a merged Desktop shortcut and sync the Start Menu shortcut |
| `--icon [path]` | Override window, Alt+Tab, Taskbar, and Start icon (`.ico`, `.exe`, `.dll`). Omit `path` to open a file picker. |
| `--name "<title>"` | Override shortcut name, Start Menu name, and Alt+Tab / window title |
| `--dry-run` | Verify patching and ASAR integrity on a temp copy without modifying the install |
| `--patch-only` | Patch if needed without launching T3 Code |
| `--restore` | Restore original `server.asar`, `app.asar`, and Start Menu shortcut from backups |
| `--install-dir <dir>` | Custom T3 Code install directory (default: `%LOCALAPPDATA%\Programs\t3code` or `T3CODE_INSTALL_DIR`) |
| `-h`, `--help` | Show CLI options and usage examples |

## Build from Source

No SDK installation required — uses Windows' built-in C# compiler:

```powershell
& "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\csc.exe" `
  /nologo /optimize+ /target:winexe /out:T3Code-Vertex.exe `
  /r:System.Web.Extensions.dll /r:System.Windows.Forms.dll `
  T3CodeVertex.cs
```

## State & Logs

All state, backups, and logs live in `%LOCALAPPDATA%\T3Code-Vertex\`:
- `state.txt` — fast-path launch cache
- `patcher.log` — patching and sync log
- `credentials.txt`, `icon.txt`, `name.txt`, `aumid.txt`, `toast-clsid.txt` — saved overrides, detected `AppUserModelID`, and preserved `ToastActivatorCLSID`
- `startmenu.lnk.bak` — backup of the original Start Menu shortcut

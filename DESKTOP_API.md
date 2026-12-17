# VELXORA Desktop API Contract (`src/platform/`)

React UI components and hooks **never** import `@tauri-apps/*` plugins directly. All platform capabilities go through `getPlatformApi()` (`src/platform/index.ts`), which selects either `createDesktopPlatformApi()` (Tauri 2) or `createWebPlatformApi()` (browser fallback).

## 1. Installed Tauri 2 Core Plugins & Permissions

| Plugin | Purpose | Least-Privilege Scope (`src-tauri/capabilities/default.json`) | Removal / Replacement |
| :--- | :--- | :--- | :--- |
| `@tauri-apps/plugin-dialog` | Native Open / Save / Message dialogs | `dialog:allow-open`, `dialog:allow-save`, `dialog:allow-message`, `dialog:allow-ask` | Falls back to `<input type="file">` & Blob download in `webApi.ts` |
| `@tauri-apps/plugin-fs` | Controlled app-data draft/log access | `fs:allow-read-file`, `fs:allow-write-file`, `fs:allow-exists` scoped strictly to `$APPLOCALDATA/**` and `$APPDATA/**` | Falls back to IndexedDB in `webApi.ts` |
| `@tauri-apps/plugin-store` | Persistent preferences (`velxora-preferences.json`) | `store:default` | Falls back to `localStorage` (`velxora_pref_*`) in `webApi.ts` |
| `@tauri-apps/plugin-log` | Native rotating app logs in `$APPLOG` | `log:default` | Falls back to `console.info/warn/error` in `webApi.ts` |
| `@tauri-apps/plugin-opener` | Open exported PDF or reveal in Explorer | `opener:allow-open-path`, `opener:allow-reveal-item-in-dir` | No-op in `webApi.ts` |
| `@tauri-apps/plugin-updater` | Future signed auto-updates | Configured in `Cargo.toml` & `lib.rs` (requires signing pubkey when publishing updates) | Remove plugin from `Cargo.toml` / `package.json` if manual updates preferred |
| Rust `keyring` (`src-tauri/src/commands/secrets.rs`) | OS Credential Manager storage for optional BYOK AI keys | Validated alphanumeric/underscore/dash keys under service `com.velxora.pdfeditor` | Falls back to `sessionStorage` in `webApi.ts` |

## 2. Rust IPC Commands (`src-tauri/src/commands/`)

| Command | Module | Behavior & Security Guarantees |
| :--- | :--- | :--- |
| `read_pdf_file(path)` | `files.rs` | Validates `.pdf` extension, checks existence/drive availability, verifies `%PDF-` header, returns bytes + `isReadOnly`. |
| `inspect_file_status(path)` | `files.rs` | Reports `{ exists, readable, writable, isReadOnly, sizeBytes }` without modifying files. |
| `save_pdf_atomic(path, bytes)` | `files.rs` | Validates `.pdf` path, `%PDF-` header, `%%EOF` trailer, writable target, writes `.velxora.tmp`, flushes with `sync_all()`, swaps safely preserving original on failure. |
| `get_startup_opened_files()` | `files.rs` | Extracts `.pdf` CLI arguments passed via Windows file association. |
| `save_recovery_draft` / `load_latest_recovery_draft` / `delete_recovery_draft` | `drafts.rs` | Atomic temp-to-final recovery drafts stored under `app_local_data_dir()/drafts/`. |
| `set_secret` / `get_secret` / `delete_secret` | `secrets.rs` | Stores/reads/deletes optional API keys in OS Credential Manager. |
| `get_diagnostics_info()` | `diagnostics.rs` | Returns app version, OS, arch, CPU cores, and data/log dirs (never document text or API keys). |

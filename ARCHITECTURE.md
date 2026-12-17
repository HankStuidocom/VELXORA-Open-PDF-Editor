# VELXORA PDF Editor — Architecture Overview

## 1. Layered State & Hook Architecture

`src/App.tsx` is a thin composition shell delegating all domain logic to focused feature hooks and a central command registry:

| Module | Responsibility |
|---|---|
| `src/hooks/useDocumentTabs.ts` | Multi-tab document state, dirty tracking (`isDirty`), unsaved close/unload guards, undo/redo history snapshots, and IndexedDB draft recovery. |
| `src/hooks/useEditorSelection.ts` | Active selection (`selectedOverlayId`, `selectedTextRange`, `selectedTableCell`), clipboard (`cut`/`copy`/`paste`/`duplicate`), formatting updates, and list/highlight actions. |
| `src/hooks/useWorkspaceLayout.ts` | Theme mode (`data-theme="dark \| light \| sepia"` with `prefers-color-scheme` initial default and `localStorage` persistence), panel/drawer visibility, modal state, and focus restoration. |
| `src/hooks/usePdfImportExport.ts` | PDF upload/parsing, template creation, multi-file combine, bake/apply edits (`pdfBytes` + `backgroundPdfBytes`), export/download, print, format conversion, OCR, and page operations. |
| `src/hooks/useAiAssistant.ts` | AI chat messages, model tier selection, BYOK direct provider routing, deterministic local planner fallback, image generation, and bioscience database lookups. |
| `src/hooks/useNotifications.ts` | Toast notification banner and recent activity log. |
| `src/commands/workspaceCommands.ts` | Typed `WorkspaceCommand` registry (`id`, `label`, `tooltip`, `shortcut`, `undoable`, `isEnabled`, `execute`) shared by menus, toolbars, and keyboard shortcuts. |
| `src/utils/draftStorage.ts` | IndexedDB (`velxora_drafts_db`) persistence for unsaved binary PDFs, overlays, page operations, and recovery timestamps. |

---

## 2. Theme Token System

Themes are driven by a single `data-theme="dark | light | sepia"` attribute on `<html>` and the root container, backed by semantic CSS variables in `src/index.css`:

- `--app-bg`, `--surface-1`, `--surface-2`, `--surface-raised`, `--border`
- `--text-primary`, `--text-secondary`, `--text-muted`
- `--accent`, `--accent-hover`, `--danger`
- `--canvas-bg`, `--pdf-page-bg`

User theme preference is persisted in `localStorage` (`velxora_display_mode`), while PDF page content itself remains `#ffffff` unless a document-level stylize theme is explicitly applied.

---

## 3. PDF Canvas & Coordinate Model

- **Document Model & Export:** Top-down PDF points (`pt`, 72 DPI) stored in `PageMetadata` and `PDFOverlayItem` (converted to bottom-left `pdf-lib` coordinates via `topDownPtToPdfLibCoords`).
- **DOM Layout:** CSS pixels scaled by `zoom` (`ptToPx` / `pxToPt`), with `transform: scale(zoom)` on the inner page scaler.
- **Raster Rendering:** `PDFPageBackground` renders at `zoom * clamp(window.devicePixelRatio, 1, 2.5)` into the canvas backing store while pinning CSS `width` and `height` to `baseWidth` / `baseHeight` for crisp HiDPI rendering without coordinate drift.
- **Text Editing Buffering:** `PDFTextEditorOverlay` buffers typing locally in `draftContent` and commits to global state on a 220ms debounce, `onBlur`, or `Enter` (single-line), preventing per-keystroke global re-renders and history flooding.
- **Offline Standard Fonts:** `pdfjs-dist` standard fonts are served locally from `public/standard_fonts/` in browser builds and `node_modules/pdfjs-dist/standard_fonts/` in Node/Vitest.

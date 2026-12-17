# VELXORA Performance & Architecture Report

## 1. Measured Build, Bundle & Test Timings (Verified in Workspace)

| Metric | Measured Result | Notes |
| :--- | :--- | :--- |
| **Lint (`oxlint`)** | **205–811 ms** (110 files, 0 warnings, 0 errors) | Excludes `dist/`, `node_modules/`, `_backup_canvas_pre_rebuild/`, `src-tauri/target/`. |
| **Production Web Build (`tsc -b && vite build`)** | **5.27s – 28.75s** | Emits `dist/index.html`, CSS (`16.90 kB` gzip), `pdf.worker.min` (`1,264.34 kB`), and `exportValidation.worker` (`424.61 kB`). |
| **Unit & Integration Suite (`vitest run`)** | **5.35s – 11.39s** (32 files, 217 tests) | Includes coordinate/DPR/crop, stream reconstruction, export validation, and `PlatformApi` contract tests. |
| **Rust Backend Tests (`cargo test`)** | **0.02s – 0.04s** test execution | 3/3 Rust tests passing (`validate_pdf_path`, `validate_pdf_bytes`, `save_pdf_atomic`). |
| **Playwright E2E & Visual Regression (`playwright test`)** | **38.2s** (8/8 Chromium tests) | Covers upload/create, Dark/Light/Sepia themes, shortcuts, edit→undo→redo→export, rotate/organize, 4 viewports, 12-page scroll, OCR & corrupt PDF handling. |

## 2. Rendering, CPU & Memory Optimizations Implemented

- **Windowed Canvas Virtualization (`PDFWorkspace.tsx`):**
  - On documents with `> 6` pages, only pages within `currentPage ± 3` (up to 7 pages) mount full `<PDFPageCanvas />` high-DPI `<canvas>` elements and overlay layers.
  - Off-window pages render sized placeholders (`width: visualWidthPt * zoom`, `height: visualHeightPt * zoom`) so `IntersectionObserver` page tracking and scrollbar height remain exact while capping active canvas memory.
- **DPR-Aware Crisp Canvas Scaling (`PDFPageBackground.tsx`):**
  - Backing store scales by `zoom * Math.max(1, Math.min(window.devicePixelRatio || 1, 2.5))` while keeping CSS dimensions in `visualWidthPt * zoom` × `visualHeightPt * zoom`.
  - GPU compositing is handled automatically by Chromium / WebView2; no unbenchmarked or fake "GPU acceleration" claims are surfaced.
- **Debounced Local Text Buffering (`PDFTextEditorOverlay.tsx`):**
  - Buffers inline typing locally and commits global history/state after 220ms or on blur, avoiding whole-document re-renders per keystroke.
- **Off-Main-Thread Workers:**
  - `pdfjs-dist` runs PDF parsing/rasterization in its dedicated Web Worker.
  - `src/workers/exportValidation.worker.ts` runs pre-export integrity validation off the UI thread with `AbortSignal` cancellation support and automatic Node/Vitest fallback.

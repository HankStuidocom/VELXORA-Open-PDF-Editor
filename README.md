# VELXORA — Open PDF Editor

A client-side React 19 + TypeScript + Vite PDF editor powered by `pdfjs-dist`, `pdf-lib`, `docx`, `xlsx`, `pptxgenjs`, and `jszip`.

## Features
- **In-Place PDF Viewing & Editing:** DPR-aware PDF.js canvas rendering, selectable text layer, inline text editing with debounced local buffering, mixed-format text runs, and vector masking/redaction.
- **Annotations & Objects:** Freehand drawing, highlights, comments with reply threads, tables, images, digital signatures/initials, rubber stamps, and shapes.
- **Page Management:** Rotate, reorder, duplicate, delete, insert blank/file pages, crop margins, page numbering, split/extract, and combine PDFs.
- **Format Conversion:** Export to PDF, DOCX, DOC, XLSX, PPTX, PNG, JPG, HTML, and TXT.
- **Themes:** Semantic CSS-token-driven **Dark Studio**, **Light Canvas**, and **Sepia Eye Care** themes (`data-theme="dark|light|sepia"`).
- **Draft Persistence:** Automatic IndexedDB local draft recovery (`velxora_drafts_db`) with unsaved-changes warnings.
- **AI & Bioscience Grounding:** Deterministic local PDF editing agent, BYOK Gemini/OpenAI/Claude support, and direct PubMed/UniProt/AlphaFold/PubChem lookups.

## Scripts
```bash
npm run dev       # Start Vite dev server (http://localhost:5173)
npm run build     # Type-check (tsc -b) and build production bundle
npm run lint      # Run oxlint across active source
npm run test      # Run Vitest unit & integration tests
npm run test:e2e  # Run Playwright E2E and visual regression tests
```

## Documentation
- [ARCHITECTURE.md](./ARCHITECTURE.md) — Hook/provider structure, command registry, coordinate model, and theme tokens.
- [BUTTON_INVENTORY.md](./BUTTON_INVENTORY.md) — Complete audit of implemented, conditional, removed, and deferred actions.

---

## Manual QA Checklist

### 1. Document Lifecycle & Persistence
- [ ] Open app cold: empty state renders cleanly in current theme; no console errors.
- [ ] Click `+ Create Blank PDF` → create Blank, Lined, Executive, and Contract documents; verify tabs appear in header.
- [ ] Upload a multi-page PDF via drag-and-drop and `File → Open PDF File...`; verify progress loader and page count.
- [ ] Edit text, refresh page, and verify IndexedDB **Recover Draft** banner restores unsaved edits.
- [ ] Attempt to close a dirty tab; verify unsaved-changes confirmation prompt appears.
- [ ] Click `Apply & Save Edits to PDF` and `Export / Download PDF`; verify edits persist on canvas and in the downloaded PDF.

### 2. Themes (Dark, Light, Sepia)
- [ ] Switch between `Dark Studio`, `Light Canvas`, and `Sepia Eye Care` via `View → Workspace Theme` and Right Toolbar.
- [ ] In each theme, open `File`, `Edit`, `View`, `Convert` menus, `Bookmarks` popover, `Properties` panel, `AI Assistant`, `Notifications`, `Help`, `Create`, and `Signature` modals; verify high contrast and zero clipped/invisible text.
- [ ] Refresh page and confirm selected theme persists.

### 3. Canvas Tools & Keyboard Shortcuts
- [ ] Test `V` (Select), `C` (Comment), `T` (Text), `P` (Pencil), `Ctrl+Z` (Undo), `Ctrl+Y` / `Ctrl+Shift+Z` (Redo), `Ctrl+F` (Search), `Ctrl+N` (New), `Ctrl++`/`Ctrl+-`/`Ctrl+1` (Zoom), `Escape` (close modals/drawers).
- [ ] Select native PDF text and press `Ctrl+C` (without an overlay selected); verify native clipboard copy works.
- [ ] Test table cell editing, drag/resize/rotate overlays, and right-click context menu.

### 4. Responsive Layouts
- [ ] Verify Desktop (`1440×900`), Laptop (`1366×768`), Tablet (`768×900`), and Mobile (`375×812`): no header overlap, formatting bar scrolls horizontally, and sidebars overlay cleanly without crushing the PDF canvas.

# VELXORA PDF Editor — Button & Action Inventory

## 1. Implemented & Verified Actions

### Top Menu Bar (`MainHeader`)
- **File Menu:** `Open PDF File...` (`Ctrl+O`), `New Document...` (`Ctrl+N`), `Apply & Save Edits to PDF` (bakes overlays into both `pdfBytes` & `backgroundPdfBytes`), `Export / Download PDF` (`Ctrl+S`), `Print Document...` (`Ctrl+P`), `Restore Reference PDF`, `Close Document` (with unsaved-changes confirmation).
- **Edit Menu:** `Undo` (`Ctrl+Z`), `Redo` (`Ctrl+Y` / `Ctrl+Shift+Z`), `Cut` (`Ctrl+X`), `Copy` (`Ctrl+C`, preserves native text selection copy when no overlay is selected), `Paste` (`Ctrl+V`), `Duplicate` (`Ctrl+D`), `Delete Selected` (`Del`), `Find in Document...` (`Ctrl+F`), `Recognize Text (OCR Page)`.
- **View Menu:** `Zoom In` (`Ctrl++`), `Zoom Out` (`Ctrl+-`), `Actual Size (100%)` (`Ctrl+1`), `Show Rulers`, `Workspace Theme` (`Dark Studio`, `Light Canvas`, `Sepia Eye Care`).
- **Convert Menu:** `Export to Microsoft Word (.docx)`, `Export to Excel (.xlsx)`, `Export to PowerPoint (.pptx)`, `Export Page to PNG Image`, `Combine PDFs...`, `Split / Extract Pages...`.
- **Header Controls:** Document tabs (switch, double-click rename, close), `+ Create` button, Help (`?`), Notifications drawer toggle, Account & Workspace drawer toggle, `AI Assistant` drawer toggle.

### Secondary Navigation (`SecondaryNavigation`)
- **Modes:** `All tools`, `Edit`, `Convert`, `E-Sign`.
- **Actions:** `Bookmarks` popover (Add page bookmark, jump to page, toggle enabled, rename, delete), Download PDF, Print PDF.

### Edit Formatting Toolbar (`EditFormattingToolbar`)
- Search (`Ctrl+F`), Print, Apply Edits, Text Style preset, Font Family, Font Size (`-`/`+`), Bold, Italic, Underline, Strikethrough (`Ctrl+Shift+X`), Text Color picker, Highlight Color picker, Alignment (`Left`/`Center`/`Right`/`Justify`), Bullet List styles, Numbered List styles, Indent Decrease/Increase, Line & Character Spacing.

### Floating Annotation Toolbar (`FloatingAnnotationToolbar`)
- Drag handle, Expand Sidebar (when collapsed), `Selection Tool` (`V`), `Comments & Notes` (`C` + thread popover), `Draw Freehand` (`P`), `Text Highlighter`, `Add Text Box` (`T`), `Strikethrough Tool`, `Place Digital Signature`, `Add Rubber Stamp`, `More Quick Tools` (`Insert Table`, `Checkmark`, `Crossmark`, `Today's Date`).

### Right Utility Rail (`RightToolbar`) & Drawers (`RightContextualDrawer`, `RightPropertiesPanel`)
- Properties Inspector toggle, AI Assistant drawer (with BYOK support, deterministic local planner, image/diagram generator, PubMed/UniProt/AlphaFold/PubChem lookup), Document History drawer, Page Thumbnails & Organization drawer, PDF Security drawer, Previous/Next Page & Page input, Display Mode switcher, Rotate Clockwise, Two-Up Spread toggle, Fit Page/Width, Custom Zoom Slider.

### Workspace Modals (`WorkspaceModals` & `ConvertExportModal`)
- Create Document (Browse PDF + Blank / Lined / Executive / Contract templates), Combine Files, Signature / Initials (Draw / Type / Upload), Crop Margins, Page Numbering, Split / Extract Pages, Share / Invite E-Sign package download, Help & Keyboard Shortcuts, Delete Page Confirmation, Convert / Export Modal.

---

## 2. Conditional / Disabled States
- **Undo / Redo:** Disabled when history stack has `<= 1` entry or redo stack is empty.
- **Delete Page:** Disabled when document has only 1 page.
- **Text Formatting Controls:** Disabled (`opacity-40 pointer-events-none`) when an image, shape, or drawing overlay is selected.
- **Combine / Extract Buttons:** Disabled until at least 1 file/page is selected.

---

## 3. Removed / Cleaned Dead Code
- Removed unused root files: `+`, `check_live.js`, `src/App.css`, `src/data/initialDocument.ts`, `src/types.ts`.
- Excluded `_backup_canvas_pre_rebuild/` from lint and build.

---

## 4. Deferred / Local-Only Features
- **Cloud Sync & OAuth (`Account & Workspace` drawer):** Sign-in validates email/password locally as a workspace demo profile; cloud storage sync requires a future backend auth/storage service.
- **PDF AES Password Encryption (`PDF Security` drawer):** `pdf-lib` client-side export sets protection metadata; full AES-256 stream encryption requires a server-side or WASM `qpdf` worker.
- **AI Image Generation (`requestAIImageGeneration`):** Falls back to the built-in procedural SVG vector diagram generator unless an `/api/ai/image` backend endpoint is deployed.

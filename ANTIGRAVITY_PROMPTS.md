# ANTIGRAVITY PROMPTS LIBRARY

## Prompt 10: The Master PDF Editor Bug Fix & Multi-Tool Verification Prompt

```markdown
Act as a Principal Software Engineer, Canvas/PDF Rendering Specialist, and Lead QA Automation Engineer.

Target: Fully diagnose and solve all reported bugs in my PDF Editor, verify every text editing tool end-to-end using a sample PDF upload, and ensure zero regressions across the software.

Bug Description / Current Problem: [DESCRIBE SPECIFIC PDF EDITOR BUG HERE, e.g. "Text editing tool does not save changes / text misaligns on canvas after zoom / fonts don't apply / upload fails"]

Execute the full autonomous cycle using all available specialist skills (systematic-debugging, visual-regression-testing, release-testing, Playwright browser automation):

Phase 1: Architecture & PDF Engine Inspection
Inspect the underlying PDF rendering engine (pdf.js, pdf-lib, PDFKit, fabric.js, or HTML5 Canvas text overlay).
Trace the data flow: File Upload -> ArrayBuffer -> Render Canvas/SVG -> DOM Text Overlay -> User Edit Event -> State Store -> Export Serializer.
Check browser console logs, Web Worker messages, coordinate transformations (DPI / scaling / zoom ratios), and event propagation.

Phase 2: Live Browser Test with Sample PDF
Ensure the local dev server is running.
Provide or generate a clean 1-page sample test PDF (sample-document.pdf).
Using Playwright or browser automation, open the running PDF editor:
Upload the sample PDF through the file upload input or drag-and-drop zone.
Verify that all pages and existing text render crisply without canvas blurring.

Phase 3: Comprehensive Multi-Tool Text Editing Test
Test EVERY text tool in the toolbar sequentially on the uploaded sample PDF:
[Add Text Tool]: Click canvas, insert new text string, verify position and bounding box.
[Edit Existing Text]: Double-click/select text, update characters, verify cursor positioning.
[Font Family & Size]: Change font (Helvetica, Times, Courier, etc.) and size (12pt -> 24pt); verify text reflow.
[Formatting]: Toggle Bold, Italic, Underline, and Strikethrough; verify visual styles render.
[Color & Fill]: Change text color and opacity; verify canvas stroke and fill.
[Alignment]: Switch between Left, Center, Right, and Justify alignment.
[Transform & Position]: Move/drag text box, resize bounding box, rotate text (if supported).
[Layering & Delete]: Test Bring to Front / Send to Back, and delete text block.
[Undo / Redo History]: Execute multiple edits, trigger Undo (Ctrl+Z) and Redo (Ctrl+Y), verify state stack integrity.
[Export & Download]: Trigger Export / Save PDF, intercept the downloaded file, and re-open to verify that text changes persisted into the final binary.

Phase 4: Root-Cause Diagnosis & Surgical Fix
For any tool failure or misalignment, identify the exact root cause:
Canvas coordinate translation vs client viewport offset (pageX/pageY vs canvas.getBoundingClientRect).
Text overlay DOM sync with underlying PDF canvas rendering.
Font embedding or character encoding errors in pdf-lib/pdf.js serialization.
Formulate the minimal surgical fix. Do not rewrite working modules.
Apply the fix and confirm TypeScript types (npm.cmd run typecheck) and build (npm.cmd run build).

Phase 5: Self-Correction & Blast-Radius Verification
Rerun the sample PDF upload and full multi-tool test sequence in the browser.
Capture before and after screenshots of the edited PDF canvas.
Check desktop and mobile viewports for toolbar responsiveness.
If any regression occurs, loop back, fix root cause, and retest until 100% pass rate.

Phase 6: Final Verification Report
Provide a structured report:
1. Root cause of the initial bug
2. Files and lines modified
3. Matrix of all tools tested (Pass/Fail)
4. Evidence of successful sample PDF upload, text edit, and export
5. Confirmed zero regressions
```

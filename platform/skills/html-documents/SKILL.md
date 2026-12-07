---
name: html-documents
description: Create and co-edit print-ready A4 documents as self-contained HTML files instead of Word, Google Docs or PDF (letters, offers, reports, contracts, CVs, handouts, forms). Starts from the bundled A4 template, saves the file to artifacts so the user edits it in the board's HTML editor (Visual / Source); the user exports the PDF with Print, or the agent renders it. Use when the user asks for a document, a printable page, an A4 HTML file or a PDF of a text.
---

# HTML Documents

An HTML file in the artifacts folder replaces a word-processor document. The agent writes it, the user edits it in the board preview pane, and either side exports the PDF.

## Create

1. Copy `assets/a4-document.html` (next to this `SKILL.md`) to `<GROUP_DIR>/artifacts/documents/<slug>.html`. Never edit the bundled template itself.
2. Fill in title, header, date and content. Set `<html lang>` to the document's language and write it in the user's language unless asked otherwise.
3. Link it with the served URL `[name](/artifacts/<group_folder>/documents/<slug>.html)` (see the chat-artifacts rule).

The template is A4 portrait with 20 mm margins and shows an A4 sheet on screen. Its helper classes are `.page-break` (start a new page), `.keep` (never split across pages), `.no-print` (screen only), `.muted` and `.right`. To change the margins, change `@page` and the screen `padding` together.

## Keep it editable and printable

The board's Visual editor renders the file in a sandbox without scripts and edits it byte for byte at element source offsets. So:

- **Self-contained:** inline CSS only, no JavaScript, no CDN fonts or scripts. Content built by JavaScript does not show in Visual and does not print.
- **Images:** embed them as `data:` URIs or link them with an absolute served URL. Relative asset paths do not show in Visual.
- **Simple structure:** keep text in leaf elements (`p`, `li`, `td`, headings) and write every end tag. Avoid `rowspan` / `colspan` and deeply nested wrappers that Visual cannot text-edit.
- **Colours:** keep explicit dark text on a white background. Never inherit a dark theme, because the PDF must print dark on white.

## Co-editing

- In the preview pane the user switches between **Preview**, **Visual** (click, double-click to edit text, drag, paste, dictate) and **Source**. **Download** and **Print** are always in the mode bar.
- When the user selects an element in Visual, the next message carries that selection (`selectedElement`, source range). Change exactly that element.
- Always re-read the saved file before editing it: the user may have changed it since your last write. Patch it in place rather than rewriting the whole file. The board refreshes or merges an open draft when the file changes on disk.

## PDF

Both ways are normal; pick what the user asks for.

- **User, one click:** Print in the mode bar (tooltip "Print or save as PDF"), then "Save as PDF". The page size comes from `@page` (A4).
- **Agent:** when the user asks for the PDF, or it must be attached to a card or a message, or to check page breaks. Save it next to the HTML as `artifacts/documents/<slug>.pdf`, link it, and regenerate it after each edit so it never goes stale. `file://` is blocked in `playwright-cli`, so serve the file over a local HTTP server. Plain `playwright-cli pdf` renders US Letter, so use run-code:

  ```sh
  playwright-cli -s=doc goto http://127.0.0.1:<port>/<slug>.html
  playwright-cli -s=doc run-code "async page => { await page.pdf({ path: '<out>.pdf', preferCSSPageSize: true, printBackground: true }); return 'ok'; }"
  grep -a -o "MediaBox \[[^]]*\]" <out>.pdf | sort | uniq -c   # A4 is about 595 x 842
  ```

  Close the session and stop the server afterwards.

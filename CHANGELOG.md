# Changelog

## v6.3.0 — 2026-12-12
### YNAB paycheck breakdown export
- **Download PDF** and **Download CSV** buttons on the Paychecks screen, in the YNAB setup guide window, and in ☰ Menu. They export the selected month as `ynab-paycheck-breakdown-YYYY-MM.pdf` / `.csv`.
- The PDF has a header (month, partners, paycheck amounts, carry-over), an instruction block for an AI assistant connected to YNAB, and a summary. It then has one section per paycheck, with a table grouped by YNAB category group: Category Group | Category | Owner | Amount to assign. Split bills show only that paycheck's half in each section. Each group has a subtotal, and each paycheck shows its total assigned and what is left (or how much it is over). The month's unassigned amount is labeled, and an appendix repeats the rows as CSV lines.
- The CSV has one `assign` row per paycheck and category, plus subtotal, paycheck and month total rows, with notes for split bills and repeated category names.
- The PDF is written by a small built-in PDF writer (Helvetica/Helvetica-Bold/Courier, WinAnsi). It handles multiple pages, repeated headers on continued pages, wrapped long names and page numbers. No libraries, no network; works from `file://` and GitHub Pages.
- New tests: `tests/export.js`.

## v6.2.0 — 2026-10-20
### Paycheck balancing (Paychecks screen)
- **⇄ flip button** on every bill moves it to the other paycheck in one tap. **÷** splits a single bill 50/50; on a split bill, **⤓n** puts the whole bill on that paycheck.
- **Drag and drop between the PC #1 and PC #2 cards**, using the existing Pointer Events engine, so mouse and touch both work. The target card is outlined in gold, a ghost follows the pointer, and the page auto-scrolls. Dropping either half of a split bill onto a paycheck moves the whole bill there.
- **Split halves can be edited on the paycheck screen.** Changing one half sets the other, so `pc1amt + pc2amt = amt` always holds.
- One shared function, `setItemPc()`, changes the classification for the ⇄/÷/⤓ buttons, drag and drop, Suggest balance and the bucket-page Paycheck dropdown. Every view reads the same `pc`/`pc1amt`/`pc2amt` fields, so a change shows up everywhere.
- **Checklist ticks follow the bill:**
  - moving a bill to the other paycheck clears only that bill's tick;
  - splitting a bill keeps the tick on its original paycheck's half;
  - moving a split bill onto one paycheck keeps that paycheck's half's tick.

  Other bills' ticks are never touched.
- **Balance bar:** live assigned total against each paycheck's amount (carry-over counts toward PC #1), what's left or how much it's over, the difference between the two leftovers, and **⚖ Balanced** when they're within $1 and neither paycheck is over. Each paycheck card has a fill meter, red when over.
- **✨ Suggest balance:** a greedy search over single moves and pair swaps of non-split bills, minimising the leftover difference. Results appear as a **preview** with a checkbox per move; nothing changes until you click **Apply selected**. Any manual change discards a stale preview.
- New tests: `tests/pc.js` (desktop mouse and phone touch) and paycheck unit tests in `tests/unit.js`.

## v6.1.0 — 2026-10-19
### Partner columns
- Each category now shows **Partner 1 | Partner 2 | Shared** as side-by-side columns, each with its own subtotal and item count. Empty columns read "drop here or add".
- **"+ Add bill" in a column sets the owner.** The per-row owner dropdown was removed; the column is the owner.
- Responsive: three columns on desktop. At ≤1100 px, the two partners stay side by side with Shared full-width below. At ≤640 px, all three stack.
### Drag and drop is back (Pointer Events, so touch works too)
- Drag a bill by its ⠿ handle to:
  - reorder it within a column;
  - move it to the other partner or to Shared (changes the owner);
  - move it to another category;
  - move it to another bucket, by dropping on Needs / Savings / Wants in the sidebar or bottom bar.
- While dragging, a floating ghost shows the bill, the drop target is outlined in gold, a gold line marks the insertion point, and the page auto-scrolls near the edges. Esc or pointer-cancel aborts. The click that follows a drop is swallowed so it doesn't trigger a button.
- A new pure function, `moveItem()`, does every move: drag, the ↑/↓ buttons, and the ⇄ menu. It keeps item ids and checklist ticks, and refuses an invalid owner or target.
- Keyboard fallback is kept but made visually secondary (dimmed until hover or focus):
  - ↑/↓ now reorder within the bill's own column;
  - the ⇄ menu now offers *bucket › category › owner*.
### Housekeeping
- Item rows were redesigned as compact cards: handle, name and amount on the first line; paycheck or split, yearly amount and %, and actions on the second.
- Public docs no longer contain household names, amounts or PIN details.
- New tests: `tests/dnd.js` covers columns, mouse drag, and touch drag on a phone viewport.

## v6.0.0 — 2026-10-19
### Security and login
- New **multi-user local login**: each user has a username and a 4–8 digit passcode.
- The passcode goes through **PBKDF2-SHA-256 (600k iterations, 16-byte random salt)**. Only a salted verifier hash is stored; the passcode is never stored.
- Each user's data file (`<username>-budget-data.json`) is **encrypted with AES-256-GCM**, using a key derived from the passcode. A fresh IV is used for every save, and the AAD binds the file to its user.
- A "no recovery" warning must be acknowledged before a user is created. **Export backup (unencrypted JSON)** is available while signed in.
- **Lock** button, Ctrl+L, and **auto-lock** after inactivity (Off/5/15/30/60 min). Locking clears the key and the decrypted data from memory.
- Brute-force throttling: after 5 failed sign-ins, sign-in is blocked for 30 s, and the wait doubles with each further failure.
- **Change passcode** re-encrypts the data with a new salt.
- Removed the hardcoded default PIN, the djb2 PIN hash, and the `sessionStorage` sign-in bypass.
- All rendering uses escaped HTML and event delegation (no inline handlers built from data). A strict CSP blocks all network access.
- Removed Google Fonts; the app is now fully offline.

### Storage
- An encrypted copy is always auto-saved to IndexedDB. When a file is linked, it is also written through the File System Access API, with 3 retries for cloud-sync locks.
- Without the File System Access API (Firefox/Safari), the app works from browser storage, and **Download encrypted data file** / **Import / open file** move data in and out.
- On sign-in, the newer of file and browser copy is used.
- "Re-connect file" button appears when file permission lapses. "Save data file to a new location…" is in the Menu.

### Migration
- **Import** accepts v5 plain JSON (with account picker), v6 plain backups and v6 encrypted files. The source file is never modified.
- Import normalises each month and logs every repair:
  - removes stale checklist ticks ;
  - fills missing owners ;
  - deduplicates item ids;
  - fixes invalid `pc` values;
  - adds missing buckets.

### Month rollover
- Moving to a missing month copies the latest earlier month's structure (ids kept) and resets checklists. An existing month is never overwritten.
- **Carry-over offer** for the previous month's unassigned amount, shown as a visible Income + Carry-over = Available line.
- Months before your first budget are not auto-created; an empty state offers copy, blank or jump.
- Removed v5's hardcoded per-user template, which filled missing months and was used by Reset.

### Budget and UI
- **Unassigned/over-assigned pill** in the header on every screen, plus KPI cards for Income / Carry-over / Assigned / Unassigned / Savings rate.
- **Split items:** editing one half sets the other; changing the monthly amount rescales the split; mismatches show inline with a **Fix** button.
- Split items have **separate checklist ticks per paycheck**.
- Income edits split evenly to the cent (PC1+PC2 always equals income). Income can be 0. Paycheck edits update income.
- **Data health** page with a nav badge:
  - true duplicates (same name and owner);
  - same-name per-partner pairs, shown as info only, with Remove buttons;
  - split mismatches, paychecks ≠ income, allocation ≠ 100%;
  - a totals check and the import log.
- Real, labelled inputs replace click-to-edit spans.
- Keyboard-accessible reordering (↑/↓) and "move to category" replace mouse-only drag-and-drop. Deleting an item now asks for confirmation.
- Collapsible categories with per-owner subtotals and empty states.
- **Responsive layout:** a bottom tab bar under 860 px and stacked item rows. Tested at 390 px with no horizontal overflow.
- **Accessibility:** WCAG-AA muted colour, focus rings, `aria-live` save status and toasts, `aria-current` nav, labelled controls, and reduced-motion support.
- Screen subtitles show the real allocation instead of the hardcoded "75%".
- **CSV export** adds Owner, PC1 and PC2 columns plus totals rows, and guards against formula injection.
- **YNAB guide** shows unassigned, carry-over and paycheck sums. If pop-ups are blocked, it downloads as an HTML file.

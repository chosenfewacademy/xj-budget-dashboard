# Budget Dashboard v6

A single-file household budget app for two partners. Plain HTML, CSS and JS: **no server, no npm, no build step, no network.** Open `Budget_Dashboard_v6.html` from disk in Chrome or Edge on your PC.

## Features
- **Buckets → categories → items** for Needs, Savings and Wants. Each item has a paycheck (PC #1, PC #2 or **Split**), a monthly amount, and the annual amount and % of income worked out for you.
- **Partner columns.** Inside every category, Partner 1, Partner 2 and **Shared** bills sit in three side-by-side columns, each with its own subtotal and count.
  - "+ Add bill" at the bottom of a column creates the bill with that owner.
  - On tablets (≤1100 px) the two partner columns stay side by side and Shared spans the full width underneath.
  - On phones (≤640 px) the three columns stack.
- **Drag and drop (mouse, pen and touch).** Grab a bill by its **⠿** handle and drop it:
  - higher or lower in the same column, to reorder;
  - in the other partner's or the Shared column, which changes the owner;
  - in any other category's column on the page;
  - on **Needs / Savings / Wants** in the sidebar (or the bottom bar on phones), which moves it to that bucket's first category and keeps the owner.

  While you drag, the target column is outlined in gold, a gold line marks where the bill will land, and the page scrolls when you drag near the top or bottom edge. Esc cancels.
  - Drag uses Pointer Events, not HTML5 drag and drop, so it works on phones.
  - Keyboard fallback: the small ↑/↓ buttons, plus the ⇄ "move to category › owner" menu, on each bill. They brighten on hover or focus.
- **Split validation.** Editing one half of a split sets the other half, so PC1 + PC2 always equals the monthly amount. Changing the monthly amount rescales the split. Mismatches from older data are flagged and have a one-click **Fix**.
- **Unassigned dollars are always visible.** A pill in the header reads "$120.00 unassigned", "✓ Every dollar assigned" or "$X over-assigned". KPI cards and each paycheck card also show what is left.
- **Paycheck split view with checklists.** Progress and Check all / Uncheck all are per paycheck. Each half of a split item has its own tick.
- **Paycheck balancing** (Paychecks screen). Each bill's paycheck setting (`pc` = 1, 2 or `"split"`) is the same data the bucket pages show, so every change here appears there too.
  - **⇄** moves a bill to the other paycheck in one tap. **÷** splits it 50/50; you can then edit either half and the other half adjusts, so PC1 + PC2 always equals the bill amount. On a split bill, **⤓n** puts the whole bill on that paycheck.
  - **Drag ⠿** a bill to the other paycheck's card (mouse or touch, with auto-scroll on phones). Dropping either half of a split bill on a paycheck moves the whole bill to that paycheck.
  - A **balance bar** shows each paycheck's assigned total against its amount, what's left over (or how much it's over), and the **difference between the two leftovers**. It turns into **⚖ Balanced** when they're within $1 and neither paycheck is over. Each card also has a fill meter.
  - **✨ Suggest balance** looks for bill moves (single moves and swaps of non-split bills) that bring the leftovers closest together. It shows them as a **preview** with a checkbox per move. Nothing changes until you click **Apply selected**.
  - Checklist ticks when a bill changes paycheck:
    - moving a bill to the other paycheck clears its tick (it hasn't been budgeted from that paycheck yet);
    - splitting a bill keeps the tick on the half for its original paycheck;
    - moving a split bill onto one paycheck keeps that paycheck's half's tick.

    Other bills' ticks are never touched.
- **Allocation framework** with presets (75·15·10, 50·30·20 …), live dollar targets and bucket-vs-target bars.
- **Data health page.** Flags true duplicates, same-name per-partner pairs, split mismatches, paychecks ≠ income and allocation ≠ 100%. It also lists every repair made automatically at import.
- **Month rollover with optional carry-over** (see below).
- **Exports:** YNAB setup guide (printable), **YNAB paycheck breakdown as PDF or CSV** (see below), CSV, unencrypted JSON backup, encrypted data file.
- **Multi-user local login.** Each user has a 4–8 digit passcode and an **AES-GCM encrypted** data file.
- **Lock** button, Ctrl+L, and auto-lock after 5/15/30/60 minutes of inactivity (default 15).
- **Responsive.** On screens under 860 px the sidebar becomes a bottom tab bar and tables stack. Inputs are labelled and keyboard-operable, contrast meets AA, and status messages are announced through `aria-live`.

## Getting started (Windows)
1. Put `Budget_Dashboard_v6.html` somewhere permanent, e.g. `Documents\Budget\`.
2. Double-click it, or right-click → Open with → Chrome / Edge. The address bar shows `file:///C:/…`, which is expected.
3. **First run, migrating from v5:**
   1. Go to **Import / open file** and choose your old v5 data file .
   2. Pick the account (Alex Doe), choose a username (e.g. `alex`) and a new 4–8 digit passcode, and tick the warning.
   3. Click **Import into new user**. Chrome asks where to save the new encrypted file; the suggested name is `alex-budget-data.json`.

   The old file is never modified. The old v5 PIN is discarded. Automatic repairs (stale checklist ticks, missing owners) are listed under **Health**.
4. **First run, new user:** go to **New user** and enter a username, a display name and a passcode (twice). Then choose where to save `<username>-budget-data.json`.
5. **Later:** pick your user on the sign-in screen and enter your passcode. Chrome may ask once per session to allow editing the data file; click **Allow**/**Edit files**.

> ⚠️ **There is no passcode recovery.** The file is encrypted with a key derived from your passcode. If you forget it, the data cannot be opened by anyone. While signed in, use **Menu → Export backup (unencrypted JSON)** now and then, and store that file somewhere safe. Anyone who has the backup can read it.

### Moving to another PC or browser
Copy your `<username>-budget-data.json` across. On the new machine, open the app, go to **Import / open file**, choose the file and enter the passcode. You can then keep saving to that same file.

### Browsers without the File System Access API (Firefox, Safari, some locked-down setups)
The app still works:
- Data is auto-saved, **encrypted**, in the browser's IndexedDB. The status reads "Saved in browser".
- Use **Menu → Download encrypted data file** to keep a copy on disk. To restore it, use **Import / open file**.
- Clearing site data or browser storage deletes the browser copy, so download the file regularly.

## YNAB paycheck breakdown (PDF / CSV)
For handing to an AI assistant such as ChatGPT connected to YNAB, so it can assign money from Ready to Assign one paycheck at a time.
- **Where:** **Download PDF** and **Download CSV** buttons are on the **Paychecks** screen, in the **YNAB setup guide** window (top right), and in **☰ Menu**. They export the month currently selected.
- **File names:** `ynab-paycheck-breakdown-YYYY-MM.pdf` / `.csv`, e.g. `…-2026-10.pdf` for October 2026.
- **PDF contents:**
  - a header with the month, both partner names and each paycheck amount (plus any carry-over);
  - an instruction block for the AI: when Paycheck N arrives in YNAB as Ready to Assign, assign these exact amounts to these categories; category names match YNAB exactly; do not assign more than the paycheck amount;
  - a summary table: for each paycheck, its amount, assigned total, left over and status;
  - one section per paycheck, Paycheck 1 then Paycheck 2. Each is a table grouped by YNAB category group (named `[N]`/`[S]`/`[W]` + group, as in the setup guide), with the columns Category Group | Category | Owner | Amount to assign. A bill split across both paychecks appears in both sections, marked "(split half)", with only that paycheck's half;
  - a subtotal per group, the total assigned from the paycheck, the paycheck amount, and **LEFT ON PAYCHECK N** (or how much it is over);
  - the month's unassigned (or over-assigned) amount, and carry-over when present;
  - an appendix with the same rows as plain CSV lines.
- If the same category name appears more than once in a group (e.g. one copy per partner), the Owner column and a CSV note tell them apart.
- **CSV columns:** `row_type, month, paycheck, category_group, category, owner, amount_to_assign, split_bill, monthly_amount, note`. `row_type` is `assign` for category rows, plus `group_subtotal`, `paycheck_amount`, `carry_over`, `paycheck_assigned`, `paycheck_left`/`paycheck_over`, and the month totals (`month_income`, `month_carry_over`, `month_assigned`, `month_unassigned`).
- The PDF is generated in the browser by a small built-in writer (standard Helvetica fonts). It works offline from `file://` and on GitHub Pages, with no libraries and no network. The guide's old **Print** button is still there.

## Month rollover
- Use ‹ › to move between months. The app opens on the current calendar month.
- **Moving to a month that doesn't exist yet** (with an earlier month on file) creates it automatically by copying the **latest earlier month**. Income, paychecks, allocation, partners, buckets, categories and items are all copied. **Item ids are kept**, so the same bill can be traced across months. **Paycheck checklists are reset.**
- **An existing month is never overwritten.** Rollover only fills gaps.
- **Carry-over offer.** If the previous month had unassigned money (e.g. October's $120.00), the new month shows a banner: *Carry over $120.00* or *No thanks*. Accepting adds a visible **Carry-over** line (Income + Carry-over = Available). It is added to Paycheck #1's remaining amount and can be removed later. Because the app is a *plan*, not a transaction tracker, it only knows about *planned-but-unassigned* money. Accept only if that money is really still in your account.
- Moving to a month **before your first budget** creates nothing. You get the choice of *Copy structure from …*, *Start blank*, or *Go to first month*.

## Data format

### Month keys
`"YYYY_M"`, where **M is 0-based** (JavaScript `getMonth()`): `2026_0` = January 2026, `2026_9` = **October 2026**, `2026_10` = November 2026. This is the same scheme v5 used, so v5 files import unchanged.

### Encrypted file on disk (`<username>-budget-data.json`)
```json
{
  "format": "xj-budget-encrypted",
  "version": 1,
  "user": "alex",
  "savedAt": "2026-10-19T23:13:56.036Z",
  "kdf":    { "name": "PBKDF2", "hash": "SHA-256", "iterations": 600000, "salt": "<base64, 16 bytes>" },
  "cipher": { "name": "AES-GCM", "iv": "<base64, 12 bytes>", "aad": "format:user" },
  "ciphertext": "<base64 of AES-256-GCM(JSON of the plain document below)>"
}
```
- **Key derivation:** PBKDF2-SHA-256(passcode, salt, 600,000 iterations) → 512 bits.
  - Bytes 0–31 are the AES-256-GCM key. It is held in memory only while you're signed in, and is non-extractable.
  - Bytes 32–63 are hashed with SHA-256 to make the **login verifier**. Only the verifier and the salt are stored, in the browser's IndexedDB. The passcode itself is never stored.
- **Encryption:** each save uses a fresh random 96-bit IV. The AAD is `"xj-budget-encrypted:" + user`, so a file can't be quietly relabelled as another user's.
- **Browser registry** (IndexedDB `budget_dashboard_v6`, store `users`) holds, per user: `username`, `displayName`, `salt`, `iter`, `verifier`, the file handle, `fileName`, an **encrypted** cached copy (`cache`), `autoLock`, and the failed-attempt counter and lockout. After 5 wrong passcodes, sign-in is blocked for 30 s, and the wait doubles with each further failure.

### Plain document (inside the ciphertext, and in "Export backup")
```json
{
  "format": "xj-budget-plain",
  "version": 6,
  "userId": "alex",
  "displayName": "Alex Doe",
  "lastSaved": "…",
  "months": { "2026_9": { /* Month */ } },
  "importLog": { "at": "…", "from": "v5", "sourceAccount": "old_account_id", "fixes": ["…"] }
}
```
The exported backup also contains `accounts` (without PIN hashes) and `budgets: { "<username>": months }`, a v5-shaped copy of the same months. The **Import** tab accepts v5 files, v6 plain backups and v6 encrypted files.

### Month
```json
{
  "partners": { "p1": "Alex", "p2": "Sam" },
  "income": 7600, "paycheck1": 3800, "paycheck2": 3800,
  "alloc": { "needs": 75, "savings": 15, "wants": 10 },
  "pcChecked": { "rent": true, "u123@1": true },
  "carryover": { "from": "2026_9", "amt": 120.00, "applied": true, "decided": true },
  "rolledFrom": "2026_9", "createdAt": "…", "rolloverSeen": true,
  "buckets": [
    { "id": "needs", "label": "Needs / Essentials", "color": "#10d98c",
      "groups": [ { "id": "housing", "label": "Housing",
        "items": [ { "id": "rent", "label": "Rent", "amt": 2100, "pc": "split", "pc1amt": 1000, "pc2amt": 1100, "owner": "shared" } ] } ] }
  ]
}
```
- `pc`: `1`, `2` or `"split"`. For `"split"`, `pc1amt + pc2amt` must equal `amt`; the UI enforces this.
- `owner`: `"p1"`, `"p2"` or `"shared"`.
- `pcChecked` keys: the item id for single-paycheck items; `"<id>@1"` / `"<id>@2"` for each half of a split item.
- `carryover`, `rolledFrom`, `createdAt` and `rolloverSeen` are optional and only appear on months created by rollover.

## Testing (developer)
`tests/` contains the headless checks that were run: Playwright with system Chrome, loading the page from `file://`.
- `unit.js` covers rollover, never-overwrite, carry-over maths and split detection. It expects the first script section extracted to a `.js` file; see the comment in the file.
- `test.js fsa|nofsa` is the end-to-end run, with the file picker mocked by the Origin Private File System, or with no File System Access API.
- `open.js` opens an encrypted file in a fresh browser profile.
- `pc.js` covers paycheck balancing: moving bills with the ⇄ button, mouse drag and touch drag; the bucket pages updating; live totals and remaining; split, editing a half and dropping a split; tick handling; Suggest balance as preview then apply; persistence.
- `dnd.js` covers the partner columns and drag and drop: desktop mouse (reorder, partner → partner, category → category, drop on a sidebar bucket, Esc cancel, add-in-column, keyboard fallback, persistence after lock/unlock) and touch on a 390 px phone via CDP touch events.

- `export.js` covers the v6.3 YNAB paycheck breakdown export: PDF download and validity (checked with `pdftotext`/`pdfinfo`), totals and leftovers matching the Paychecks screen, split halves, July same-name per-partner items, carry-over, a 12-page case with long names, CSV contents matching the PDF, the buttons in the guide window and Menu, and the phone layout.

The tests need `npm i playwright-core` in a scratch folder. The app itself needs nothing installed.

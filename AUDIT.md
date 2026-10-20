# Audit — Xavier_Budget_Dashboard_v5.html + xj-budget-data.json

Audited 2026-10-19. The original v5 files were not changed. Severity: **H** high, **M** medium, **L** low.

## A. Security and privacy
| # | Sev | Finding |
|---|-----|---------|
| A1 | H | **The PIN hash is not secure.** `hashPin()` is unsalted djb2 written in base-36. All 10,000 4-digit PINs can be tried in microseconds. Xavier's stored hash equals `hashPin('<redacted>')`. |
| A2 | H | **A default PIN is in the source.** `handleCreateNew()` seeds `xavier_johnson` with PIN `<redacted>`, and anyone who reads the HTML can see it. |
| A3 | H | **The data file is plain JSON.** Anyone with access to the disk or cloud-sync folder can read the full budget, with or without the PIN. The PIN only gates the UI. |
| A4 | M | **The session skips the PIN.** `sessionStorage.xjb_session` holds only the user id. Reloading the tab, or setting that key by hand, opens the app with no PIN. There is no lock or auto-lock, only "Sign out". |
| A5 | M | **Data is put straight into HTML and handlers.** `esc()` does not escape quotes, and ids and labels are placed inside `onclick="…('${id}')"` strings. A crafted data file could inject script (XSS). |
| A6 | L | No brute-force throttling on PIN entry. |
| A7 | L | Google Fonts loads over the network, so the app is not fully offline. Each launch also reveals usage to a third party. |

## B. Bugs
| # | Sev | Finding |
|---|-----|---------|
| B1 | H | **Missing months are filled with a hardcoded template.** `loadCurrentMonth()` inserts `xavierBudget()`, a stale June template with income 7600 and different items, for *any* missing month. It does not copy the previous month. `chgMonth()` then writes it to disk at once, so just browsing forward or backward permanently adds junk months. |
| B2 | H | **"Reset month" replaces real data with that same hardcoded template.** |
| B3 | M | **Month keys are 0-based (`getMonth()`), but the README says `YYYY_M` without saying so.** `2026_9` = **October**, `2026_6` = **July**. The file holds June–October 2026 (`2026_5`…`2026_9`). Anyone editing the JSON by hand would read them as May–September. |
| B4 | M | **Changing the monthly amount of a split item does not update `pc1amt`/`pc2amt`.** The split goes out of balance without notice, and the paycheck view and totals then use the stale split amounts. |
| B5 | M | **Split validation only shows a red message.** PC1/PC2 inputs accept any value, there is no one-click fix, and the overview and paycheck totals do not flag the mismatch. |
| B6 | M | **`editInc()` uses `Math.round` on each half.** An odd income (e.g. 7601) gives PC1+PC2 ≠ income. Income can't be set to 0 (`v>0`). |
| B7 | M | **Checklist ticks are keyed by item id only.** For a split item, ticking it under PC1 also ticks it under PC2. Deleted items leave stale ticks behind. |
| B8 | L | `editPcInc` has no Escape handling. `pinPress` caps PINs at 4 digits. |
| B9 | L | CSV export writes `PC #split` and has no owner or split columns. |
| B10 | L | Screen subtitles hardcode "75% / 15% / 10%" even when the allocation is different. |
| B11 | L | The browser check blocks the app entirely when the File System Access API is missing. There is no fallback. |
| B12 | L | Every keystroke-level mutation triggers a full re-render and a full file write. This is acceptable but heavy. |

## C. Data integrity (xj-budget-data.json)
| # | Sev | Finding |
|---|-----|---------|
| C1 | M | **`2026_6` (July) has 11 item names that appear twice in the same category.** Tolls, Tags, Car Maintenance, Gasoline, Car Insurance, Eating Out (95 / 100), Personal Hygiene, Personal Needs (100 / 92), Planet Fitness (35 / 30), Spotify, iCloud Storage. **In every pair one copy is owner `p1` and the other `p2`**, usually on the other paycheck. Item ids are all unique. July is also the only month whose total is exactly $8,000.00, matching its $8,000 income. These look like deliberate per-partner copies, not accidental duplicates, but the UI gave no hint either way. v6 lists them as "same name for both partners" with a Remove button and does not count them as errors. True duplicates (same name *and* same owner) are flagged as errors; there are none in the file. |
| C2 | M | **`2026_6.pcChecked` has 9 ticks for item ids that no longer exist** (orphans). Its 83 ticks therefore overstate progress. v6 removes them on import and records this in the import log. |
| C3 | L | **`2026_5` (June) has 54 items with no `owner`.** v5 showed them as P1 only at render time. v6 sets them to `p1` on import and records it. |
| C4 | L | **`2026_7`, `2026_8` and `2026_9` are byte-identical copies of `2026_5` apart from owners.** Each has $237.15 unassigned (7,600 − 7,362.85), and that amount was never shown anywhere. |
| C5 | OK | No split items in the file, so no PC1+PC2 mismatches. Every `alloc` totals 100%. In every month PC1+PC2 = income. |
| C6 | L | `accounts[].pinHash` is the weak hash from A1. v6 does not import it. |

> **About "July shows $237.15 unassigned":** with v5's 0-based keys, July is `2026_6`, which has **$0.00** unassigned (8,000 income, 8,000 assigned, including the C1 pairs). The **$237.15** appears in `2026_5` / `2026_7` / `2026_8` / `2026_9` = June, August, September and October. If you've been reading keys as 1-based, "2026_7" looks like July, which explains the mix-up. v6 keeps v5's 0-based keys so existing files open unchanged, and always shows month names in the UI.

## D. UI / UX and accessibility
| # | Sev | Finding |
|---|-----|---------|
| D1 | H | **Not responsive.** `html,body{overflow:hidden}`, a fixed 220px sidebar and wide tables, with only a print media query. It is unusable on a phone. |
| D2 | M | **Unassigned dollars are not shown.** There is only "Monthly Surplus" on the overview card. No header indicator shows how much is left to assign. |
| D3 | M | **Click-to-edit spans replace inputs.** These spans are not focusable, have no labels, and screen readers can't use them. Drag-and-drop is the only way to reorder or move items, so keyboard users can't do either. |
| D4 | M | **Contrast is low.** `--muted:#4a5c7a` on `#07090f` is about 2.6:1, below WCAG AA. |
| D5 | M | No empty states for an empty category or month, and nothing explains which months exist. |
| D6 | L | The delete-item button deletes instantly with no confirm. Deleting a category does confirm. |
| D7 | L | Toasts and save status are not announced to assistive tech (no `aria-live`). |
| D8 | L | The YNAB guide uses `window.open` + `document.write`. If pop-ups are blocked, nothing happens apart from a toast. |

# Audit — Budget Dashboard v5 (single-file app) and its data file

Audited 2026-10-19. The original v5 files were not changed. Severity: **H** high, **M** medium, **L** low.

## A. Security and privacy
| # | Sev | Finding |
|---|-----|---------|
| A1 | H | **The PIN hash is not secure.** `hashPin()` is unsalted djb2 written in base-36. All 10,000 4-digit PINs can be tried in microseconds. The real account's stored hash reverses instantly to its PIN. |
| A2 | H | **A default PIN is in the source.** `handleCreateNew()` seeds the first account with PIN `<redacted>`, and anyone who reads the HTML can see it. |
| A3 | H | **The data file is plain JSON.** Anyone with access to the disk or cloud-sync folder can read the full budget, with or without the PIN. The PIN only gates the UI. |
| A4 | M | **The session skips the PIN.** `sessionStorage.xjb_session` holds only the user id. Reloading the tab, or setting that key by hand, opens the app with no PIN. There is no lock or auto-lock, only "Sign out". |
| A5 | M | **Data is put straight into HTML and handlers.** `esc()` does not escape quotes, and ids and labels are placed inside `onclick="…('${id}')"` strings. A crafted data file could inject script (XSS). |
| A6 | L | No brute-force throttling on PIN entry. |
| A7 | L | Google Fonts loads over the network, so the app is not fully offline. Each launch also reveals usage to a third party. |

## B. Bugs
| # | Sev | Finding |
|---|-----|---------|
| B1 | H | **Missing months are filled with a hardcoded template.** `loadCurrentMonth()` inserts a hardcoded per-user template (stale income and items) for *any* missing month. It does not copy the previous month. `chgMonth()` then writes it to disk at once, so just browsing forward or backward permanently adds junk months. |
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

## C. Data integrity (private household data file — specifics withheld)
The audit ran against a real household file, which is **not** published. Below are the kinds of problems found, without the data itself.
| # | Sev | Finding |
|---|-----|---------|
| C1 | M | **One month repeats several item names inside the same category.** In every pair, one copy is owned by `p1` and the other by `p2`, usually on the other paycheck. Item ids are all unique, and that month's total exactly matches its income. These look like deliberate per-partner copies, but v5 gave no hint either way. v6 lists them as "same name for both partners" (info only, each with a Remove button). True duplicates (same name **and** same owner) are flagged as errors. |
| C2 | M | **One month's `pcChecked` has ticks for item ids that no longer exist**, so its checklist progress was overstated. v6 removes these on import and logs it. |
| C3 | L | **One month has items with no `owner`.** v5 only assumed P1 at render time. v6 sets them to `p1` on import and logs it. |
| C4 | L | **Several months are identical copies of an earlier month**, each with an unassigned remainder that v5 never showed. |
| C5 | OK | No split items, so no PC1+PC2 mismatches. Every `alloc` totals 100%. In every month PC1+PC2 = income. |
| C6 | L | `accounts[].pinHash` uses the weak hash from A1. v6 does not import it. |

> **Month keys are 0-based** (`YYYY_M`, M = JavaScript `getMonth()`), so `2026_6` is **July**, not June. Reading the keys as 1-based shifts every month by one, which explains "the wrong month shows the unassigned amount". v6 keeps 0-based keys for compatibility and always shows month names.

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

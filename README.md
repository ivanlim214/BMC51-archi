# BMC51 Block 98A — TAKT Plan App

> A self-contained, single-file web application for managing and visualising the Architectural Phase 1 construction TAKT schedule. No installation, no server, no internet required — open the HTML file in any modern browser.

---

## Project Overview

| Field | Detail |
|---|---|
| **Project** | BMC51 Block 98A — Architectural Phase 1 |
| **Floors** | 3rd Storey to 45th Storey (41 floors) |
| **Trades** | 15 architectural trades |
| **Tasks** | 602 floor-level work packages |
| **Date Range** | May 2025 → September 2027 |
| **Schedule Revision** | R4 |
| **Baseline Date** | 31 March 2026 |

---

## Quick Start

1. Download **`BMC51_Takt_Plan_App.html`**
2. Double-click to open in Chrome or Edge
3. All data loads instantly — no setup needed

> **Tip:** Works fully offline. Copy to a USB drive or shared folder and open directly.

---

## Features

### 7 Built-in Views

| Tab | What it shows |
|---|---|
| **Swim Lanes** | Gantt chart by storey — all trades per floor on a timeline |
| **By Trade** | Gantt chart by trade — one trade across all floors |
| **Line of Balance** | Diagonal flow chart with congestion heatmap and daily histogram |
| **Trade Schedule** | Sortable, searchable table of all 602 tasks |
| **Trade Movement** | Horizontal timeline showing active periods and idle gaps per trade |
| **Schedule View** | Matrix grid (floors × trades) with start/end dates and day variance |
| **Report** | Management dashboards: Work Done, Delays, Work To Do |

### Progress Tracking

- Click any bar or cell to open the **Edit Panel**
- Set `%` complete via slider, quick buttons, or days-done entry
- Status is derived solely from recorded `%` — no assumptions from dates
- Status types: `Complete` · `In Progress` · `Overdue` · `Planned`

### Congestion Analysis (Line of Balance)

- Heatmap strips on each floor row show concurrent trade count (colour scale 1–10)
- Daily histogram below the date header shows peak concurrency across the project
- Hover tooltips list which other trades share the same floor on any given day

### Idle Time Visibility (Trade Movement)

- Red hatched bands show idle gaps between floors
- Gap duration labelled in days
- Label column shows each trade's total idle time and idle percentage

### Export & Import

| Export | Contents |
|---|---|
| **Main Export** (topbar) | 3 sheets: TAKT_SCHEDULE, TAKT_EDITS, SUMMARY |
| **Trade Schedule** | Trade-grouped task list with dates and status |
| **Schedule View** | Matrix format suitable for coordination meetings |
| **Report** | 6 sheets: Work Done, Delays, Next 1/2/4/6 Weeks |

Import the `TAKT_EDITS` sheet to restore progress in a future session.

---

## Trades (Construction Sequence)

1. Ceiling Skimming — Toilet, Yard & Kitchen
2. M&E Electrical Conceal Works
3. Copper Pipe Installation & Hydrostatic Testing
4. Façade Joint Waterproofing
5. Sanitary Pipe Installation
6. LPCP Wall Installation
7. Wall Levels Pegs including Kitchen
8. Main Entrance Door Frame Installation
9. Bi-Fold Door & Window Frame Installation
10. Hacking and Structural Rectification
11. Waterproofing Works at Wet Area + Ponding Test
12. Floor & Wall Tile Installation — Kitchen & Services Yard
13. Sealer Coat Painting (1st Coat)
14. Floor Tile — Living Room & Bedroom
15. Metal Gate Installation

---

## Schedule Status (as at 31 March 2026)

```
Total tasks    602
──────────────────
Past end date  209   (overdue — no progress recorded yet)
Active now      11   (straddles today)
Future         382   (not yet started)
```

> All past tasks display as **Overdue** until progress is explicitly recorded via the Edit Panel. This is by design — the app never assumes completion from dates alone.

---

## How to Record Progress

Progress must be entered **floor by floor, trade by trade**:

1. Open any tab (Swim Lanes, Trade Movement, Trade Schedule, or Schedule View)
2. Click a task bar or row
3. Set `%` complete using the slider or quick-buttons (0 / 25 / 50 / 75 / 100%)
4. Optionally adjust start/end dates if actual differs from planned
5. Click **Save** — the chart updates immediately
6. When finished, click **Export** (topbar) to save your session

---

## File Structure

```
BMC51_Takt_Plan_App.html    ← Everything in one file (~380 KB)
BMC51_Takt_App_User_Guide.docx  ← Full user guide (Word format)
README.md                   ← This file
```

The HTML file embeds:
- All 602 task records (compact JSON)
- Congestion span data (83 spans across 41 floors)
- Daily histogram data (846 days)
- Pre-built Excel exports (base64-encoded)
- All rendering code (vanilla JS + Canvas API, no dependencies)

---

## Browser Compatibility

| Browser | Support |
|---|---|
| Chrome 90+ | ✅ Recommended |
| Edge 90+ | ✅ Full support |
| Firefox 88+ | ✅ Full support |
| Safari 14+ | ✅ Full support |
| Internet Explorer | ❌ Not supported |

---

## Technical Notes

- **No framework dependencies** — plain HTML, CSS, and JavaScript
- **Canvas API** used for Line of Balance, Trade Movement, and histogram rendering
- **SheetJS (xlsx)** loaded from CDN for Excel import parsing
- **All exports** are embedded as base64 blobs — no server required for download
- **State management** — all progress stored in a JS object (`EDITS`) in memory; export to persist

### Scroll Architecture (Line of Balance)

The LoB view uses three separate canvas elements to achieve frozen headers while scrolling:

```
lobHeaderCanvas   ← frozen date header (month/day labels)
lobHistCanvas     ← frozen histogram strip
lobCanvas         ← scrollable body (floor rows + trade lines)
```

Horizontal scroll is mirrored across all three via the `onLobScroll` handler.

---

## Data Source

Generated from: `20260330_BMC51_Archi_Schedule_98A_TAKT_R4.xlsx`  
Sheet: `BMC51 Archi Phase 1 -98A` (836 rows × 1159 columns)

Trade colours sourced from the `Trade Color Code` sheet in the same workbook.

---

## Updating the Schedule

If the underlying TAKT schedule is revised:

1. Generate a new app from the updated `.xlsx` source
2. Export your current `TAKT_EDITS` sheet before replacing the app file
3. Open the new app and use **Import** to load your saved progress

The app is generated from source data — it is not directly editable. Contact the project planning team to request a regenerated version.

---

## Licence

Internal project tool — BMC51 Block 98A Architectural Phase 1.  
Not for distribution outside the project team.

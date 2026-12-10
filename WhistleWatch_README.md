# WhistleWatch — User Guide
**A Basketball Officiating Call Charting Tool**

*Keep this open source tool up and bug free, buy me a coffee!* Venmo: **Ty-Barzak**

---

## Overview

WhistleWatch is a browser-based film breakdown tool for charting and evaluating officiating decisions in NCAAW basketball. Open the HTML file in any modern browser — no installation, no login, no internet required. Sign in to save your games in this browser (see Accounts & Saved Games below).

---

## Setup

Before logging calls, fill in the game header fields at the top of the page:

- **Date** — auto-fills to today, adjust as needed
- **Home Team / Away Team** — these names flow through to the log and sidebar automatically
- **Crew Chief, Ref 2, Ref 3** — entering names here populates the "Called By" dropdown and labels the per-ref stats in the sidebar

---

## Logging a Call

Use the **Log a Call** form to enter each play. Fill in as many fields as are relevant, then hit **+ Log**.

| Field | What to enter |
|---|---|
| **Period** | Q1–Q4, 1H or 2H (for halves), or OT1/OT2 |
| **Game Clock** | Time remaining, e.g. `4:22` |
| **Call Type** | See call type reference below |
| **On Team** | Which team the call was assessed against |
| **Called By** | Which official made the call, **Crew** if it was a crew decision, or left blank if unclear |
| **Position** | Where the official was on the floor — Lead, Center, or Trail |
| **Coverage** | Whether the play occurred in their Primary or Secondary coverage area |
| **Verdict** | Your evaluation of the call (see Verdict System below) |
| **Notes** | Player name, context, situation — anything useful for review |

Clock and Notes fields clear automatically after each entry. All other selections hold their last value so you can log quickly without resetting every field.

To remove a logged entry, click the **✕** button on the right side of any row.

---

## Call Type Reference

**Personal Fouls**
- Shooting Foul
- Player Control
- Ball Handler
- Illegal Screen
- Freedom of Movement
- Post Play (Defense)
- Rebounding

**Technical / Flagrant**
- Technical Foul
- Intentional Foul
- Flagrant 1
- Flagrant 2

**Violations**
- Traveling, Double Dribble, Carry / Palming
- Out of Bounds, Backcourt
- Lane Violation, Goaltending / Interference
- 3-Second, 5-Second, 10-Second
- Shot Clock Violation
- Kicking Violation

**Stoppages / Other**
- Held Ball, Team Timeout, Media Timeout
- Replay Review, Clock / Timing
- Other

---

## Verdict System

The Verdict field captures your assessment of each play. Four options:

| Code | Meaning |
|---|---|
| **CC** | Call Correct — a call was made and it was the right one |
| **NCC** | No Call Correct — nothing was called and that was correct |
| **CI** | Call Incorrect — a call was made but shouldn't have been |
| **NCI** | No Call Incorrect — something should have been called but wasn't |

Verdicts display inline in the log and tally live in the **Verdict Tracker** in the sidebar.

---

## Sidebar Stats

The sidebar updates in real time as calls are logged:

- **Team Fouls** — running foul totals per team; turns yellow at 3, red at 5+. Plays with a **NCC** or **NCI** verdict are *not* counted (no foul was actually called), but they still count toward every accuracy figure
- **Calls by Period** — breakdown by call category across Q1–Q4; 1H/2H and OT columns appear once you log calls in them (a game charted only in halves shows just 1H and 2H); the busiest period is highlighted in orange
- **Calls per Ref** — how many calls each official made
- **Calls by Position** — distribution across Lead, Center, and Trail
- **Calls by Coverage Area** — Primary vs. Secondary breakdown
- **Verdict Tracker** — live counts of CC, NCC, CI, and NCI

---

## Built-in Help

The **📖 How to Use** button, just left of **My Games** in the game bar, opens a one-page quick-start guide inside the tool (press Esc or click outside it to close).

---

## Accounts & Saved Games

WhistleWatch now asks you to sign in so you can chart a game in pieces and come back later.

- **First time:** choose **Create Account**, pick a username (2–24 characters) and a password (6+ characters).
- **Autosave:** every change is saved automatically a moment after you make it. The game bar under the header shows *Saving…* / *✓ Saved*. The **Save** button forces a save right now.
- **Name your game** in the Game field (or leave it blank and it names itself "Home vs Away — date").
- **My Games** lists everything you've saved. **Open** a game to pick up where you left off, or **Delete** one you no longer need. **New Game** starts a fresh chart (your current one is saved first).
- **Coming back later:** sign in again and you land on the game you were last working on. Tick **Keep me signed in on this device** to skip the sign-in next time.
- **Sign out** saves your work and clears the screen, so the next person on the computer sees nothing of yours.

**Important limits**

- Accounts and games are stored **in the browser you used, on that device**. They do not sync to other computers or phones, and clearing your browser data erases them.
- Passwords can't be recovered. If you forget yours, **Forgot password?** on the sign-in screen can only erase the account and its games.
- To protect against loss or to move to another device, use **My Games → Export Backup** (downloads a `.json` file) and **Import Backup** on the other device. Imported games are added alongside existing ones; nothing is overwritten.

## Exporting & Printing

At the bottom of the sidebar:

- **Print Sheet** — prints the **final report** in landscape at full page width:
  1. **Game Breakdown** (top of page 1) — team fouls, calls by position, calls by coverage area, the verdict tracker (with an accuracy % = CC + NCC out of graded plays), calls by period, and calls by type
  2. **Call Log** — every logged call, starting on its own page; long games continue onto more pages and rows are never split
  3. **Breakdown by Referee** (after the call log) — one block per official with their call categories, position, coverage area, verdicts and accuracy, and a list of the call types they made. Calls with no ref selected appear under *Unassigned*, and a final **Crew** block covers calls marked as crew decisions

  The report appears only on paper — the on-screen sidebar is unchanged. The entry form and game bar are left out, and everything prints black-on-white to save ink
- **Export CSV** — downloads a spreadsheet with every logged call and all field values, suitable for further analysis in Excel or Google Sheets
- **Clear Session** — wipes all logged calls and resets counters (prompts for confirmation first)

---

## Notes

- WhistleWatch runs entirely in the browser. Games are autosaved to your account in this browser; export a backup (and CSVs for analysis) if you need copies elsewhere.
- The file can be saved locally and reused for any game — just clear the session and update the header fields.

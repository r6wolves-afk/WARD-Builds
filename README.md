# WARD — Silent Zone (Playtest)

A tactical first-person extraction game. Drop into the Silent Zone, loot what you can, survive scavs and the infected, and reach a green-smoke extraction point.

> Built for the **ROG Xbox Ally** (handheld mode is the default) — also runs on any Windows 10/11 PC.

---

## Download

Go to **[Releases](../../releases)** and open the **newest** release.
Download **every file** in it into the **same folder**:

| File | What it is |
|---|---|
| `WARD_SilentZone.zip.001`, `.002`, `.003` … | The game, split into parts (GitHub limits files to 2 GB) |
| `JOIN_WARD.bat` | Joins the parts back into one zip |

> ⚠️ Make sure the names are **exactly** as above. Some browsers rename repeat downloads to things like `WARD_SilentZone.zip (1).001` — rename them back.

## Install

1. **Join** — double-click `JOIN_WARD.bat`.
   If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**.
   It creates `WARD_SilentZone.zip` in the same folder (takes a minute or two).
2. **Extract** — right-click `WARD_SilentZone.zip` → **Extract All…** → **Extract**.
3. **Play** — open the extracted folder and run **`ProjWard.exe`**.

You can delete the `.001/.002…` parts and the zip afterwards.

### Join manually (if the .bat doesn't work)
In File Explorer, open the download folder, click the address bar, type `cmd` and press **Enter**, then run (add every part you have, in order):
```
copy /b WARD_SilentZone.zip.001+WARD_SilentZone.zip.002+WARD_SilentZone.zip.003+WARD_SilentZone.zip.004+WARD_SilentZone.zip.005 WARD_SilentZone.zip
```
Type `dir` to see the exact file names if it says a file can't be found.

## First launch

- You'll see a **SILENT ZONE — LOADING** screen while shaders compile. The first launch takes the longest; later launches are faster.
- Needs ~**27 GB** free disk space while installing (parts + joined zip + extracted game). After deleting the parts and zip, the game uses ~**9 GB**.

---

## How to play

- You start with a pistol and no medkit — **find gear in crates and on bodies**.
- **Scavs** shoot back. **Zombies** react to noise.
- Reach a **green smoke** extraction point to **extract** → you can **Retry** or **Quit**.
- If you die, the same choice appears.

## Controls — Controller (Xbox / ROG Ally)

| Action | Button |
|---|---|
| Move / Look | Left stick / Right stick |
| Fire | RT |
| Aim down sights | LT |
| Jump / vault | A |
| Crouch | B |
| Reload (tap) / Interact & search (hold) | X |
| Switch weapon | Y |
| Sprint · Lean left while aiming | L3 |
| Lean right while aiming | R3 |
| Use medkit | LB |
| Check magazine | D-pad Down |
| Fire mode | D-pad Left |
| Weapon light/laser | D-pad Right |
| Inventory | View (two squares) |
| Pause menu | Menu (three lines) |

**Inventory (controller):**

| Action | Button |
|---|---|
| Move cursor | Right stick |
| Pick up / drop item | A (or hold A, move, release) |
| Item menu (Use / Discard) | Y, then **A** on the option |
| Put item back / close menu / close inventory | B |

**End screen:** A = Retry · B = Quit

## Controls — Keyboard & mouse

| Action | Key |
|---|---|
| Move / Look | WASD / Mouse |
| Fire / Aim | Left mouse / Right mouse |
| Inventory | Tab |
| Pause menu | Esc |
| Inventory items | Drag with left mouse · right-click for Use / Discard |
| End screen | Y = Retry · N = Quit |

The game is designed controller-first. Controller buttons can be remapped in **Pause menu → CONTROLS** (LB/RB switch tabs).

---

## Known issues / feedback

This is an early playtest build. If something breaks, note **what you were doing** and grab a photo/screenshot — Shipping builds don't write log files.


# Swim Race Analyser

A browser-based tool for analysing swimming race video frame by frame. Mark the start signal, each swimmer's take-off, splits, hand entries, breaths and kicks, and it calculates splits, speed, stroke rate, distance per cycle, breathing pattern, kick type and a performance rating for every lane.

It is a single, self-contained `index.html` file. There is no build step, no server code and no dependencies to install.

---

## Contents

1. [Quick start (run locally)](#quick-start-run-locally)
2. [Launch on GitHub Pages](#launch-on-github-pages)
3. [Updating the site](#updating-the-site)
4. [Using the analyser](#using-the-analyser)
5. [Keyboard shortcuts](#keyboard-shortcuts)
6. [What the statistics mean](#what-the-statistics-mean)
7. [CSV format](#csv-format)
8. [Privacy and data storage](#privacy-and-data-storage)
9. [Troubleshooting](#troubleshooting)

---

## Quick start (run locally)

1. Download `index.html`.
2. Double-click it to open it in Chrome, Edge, Firefox or Safari.

That's it. It works offline too; without an internet connection the page uses a system font in place of the Barlow web font.

---

## Launch on GitHub Pages

GitHub Pages hosts the file for free at an address like `https://<your-username>.github.io/<repo-name>/`.

> GitHub Pages is free for **public** repositories. Publishing from a **private** repository needs a paid plan (GitHub Pro, Team or Enterprise).

### Option A: in the browser (no Git needed)

1. Sign in at [github.com](https://github.com) and click **New repository** (the **+** menu, top right).
2. Name it, for example `swim-analyser`, set it to **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file** (or **Add file → Upload files**).
4. Drag in `index.html` and `README.md`, then click **Commit changes**.
5. Go to **Settings → Pages** (in the "Code and automation" section of the sidebar).
6. Under **Build and deployment → Source**, choose **Deploy from a branch**.
7. Under **Branch**, choose `main` and the folder `/ (root)`, then click **Save**.
8. Wait one to two minutes and refresh the Pages settings page. It will show **"Your site is live at …"** with the link.

### Option B: from the command line

```bash
# 1. Create an empty public repository on github.com called swim-analyser, then:
mkdir swim-analyser && cd swim-analyser
cp /path/to/index.html /path/to/README.md .
touch .nojekyll                      # optional: tells Pages to serve files as-is

git init
git add .
git commit -m "Add swim race analyser"
git branch -M main
git remote add origin https://github.com/<your-username>/swim-analyser.git
git push -u origin main
```

Then turn Pages on as in steps 5–8 above. If you use the GitHub CLI you can create and push in one step:

```bash
gh repo create swim-analyser --public --source=. --push
```

### Custom domain (optional)

In **Settings → Pages → Custom domain**, enter your domain (for example `swim.example.com`) and add a `CNAME` DNS record at your domain provider pointing to `<your-username>.github.io`. Tick **Enforce HTTPS** once it becomes available.

---

## Updating the site

Replace `index.html` in the repository (upload the new file in the browser, or commit and `git push`). GitHub republishes automatically within a minute or two. If you still see the old version, hard-refresh the page (`Ctrl+Shift+R`, or `Cmd+Shift+R` on a Mac).

---

## Using the analyser

The page opens with a sample race (3 swimmers, 100 m freestyle, 50 m pool) so you can explore the statistics. Click **Clear and start** to begin your own.

1. **Set up the race:** stroke, distance, pool length, split interval (5, 10, 25 or 50 m) and category.
2. **Enter swimmers:** one name per line in lane order (line 1 = lane 1, up to 8), then **Save names**.
3. **Load the video:** click **Load video** and choose a file. Set the **frame rate** to match your recording (24, 25, 30, 50 or 60 fps) so the frame numbers and times are accurate.
4. **Mark the start signal:** find the frame where the beep begins (listen for it) and press **G**.
5. **Mark each swimmer:** select the lane (**1–8**), then:
   - **S** on the frame the swimmer leaves the block (gives reaction time),
   - **Enter** each time the head reaches the next distance marker, and at each wall touch,
   - **L / R** on each hand entry (breaststroke and butterfly: each arm pull),
   - **B** on each breath and **K** on each kick.
6. **Read the results** in the Statistics tabs: Splits, Speed, Strokes, Breathing and kick, Performance and Data.

You don't need to mark every stroke or kick: short bursts are enough. Rates come from the typical gap between marks, so pauses are ignored.

**No video?** Marks use a stopwatch that starts at your first mark, so you can time live from the pool deck. Click **Use stopwatch** to switch back from a loaded video.

### Video controls

Play/pause, jumps of ±10 s, ±1 s and ±0.1 s, single-frame steps, playback speed 0.25×–2×, mute, Point A / Point B with **Loop A–B**, and **Jump to signal**. The overlay shows the time to the millisecond and the current frame.

---

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `←` / `→` | Back / forward one frame |
| `Shift` + `←` / `→` | Back / forward one second |
| `1`–`8` | Select lane |
| `Shift` + `1`–`8` | Mark that lane's start (block departure) |
| `G` | Mark the start signal |
| `S` | Mark start for the selected lane |
| `Enter` | Mark the next split |
| `L` / `R` | Left / right hand entry (one arm pull in breaststroke and butterfly) |
| `B` | Breath |
| `K` | Kick |
| `Z` or `Backspace` | Undo the last mark in the selected lane |

Shortcuts are ignored while you are typing in a text box.

---

## What the statistics mean

| Measure | How it is calculated |
|---|---|
| Reaction time | Block departure − start signal |
| Split / segment time | Time from the signal to each split, and between splits |
| Segment speed | Segment distance ÷ segment time (the first segment includes the dive and underwater phase) |
| Stroke rate | 60 ÷ typical gap between hand entries, in cycles/min (freestyle and backstroke: two entries per cycle) |
| Distance per cycle | Segment speed ÷ stroke rate. The overall figure leaves out the first segment, where the dive inflates it |
| Stroke index | Average speed × distance per cycle (higher = faster with less effort) |
| Breathing | Breaths/min, and the most common number of strokes between breaths (breaths either side of a wall are left out) |
| Kick | Kicks/min, kicks per cycle, and kick type (2-, 4- or 6-beat) |
| Performance score | 55% speed (compared with world-class average race speed) + 45% technique (tempo, efficiency, breathing and kick compared with guide ranges for the event) |

The guide ranges and world-class speeds are approximate coaching references, not official standards. Women's reference speeds are taken as 90% of men's.

---

## CSV format

Use the **Data** tab to copy all marks as CSV, or to load a CSV file or pasted rows. Loading **adds** to the marks already there.

```csv
lane,event,time_s
0,signal,1.200
1,start,1.867
1,split,12.133
1,L,6.467
1,R,7.067
1,b,7.167
1,k,13.133
```

- `lane`: 1–8, or `0` for the start signal
- `event`: `signal`, `start`, `split`, `L`, `R`, `b` (breath) or `k` (kick)
- `time_s`: seconds from the start of the video (or of the stopwatch)

On the hosted claude.ai version, file downloads are blocked, so use **Copy CSV** and paste the text into a file.

---

## Privacy and data storage

- **Videos never leave your computer.** They are opened directly in your browser and are not uploaded to GitHub or anywhere else.
- Marks, names and settings are saved in your browser's local storage so they survive a page reload. They stay on that one browser and device. Use **Copy CSV** to back them up or move them to another device.
- Clearing your browser data deletes saved sessions.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| The Pages link shows **404** | Wait a few minutes after the first publish. Check that the file is named exactly `index.html` (lower case) and sits at the repository root, and that Pages uses branch `main`, folder `/ (root)`. |
| No **Pages** option, or it won't publish | The repository must be public on a free account. |
| The page still shows an old version | Hard-refresh with `Ctrl+Shift+R` / `Cmd+Shift+R`. |
| The video won't play | Browsers play MP4 (H.264) and WebM reliably. Convert other formats (for example some `.mov` or `.avi` files) to MP4 first. |
| Times look slightly off | Set the frame rate to match the recording. Slow-motion phone clips play back at 30 fps, so times inside them are stretched. Record at normal speed for timing. |
| Keyboard shortcuts do nothing | Click on an empty part of the page so a text box isn't focused. |
| The font looks different | You are offline or Google Fonts is blocked; the page falls back to a system font and works the same. |

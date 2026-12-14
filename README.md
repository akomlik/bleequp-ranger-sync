# BleeqUP Ranger / Rover Sync (`ranger-sync`)

Time-sync, clock-skew recovery, optical/camera EXIF enrichment, and GPX geotagging utility for [**BleeqUP Rover**](https://www.bleequp.com/products/bleequp-rover-ai-sports-glasses) and [**BleeqUP Ranger**](https://www.bleequp.com/products/bleequp-ranger-ai-sports-camera-glasses) AI Sports Camera Glasses media on macOS.

> **Note:** BleeqUP support has confirmed that native EXIF & GPS metadata embedding is on their roadmap for a future firmware/app release. Until that arrives—and for recovering from pre-Bluetooth-sync RTC/DST clock jumps—`ranger-sync` bridges the gap so your cycling photos and clips integrate seamlessly into **Apple Photos, DaVinci Resolve, Final Cut Pro, iMovie, Lightroom, and Finder** alongside iPhone and action camera footage.

---

## Quickstart (The One-Liner)

Drop your BleeqUP clips and your bike computer's `.gpx` file into the same folder:

```text
2026-10-31_Mallorca_Ride/
├── activity.gpx                       # Export from Garmin Edge, Wahoo, Strava, etc.
├── IMG_1793437400537.JPG              # BleeqUP photo (epoch ms in filename, no EXIF)
├── VIDEO_1793434415483.MP4            # BleeqUP 3K video (creation time overwritten)
└── IMG_8594.MOV                       # Optional iPhone reference clip (with GPS)
```

Run one command:

```bash
ranger-sync apply ./2026-10-31_Mallorca_Ride
```

`ranger-sync` will:
1. **Auto-detect & solve clock skew:** Compensates for deep-sleep oscillator drift (e.g., `-2482s`) or mid-ride Camera Settings reconnects (`-3837s`) against your GPX timeline.
2. **Inject QuickTime & EXIF metadata:** Writes proper `QuickTime:CreateDate`, Apple `Keys:CreationDate`, `DateTimeOriginal`, and camera/lens specs (`120°` ultra-wide POV, `14mm` eq.).
3. **Embed GPS coordinates & altitude:** Geotags every photo and video from your GPX track (intelligently handling auto-pause cafe stops).
4. **Update macOS Finder & rename files:** Sets Finder file creation dates (`btime`/`mtime`) and automatically updates filename epoch timestamps so files sort in 100% chronological order in DaVinci Resolve, Final Cut Pro, and Finder.

---

## Why This Tool Exists

Anyone looking to bring BleeqUP footage into standard NLEs like **DaVinci Resolve, Apple Final Cut Pro, or iMovie** immediately hits several walls:

1. **Broken Multi-Cam Alignment & Chronological Sorting:**
   - BleeqUP exports `.MP4` files where QuickTime `CreateDate` and `Keys:CreationDate` are overwritten with the iOS download/export timestamp (often in reverse chronological order). NLE timelines and Apple Photos sort clips by export time rather than capture time.
2. **Missing EXIF, Camera/Lens Specs & Geodata:**
   - Exported `.JPG` photos (`4656 × 3496` from the 16MP `1/3.09"` CMOS sensor) lack `EXIF:DateTimeOriginal`, camera `Make`/`Model`, lens optical specifications (`120°` ultra-wide POV lens, `1.8mm` / `14mm` 35mm-eq.), and GPS coordinates.
3. **Pre-Sync Clock Skew & Severe Deep-Sleep Oscillator Drift (~8–11 Minutes/Day on Both Rover & Ranger!):**
   - BleeqUP Ranger and Rover glasses have two separate internal subsystems: the **BLE audio/control channel** (used by "AI-Tracking") and the **Camera SoC** (which timestamps `IMG_*` and `VIDEO_*` files using its own internal RTC).
   - Merely connecting the glasses via Bluetooth or starting "AI-Tracking" in the app **does not sync the Camera SoC's clock**! The Camera SoC only syncs its clock with your iPhone when you open **Camera Settings** (e.g., toggling `1080p` $\leftrightarrow$ `3K` video mode) or trigger a camera/gallery handshake in the app.
   - **Why the internal clock drifts so fast while powered off (`+11.3 min/day` on Ranger, `+8.25 min/day` on Rover) — yet stays rock-solid during rides:**
     - Across two Mallorca rides taken **46 hours apart** (Oct 29 $\rightarrow$ Oct 31, 2026) on a **BleeqUP Ranger** without opening Camera Settings in between, the clock offset grew from **`+2,482s` (`+41m 22s`)** to **`+3,837s` (`+63m 57s`)** — **`+11.3 min/day`** ($\approx +0.82\%$ frequency error).
     - On a brand-new **BleeqUP Rover** (`Nov 27–28, 2026`, controlled `bigclock.app` test), **23h 47m** powered off in standby produced **`+490.8s` (`+8m 11s`)** of drift (**`+8.25 min/day`**, $\approx +0.57\%$). Yet after syncing with the app before rolling out, the Rover showed **virtually zero drift (`+0.03s` final offset)** across an entire **1h 53m** active ride (`15` 3K30 clips @ `26 Mbps`)!
     - BleeqUP Support officially confirmed this behavior on Dec 3, 2026: timekeeping behaves differently while powered off (falling back to a low-power internal RC sleep oscillator with $\pm 0.5\%\text{–}1\%$ unit-to-unit tolerance) versus once synced and running during a ride, and confirmed that native EXIF/QuickTime export is still in the planning stage with no confirmed release date yet.
   - If you start recording a ride before the Camera SoC handshakes with the app, early clips carry that accumulated multi-day drift in their filename timestamp. If you then open Camera Settings mid-ride, the clock snaps backward to real time, causing early-ride files to sort **in the middle of the ride** and overlap mid-ride recordings.
   - `ranger-sync` auto-detects this skew against your GPX track and corrects it automatically.
4. **AI-Generated Media (`BleeqUp_Motion_*`, `VIDEO_HIGHLIGHT_*`, `BleeqUp_Remix_*`):**
   - Keeps AI-generated files at their post-ride generation timestamp by default (configurable via `--sync-ai-motion-time`), while using macOS `Vision` (`VNGenerateImageFeaturePrintRequest`) perceptual feature matching to automatically pair `BleeqUp_Motion_<epoch>.PNG/.jpg` images with their source `IMG_<epoch>` capture and inherit its exact GPS coordinates.
5. **Cycling Computer Auto-Pause GPX Gaps:**
   - Standard GPX geotaggers fail when a media timestamp falls inside a 30-minute cafe stop where the cycling head unit paused recording. `ranger-sync` distinguishes **stationary pause gaps** (large time gap $\Delta t$, small spatial displacement $\Delta d \le 150\text{ m}$) from true out-of-track gaps.

---

## Best Practices: Pre-Ride Field Workflow (Garmin Edge 1040 + BleeqUP Rover / Ranger)

### Why Connecting the App Wasn't Enough (And How to Avoid Time Shifts)
Across Mallorca and California rides, forensic comparison against Garmin Edge 1040 GPX tracks, `bigclock.app` calibration shots, and iPhone reference clips exposed how the glasses' Camera SoC clock behaves across both **Ranger** and **Rover**:

| Ride Date & Model | Camera SoC Clock Offset | How the Offset Was Verified | Drift Rate Analysis |
| :--- | :--- | :--- | :--- |
| **Thu Oct 29, 2026** (`Ranger`, Coll de sa Batalla) | **`+2,482s` (`+41m 22s`)** across all 18 clips | In `VIDEO_1793273211837.MP4` (raw filename `12:26:51 CET`, filmed at the Coll de sa Batalla summit cafe stop right after iPhone clip `IMG_8527.MOV` at `11:44:14 CET`), an iPhone lock screen lying face-up on the table in the video frame clearly reads **`Thu Oct 29 11:45`** (`12:26:51 - 11:45:29 = +2482s`). Shifting all 18 clips by `-2482s` aligned the final clip (`VIDEO_1793276331971.MP4` $\rightarrow$ `12:37:29 CET`) within 8 seconds of the Garmin GPX stop at Pro Cycle Hire (`12:37:37 CET`). | ~3.5 days of standby drift since Sunday Oct 25 (`~707s/day`). |
| **Sat Oct 31, 2026** (`Ranger`, PCH / Can Picafort) | **`+3,837s` (`+63m 57s`)** on first 7 captures, then **`0s`** after `09:08 CET` | Glasses were connected to the app running **AI-Tracking** from `08:43 CET`, yet the first 7 captures had a `+3,837s` offset until **Camera Settings** were opened at Pro Cycle Hire (`09:08 CET`) to switch video mode from `1080p` to `3K` (remarkably, those first 4 videos were *already* recorded in `2880×1620` 3K by the hardware—the app UI simply displayed a stale `1080p` default because it hadn't queried the Camera SoC yet!). | `+1,355s` (`+22m 35s`) additional drift accumulated in the **46 hours** since the Oct 29 ride (**`+11.3 min/day`**). |
| **Tue Nov 10, 2026** (`Ranger`, Another Day in Paradise) | **`0s`** on first 16 clips (`10:39`–`11:36`), then **RTC brownout `-40m` to `-95.5m`** + **`91ms` batch-remux** | Pre-ride handshake gave `0s` drift on the first half of the ride, but as the battery neared empty (with repeated firmware-upgrade prompts and 4 un-flushed `96 Mbps` `mdat` clips), the Camera SoC RTC brownout-reset backward (`-2,400s` to `-5,732s` behind `bigclock.app` calibration photo `IMG_1794306860718.JPG` at `13:09:53 CET`), while app batch offload stamped three Port d'Alcúdia clips (`6133733`, `.824`, `.941`) `91ms` apart in reverse order. | `ranger-sync` now enforces a **Physical Overlap Assertion** (`ts[i+1] - ts[i] < clip_duration[i]`) and immediately aborts `apply` with exit code `2` whenever RTC brownout or app batch-remux overlaps occur. |
| **Nov 27–28, 2026** (`Rover`, 24h Standby + Active Ride Test) | **`+490.8s` (`+8m 11s`)** after 23h 47m powered off; **`+0.03s`** after 1h 53m active ride | Synced `bigclock.app` baseline on Nov 27 (`IMG_1795810562121.JPG`, `+0.1s`), left powered off for 23h 47m (`IMG_1795896656845.JPG` read `12:10:56` vs real `12:02:46` = `+490.8s`), woke/synced in app before riding (`IMG_1795896351531.JPG`), then shot `15` 3K30 clips (`24m 08s`, `26 Mbps`) over a 1h 53m ride and re-checked `bigclock.app` (`IMG_1795903131033.JPG`: `13:58:51.033` vs `13:58:51` = **`+0.03s`**). | **`+8.25 min/day`** (`+0.57%`) powered-off standby drift, but **`0s` drift while active** (confirmed by BleeqUP Support on Dec 3, 2026). |

To guarantee accurate timestamps on every ride:

1. **Perform a 10-Second Pre-Ride Camera Handshake Before Every Ride (Recommended):**
   - Because the sleep oscillator drifts by **~8–12 minutes per day** while powered off, power on the glasses before rolling out, open the **BleeqUP app**, and **open the Camera Settings screen** (verify/toggle `3K` video mode or open the glasses gallery).
   - This forces the app to wake the **Camera SoC** (not just the BLE tracking service) and snap its internal RTC clock to your iPhone's exact millisecond time—guaranteeing **~0–2s accuracy for the entire ride**.
2. **Low-Battery Offload & Firmware Rule (Critical — Magnetic Cable Is Charge-Only, Not Data):**
   - **Hardware Note:** BleeqUP's magnetic pogo-pin cable is **power/charge-only (no USB data lines — it cannot mount the glasses as a USB drive on a Mac)**; all media offloads wirelessly over Wi-Fi via the BleeqUP iOS app.
   - Whenever the glasses drop near empty on a ride, **plug them into external USB power before opening the BleeqUP iOS app to offload over Wi-Fi**, and **never install a firmware update until all clips are offloaded and verified on your Mac**. Offloading on a depleted battery can trigger Camera SoC RTC brownouts and batch-remux timestamp collisions (`91ms` spacing in reverse order).
3. **Skip BleeqUP "AI-Tracking" & Rely on Your Garmin Edge 1040:**
   - You do **not** need to run BleeqUP's in-app AI-Tracking during the ride (which drains iPhone battery and splits GPX files on cafe stops).
   - Record your ride normally on your **Garmin Edge 1040** (which captures superior multi-band GNSS, barometric elevation, speed, heart rate, cadence, and power). Export the `.gpx` (or `.fit` $\rightarrow$ `.gpx`) into your ride folder and run `ranger-sync`—and use your Garmin telemetry directly in DaVinci Resolve / Telemetry Overlay for high-bitrate 3K HUD overlays.
4. **Avoid Mid-Ride Camera Settings Changes if Unsynced:**
   - If you ever start a ride *without* opening Camera Settings beforehand, all clips will share a single uniform offset (like the `-2482s` offset on Oct 29) as long as you don't open Camera Settings mid-ride.
   - **Pro Tip (Visual Time Anchor):** Snap one quick photo where your **Garmin Edge 1040, `bigclock.app`, or iPhone lock-screen clock** is visible in the frame, or take one simultaneous clip with your iPhone; if you forgot to sync the glasses before the ride, that single visual anchor gives you the exact second offset for `--shift-files "*:<offset>" --rename-shifted`.

---

## Prerequisites & Installation (macOS)

### 1. Prerequisites
`ranger-sync` uses **ExifTool** under the hood to read and write QuickTime atoms, EXIF, and macOS filesystem creation dates. Install it via Homebrew:

```bash
brew install exiftool
```

### 2. Install `bleequp-ranger-sync`
Clone and install the package locally:

```bash
git clone https://github.com/akomlik/bleequp-ranger-sync.git ~/src/bleequp-ranger-sync
cd ~/src/bleequp-ranger-sync
pip3 install --user -e .
```

The `ranger-sync` command is now available in your terminal.

---

## Usage

### 1. Inspect & Diagnose a Ride Folder
Scans a mixed media folder (BleeqUP + iPhone reference shots + `.gpx` tracks), detects physical timeline overlaps (clock skew / DST jump), matches `BleeqUp_Motion_*` images to their source photos, and identifies simultaneous dual-camera recordings:

```bash
ranger-sync inspect "/path/to/ride_folder"
```

### 2. Sync & Geotag Media (`apply`)

#### Standard One-Liner (Automatic Mode)
With automatic clock skew detection (`--auto-shift`), file renaming (`--rename-shifted`), and host system timezone detection enabled by default, you can simply run:

```bash
ranger-sync apply "/path/to/ride_folder"
```

By default, EXIF/QuickTime camera metadata is tagged as **`BleeqUP Rover`** and uses your Mac's local system timezone. You can override either when processing older Ranger or travel folders:

```bash
ranger-sync apply "/path/to/ride_folder" --model Ranger --timezone "Europe/Madrid"
```

To preview changes first without modifying files on disk, add `--dry-run`:

```bash
ranger-sync apply "/path/to/ride_folder" --dry-run
```

#### Manual Override (`--shift-files`)
If you ever want to override the automatic solver with an explicit manual clock offset (e.g. from an in-frame clock photo or simultaneous iPhone reference shot), pass `--shift-files`:

```bash
# Shift all MP4 videos by -2482s:
ranger-sync apply "/path/to/ride_folder" --shift-files "VIDEO_*.MP4:-2482s"

# Shift specific pre-sync clips by -3837s:
ranger-sync apply "/path/to/ride_folder" \
  --shift-files "VIDEO_1793437368668.MP4,IMG_1793437400537.JPG,...:-3837s"
```

---

## Running Tests

```bash
PYTHONPATH=src python3 -m unittest discover -s tests -v
```

See [`docs/DESIGN.md`](docs/DESIGN.md) for the complete architecture, metadata matrix, and forensic analysis (including iPhone Finder `Files -> BleeqUp` container artifacts).

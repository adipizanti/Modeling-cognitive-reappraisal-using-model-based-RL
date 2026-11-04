# Gaze test — data dictionary

This describes the JSON file that `gaze_test.html` downloads at the end of a session
(`gaze_test_<id>_<timestamp>.json`). It applies to the current version of the page
(WebGazer 3.5.3, ridge regression, Kalman filter on).

## Conventions

| Thing | Meaning |
|---|---|
| Time `t` | Milliseconds since the page was opened (`performance.now()`, high resolution). All times in the file use this clock, so samples, events and trials line up. |
| Coordinates `x`, `y` | CSS pixels in the browser window, origin at the **top-left**, `x` to the right, `y` downward. All gaze phases run in full screen, so the window equals the screen. Values can be negative or larger than the window when the estimate falls off-screen. |
| `null` gaze | WebGazer gave no estimate for that frame (usually face not found, e.g. looking away or out of the camera's view). |
| Degrees | Visual angle, from the screen scale step: `deg = atan((px / pxPerCm) / distCm)`. This is an approximation that assumes the offset is near the screen centre and the person sits at `distCm`. |
| Missing numbers | Written as `null` (a value that could not be computed, e.g. too few samples). |

## Top-level structure

| Key | Contents |
|---|---|
| `summary` | One flat record with the headline numbers for the session (see below). Easiest place to start. |
| `meta` | Answers from the first screen plus screen scale and camera info. |
| `validations` | One entry per validation attempt (a new one each time the person recalibrates). |
| `offscreen` | Results of the "look outside the screen" block. |
| `task` | One entry per choice trial. |
| `events` | Time-stamped log of what happened (phase start/end, failures). |
| `samples` | **Raw gaze data**: every WebGazer estimate during the measured phases. |
| `pursuit`, `pursuitTrace` | Moving-dot block. **Removed in the current version**: `null` / empty. Files from the earlier version contain them (see the last section). |

## `samples` — raw gaze data

One object per WebGazer estimate (about 10–30 per second, depending on the computer).
Samples are only stored while a measured phase is running; nothing is recorded on the
form screens or result screens.

| Field | Meaning |
|---|---|
| `t` | Time (ms). |
| `x`, `y` | Gaze estimate in pixels, or `null` (no estimate). |
| `ph` | Phase: `calibration`, `validation`, `validation_gap`, `offscreen`, `task` (older files also `pursuit`). |
| `tag` | What was on the screen at that moment (table below). `null` means an instruction screen or a gap between items within the phase. |

### Tags

| Tag | Phase | What was on screen | Duration |
|---|---|---|---|
| `cal1`, `cal2`, … | calibration | A calibration dot (the person clicks it 5 times). The number is the calibration round. | Until 5 clicks |
| `v1_0.85_0.15` | validation | A validation dot. `v1` = validation attempt 1; `0.85_0.15` = dot position as a fraction of screen width and height (here 85 % across, 15 % down). | 2.2 s |
| `null` | validation_gap | Blank screen between two validation dots. | 0.25 s |
| `center_lead`, `left_lead`, `right_lead`, `up_lead`, `down_lead` | offscreen | Settling time after the person pressed SPACE: dot in the centre (`center`) or empty screen with a yellow edge sign (other directions). **Not used** in the results. | 1.5 s |
| `os_center`, `os_left`, `os_right`, `os_up`, `os_down` | offscreen | Measured window: the person is looking at the centre dot or outside the screen in that direction. | 3.5 s |
| `t0_fix`, `t1_fix`, … | task | Fixation cross (+) before trial *n*. Trials are numbered from **0**, so `t0` is the first trial. | 1 s |
| `t0_choice`, `t1_choice`, … | task | From the moment the two options appear **until the key press** (the whole decision window, not just the press itself). | RT, max 10 s |

Between trials there is a 0.4 s blank with `tag = null`.

## `summary`

| Field | Meaning |
|---|---|
| `userId`, `computer`, `webcamType`, `glasses`, `lighting` | From the first screen. |
| `prolificPid` | `PROLIFIC_PID` from the link, if present (normally `null` in lab tests). |
| `camera` | `{label, width, height, frameRate}` reported by the browser for the webcam. |
| `ua`, `platform` | Browser user agent and platform. |
| `screen` | Screen size `[width, height]` in CSS pixels. |
| `dpr` | Device pixel ratio (screen scaling, e.g. 1.25 on many Windows laptops). |
| `viewport` | Browser window size `[width, height]` at the end of the session. |
| `pxPerCm` | Pixels per cm, from the bank-card slider. |
| `distCm` | Viewing distance the person entered (cm). |
| `nCalibrations`, `nValidations` | How many calibration / validation rounds were run. |
| `val_accDeg`, `val_accPx` | **Accuracy** of the last validation: mean over the 9 dots of the distance between the dot and the median gaze position (degrees / pixels). Lower is better. |
| `val_stdDeg` | **Precision (spread)**: root-mean-square distance of the samples from their median position, averaged over dots (degrees). |
| `val_rmsDeg` | **Precision (jitter)**: RMS of distances between consecutive samples (RMS-S2S), averaged over dots (degrees). |
| `val_nullShare` | Share of validation samples with no estimate. |
| `val_fps` | Effective sampling rate during validation (samples per second). |
| `val_gapShare` | Share of validation time spent in gaps (intervals longer than 2.5× the median interval between samples). |
| `pursuit_*` | Moving-dot results. `null` in the current version. |
| `off_<dir>_null` | Share of samples with no estimate while looking in that direction (`center`, `left`, `right`, `up`, `down`). |
| `off_<dir>_oob` | Share of samples whose estimate fell **outside** the screen while looking in that direction. |
| `task_nTrials` | Number of choice trials (24). |
| `task_acc` | Share of answered trials where the larger number was chosen. |
| `task_meanRT` | Mean response time (ms) over answered trials. |
| `task_gazeChoiceAgreement` | Share of answered trials where the **last side looked at** (L or R) was the side chosen. |
| `task_gazeShareDiffByChoice` | Mean of (share of gaze on left − share on right) on trials where left was chosen, minus the same on trials where right was chosen. Positive means people looked more at the side they chose; the maximum is 2. |
| `task_meanFixErrDeg` | Mean distance between the median gaze during the fixation cross and the screen centre (degrees). A second accuracy check, taken during the task. |
| `webgazer` | Library version and settings. |
| `createdAt`, `tzOffsetMin` | When the file was made (ISO time) and the computer's time-zone offset in minutes. |

## `meta`

The form answers (`userId`, `computer`, `webcamType`, `glasses`, `lighting`, `notes`,
`prolificPid`), plus `pxPerCm`, `distCm` and `camera` (as in `summary`).

## `validations` (one per attempt)

| Field | Meaning |
|---|---|
| `attempt` | Validation attempt number (matches `v1`, `v2`… in the tags). |
| `calibN` | Calibration round it followed. |
| `rows` | One entry per validation dot (below). |
| `accDegMean`, `accPxMean`, `stdDegMean`, `rmsDegMean`, `nullShare` | Means over the 9 dots (as in `summary`). |
| `fps`, `gapShare`, `medDtMs` | Sampling rate, gap share and median interval between samples (ms) over the whole attempt. |
| `vw`, `vh` | Window size at the time. |

Each row (one dot). Only samples from **0.7 s to 2.2 s** after the dot appeared are used,
to skip the time it takes the eyes and the tracker to reach the dot.

| Field | Meaning |
|---|---|
| `fx`, `fy` | Dot position as a fraction of the window (0 = left/top, 1 = right/bottom). |
| `tx`, `ty` | Same position in pixels. |
| `n`, `nValid` | Samples in the window / samples with an estimate. |
| `nullShare` | Share without an estimate. |
| `accPx`, `accDeg` | Distance between the dot and the **median** gaze position. |
| `offX`, `offY` | Direction of that error in pixels (positive = gaze estimate to the right of / below the dot). |
| `stdDeg`, `rmsDeg` | Spread and jitter (as in `summary`). |

The on-screen validation table shows the same per-dot numbers. Its columns are: Target
(dot position in % of the screen), Accuracy (degrees), the same accuracy in pixels (this
column has no header, a known display bug), STD, RMS-S2S, and No data.

## `offscreen`

One entry per direction: `center` (control: a dot in the middle of the screen), `left`,
`right`, `up`, `down` (looking outside the screen). Computed over the 3.5 s `os_<dir>`
window.

| Field | Meaning |
|---|---|
| `n` | Samples in the window. |
| `nullShare` | Share with no estimate (WebGazer lost the face or gaze). |
| `outOfBoundsShare` | Share whose estimate was outside the screen. |
| `inBoundsShare` | Share whose estimate stayed on the screen. For the off-screen directions this means the tracker **did not notice** the look-away. |
| `medX`, `medY` | Median estimate (pixels). |

## `task` (one per trial)

Gaze is analysed over the `t<n>_choice` window (options on screen until the key press),
using only samples with an estimate. The screen is split into three areas: **L** = left
34 % of the width, **R** = right 34 %, **C** = the middle third (where the + is).

| Field | Meaning |
|---|---|
| `trial` | Trial number, from 0. |
| `vals` | Numbers shown: `{L: left value, R: right value}`. |
| `hiSide` | Side with the larger number (`L` / `R`). |
| `choice` | Key pressed: `L` (← key), `R` (→ key), or `null` (no answer within 10 s). |
| `correct` | Whether the larger number was chosen (`null` if no answer). |
| `rt` | Response time in ms from the options appearing (`null` if no answer). |
| `shareL`, `shareR`, `shareC` | Share of samples in each area during the decision window. |
| `nGaze` | Number of samples with an estimate in the window. |
| `firstAOI`, `lastAOI` | First / last side (L or R) looked at; the middle area is skipped. `null` if the person never left the middle. |
| `fixErrDeg` | Distance between the median gaze during the 1 s fixation cross and the screen centre (degrees). |

## `events`

Each entry has `t`, `name`, `fs` (whether the page was in full screen), `vw`, `vh`
(window size), plus details for some events.

| Name | When |
|---|---|
| `opened_from_file` | The page was opened as a local file (not from a website). |
| `intro_done` | First screen completed. |
| `scale` | Screen scale set (`pxPerCm`, `distCm`). |
| `camera_ready` / `camera_fail` | Camera started (with camera details) / failed (with `err`). |
| `calibration_done` | Calibration round finished (`n` = round). |
| `validation_done` | Validation finished (`attempt`, `acc` = mean accuracy in degrees). |
| `offscreen_done` | Off-screen block finished. |
| `task_done` | Choice task finished. |
| `fs_fail` | Full screen could not be entered (`err`). |
| `firebase_load_fail` | Firebase could not be loaded (only when uploading is set up). |
| `pursuit_done` | Moving-dot block finished (older version only). |

## Files from the earlier version (with the moving dot)

Files made before the moving dot was removed also contain:

| Item | Meaning |
|---|---|
| Samples with `ph = pursuit`, `tag = p` | Gaze while following the moving dot (about 14 s). |
| `pursuitTrace` | Dot position over time, as `[t, x, y]` triplets. |
| `pursuit` | `errPxLag0` / `errDegLag0`: mean distance between gaze and dot; `bestLagMs`: delay (ms) that best aligns gaze with the dot; `errPxBestLag` / `errDegBestLag`: distance after that alignment; `nValid` (samples with an estimate), `fps`, and in some files `nAll` (all samples). |

Older files also show the options with the word "points" and in larger boxes, and some
trials could show the same number on both sides.

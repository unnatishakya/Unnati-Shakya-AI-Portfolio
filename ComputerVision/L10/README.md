# L10: Video Analysis and Object Tracking

**Course:** ITAI 1378 - Computer Vision, Houston Community College
**Lab template:** Patricia McManus (HCC); completed by Unnati Shakya

## Problem Statement
How do you track objects across video frames over time to measure real-world events like zone dwell time—and how do tracker parameters affect track continuity and processing speed? This lab compares detection alone against tracking-by-detection (ByteTrack) and runs a controlled single-variable experiment on a 30-second video clip.

## Approach
- **Clip & Analysis Rate:** Used a 30-second segment (`28 s` to `58 s`) from the Intel `worker-zone-detection.mp4` sample video (`59.94 FPS`, `1920x1080`), subsampled at `STRIDE = 6` (`~10.0` analyzed frames per second, `300` frames per run).
- **Fixed Detector:** `YOLOv8n` (`yolov8n.pt`, class `0` / `person`), held constant across all runs.
- **Baseline Tracker:** Ultralytics `ByteTrack` with default settings (`match_thresh = 0.8`, `track_buffer = 30`, `track_high_thresh = 0.25`, `track_low_thresh = 0.1`, `new_track_thresh = 0.25`, `fuse_score = True`).
- **Controlled Experiment:** Lowered `match_thresh` from `0.8` to `0.5` while keeping the detector, video clip, stride, and all other ByteTrack parameters fixed, resetting tracker state between runs.
- **Downstream Event & Performance:** Measured per-track dwell time inside a static rectangular floor zone using bounding-box bottom centers (`feet`) and profiled per-frame inference/tracking latency against the `100 ms` real-time budget at `10 FPS`.

## Results
- **Track Continuity & Fragmentation:**
  - **Baseline (`match_thresh = 0.8`):** `4` unique track IDs (`IDs 1, 3, 4, 6`), `0` short tracks (`< 1 s`).
  - **Changed (`match_thresh = 0.5`):** `14` unique track IDs, `8` short tracks (`< 1 s`), showing increased track fragmentation when matching was made stricter.
- **Zone Dwell Time:**
  - **Baseline:** `4` track IDs entered the zone for `10.8 s` total (`ID 1: 1.0 s`, `ID 3: 4.8 s`, `ID 4: 2.7 s`, `ID 6: 2.3 s`).
  - **Changed:** `4` track IDs entered the zone for `10.8 s` total (`ID 1: 1.0 s`, `ID 7: 4.8 s`, `ID 8: 2.7 s`, `ID 15: 2.3 s`). Total dwell time and entry count stayed identical, while later track ID labels shifted due to earlier track breaks.
- **Processing Speed (`10 FPS` target = `< 100 ms`/frame):**
  - **Baseline:** Median `133 ms` per frame (`p95: 215 ms`).
  - **Changed:** Median `135 ms` per frame (`p95: 216 ms`).

## Key Findings
- **Detection vs. Tracking:** Detection locates objects independently in a single frame with no memory across time; tracking links detections across frames into continuous trajectories with temporary track IDs.
- **Track ID ≠ Person Identity:** A track ID is only a temporary association label—it resets across runs, splits into multiple IDs when a track breaks (fragmentation), and can merge two people under one ID during an ID switch or wrong reconnection.
- **Fragmentation vs. Wrong Reconnection in Zone Dwell:** Fragmentation splits one stay into multiple entries and inflates unique ID counts, whereas wrong reconnection (two people sharing one ID) merges two people's time into one track and is more harmful when measuring per-person dwell duration.
- **Effect of Stricter `match_thresh`:** Lowering `match_thresh` (`0.8` → `0.5`) required tighter frame-to-frame overlap/motion agreement, creating more short fragmented tracks without improving zone dwell accuracy.
- **Online vs. Real-Time Execution:** Both runs operated *online* (processing frames sequentially using only past and current frames), but neither ran in *real time* because median latency (`133–135 ms`) exceeded the `100 ms` per-frame budget needed to keep pace with `10 FPS`.

## Technologies Used
Python, Ultralytics (`YOLOv8n`, `ByteTrack`), OpenCV (`opencv-python-headless`), `lap`, NumPy, Pandas, Matplotlib, PyYAML, Google Colab

## How to Run
1. Open `Lab_10_Shakya_Unnati_ITAI_1378.ipynb` in Google Colab (`File > Upload notebook`).
2. Select `Runtime > Restart session and run all`.
3. The setup cells automatically install `ultralytics`, `opencv-python-headless`, and `lap`, download `yolov8n.pt` and the Intel `worker-zone-detection.mp4` sample clip, run both tracker configurations, generate timelines and side-by-side frame comparisons

Files
L10_Shakya_Unnati_ITAI1378.ipynb - Colab notebook


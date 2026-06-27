# AMR Rack Detection (Computer Vision to PLC)

A real-time computer vision system that detects rack occupancy from an overhead camera and communicates the results to an Allen-Bradley PLC to control autonomous mobile robots (AMRs) on a manufacturing floor.

Built during my co-op at Toyota Boshoku to replace floor-level robot sensing with a single overhead camera, giving the AMRs a clean top-down view of rack availability instead of forcing them to infer it from the ground.

## What it does

- Pulls a live RTSP video feed from an overhead camera and keeps only the latest frame, so detection never runs on stale video.
- Corrects lens distortion and applies a homography to produce a consistent bird's-eye view of the floor.
- Uses HSV color segmentation to detect racks, with user-drawn grids that divide the workspace into individual rack slots.
- Decides occupancy per slot using a tunable pixel-ratio threshold, with an optional "compare to saved baseline" mode for trickier lighting.
- Writes occupancy results to an Allen-Bradley PLC over Ethernet/IP, along with a heartbeat so the PLC can confirm the vision system is alive.
- Runs an interactive calibration interface for live tuning of color thresholds, distortion, homography points, and detection sensitivity, with save/load so a setup can be redeployed instantly.

## How it works

The camera feed runs on its own thread (`LatestFrameCamera`) that continuously grabs frames and auto-reconnects if the stream drops, so the main loop always reads the most recent frame without blocking.

Each frame is undistorted, optionally warped to a top-down view, then converted to HSV and masked against the configured color bounds. For every grid the user has drawn, the system measures the ratio of masked pixels in each cell and compares it against a threshold to mark that slot occupied or empty.

For each grid, it scans across the columns to find the furthest available position and writes that value to the PLC tag `CV_Row_Place_Spots`. A toggling heartbeat bit is written alongside it. PLC writes are rate-limited and wrapped in reconnect logic so a momentary network drop does not take the system down.

## Tech stack

- **Python**
- **OpenCV** for video processing, distortion correction, homography, and HSV segmentation
- **NumPy** for masking and pixel-ratio math
- **pycomm3** for Ethernet/IP communication with the Allen-Bradley PLC
- **Threading** for a non-blocking, self-healing camera pipeline

## Setup

Install dependencies:

```bash
pip install opencv-python numpy pycomm3
```

Set your camera and PLC connection details. These are **not** hardcoded in the public version. Replace the placeholders with your own, ideally through environment variables:

```python
CAMERA_URL = "rtsp://<user>:<password>@<camera-ip>:554/Streaming/channels/101"
PLC_IP = "<plc-ip>"
```

Run:

```bash
python rack_detection.py
```

## Controls

| Key | Action |
|-----|--------|
| `g` | Start a new detection grid (then enter rows and columns) |
| `d` | Delete the last grid |
| `c` | Exit drawing mode |
| `h` | Toggle HSV color detection controls |
| `j` | Toggle lens distortion controls |
| `p` | Choose 4 homography points (TL, TR, BL, BR) |
| `u` | Toggle homography on/off |
| `[` | Reverse detection logic for a grid |
| `]` | Save current grid values as a baseline |
| `\` | Compare live detection against the saved baseline |
| `s` | Save regions to `region_config.json` |
| `l` | Load saved regions |
| `` ` `` | Show/hide the on-screen UI |
| `q` | Quit |

## Configuration files

- `detection_config.json` — saved HSV color bounds and detection thresholds
- `region_config.json` — saved grids, homography points, distortion settings, and baselines

Both are written automatically and can be reloaded so a calibrated setup is ready to go the next time the program starts.

## Notes

Color thresholds and homography are sensitive to lighting and camera placement, so the calibration interface is the intended way to set the system up for a new location rather than editing values by hand. The detection is rule-based HSV segmentation, not a machine learning model.

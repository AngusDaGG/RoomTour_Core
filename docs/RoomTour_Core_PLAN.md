# RoomTour Core Development Plan

## 0. Project Goal

This project is not the final commercial app.

The goal of `RoomTour_Core` is to build and verify the complete 3D room reconstruction pipeline:

```txt
Minimal Capture App
↓
Upload frames / pose / sensor data
↓
Backend Pre-check
↓
Backend Final Build
↓
Web Viewer
```

The first milestone is:

> Use a simple mobile capture app to scan a small room or room corner, upload the data to the backend, reconstruct the scene, and view the result in a browser.

---

# 1. Core Project Scope

## 1.1 What this project should include

```txt
RoomTour_Core
├── capture-app-minimal/
├── backend-precheck/
├── backend-final-build/
├── web-viewer/
├── shared-data-format/
└── docs/
```

---

## 1.2 What this project should NOT include yet

Do not build these features in the Core stage:

```txt
User login
Payment system
Full room management dashboard
Beautiful commercial UI
Team / company accounts
Real estate agent management
Push notifications
Advanced sharing permission
Full production deployment
```

These belong to the later `RoomTour_App` project.

---

# 2. Overall Architecture

```txt
[Capture Client]
iOS ARKit / Android ARCore / Unity AR Foundation
- Camera frames
- Camera pose
- IMU / sensor data
- Tracking quality
- Timestamp
- Capture guidance

        ↓ Upload

[Backend Pre-check]
- Fast coarse reconstruction
- Pose reliability check
- Missing area detection
- Blur / exposure check
- Coverage score
- Ask user to rescan if needed

        ↓ Pass

[Backend Final Build]
- 3D Gaussian Splatting
- Optimization
- Scene packaging
- Export .ply / .splat / compressed assets

        ↓ Output

[Web Viewer]
- Three.js / WebGL / WebGPU
- Gaussian Splat Viewer
- Shareable room URL
```

---

# 3. Development Phases

---

# Phase 0 — Project Setup

## Goal

Create the base project structure for the Core system.

## Tasks

* [ ] Create the `RoomTour_Core` repository.
* [ ] Create the following folders:

```txt
RoomTour_Core/
├── capture-app-minimal/
├── backend-precheck/
├── backend-final-build/
├── web-viewer/
├── shared-data-format/
└── docs/
```

* [ ] Add a root `README.md`.
* [ ] Add this development plan as `docs/RoomTour_Core_PLAN.md`.
* [ ] Define the first target platform for the capture app.

## Recommended first platform

Start with only one platform first:

```txt
Option A: Android ARCore
Option B: iOS ARKit
Option C: Unity AR Foundation
```

Recommended choice:

```txt
Unity AR Foundation
```

Reason:

```txt
It can later support both Android ARCore and iOS ARKit with one shared project structure.
```

But for the very first prototype, only make it work on one phone first.

## Completion Criteria

Phase 0 is complete when:

```txt
The project folder exists.
The development plan is saved.
The first capture platform is selected.
```

---

# Phase 1 — Minimal Capture App MVP

## Goal

Build a very simple mobile app that can open the camera, start scanning, collect frames and camera pose data, and save them locally.

This is not the final app.
This is only a technical capture tool.

## Minimal UI

The UI only needs:

```txt
Start Scan
Stop Scan
Save Session
Upload Session
Show Debug Info
```

No login.
No room list.
No user profile.
No commercial UI.

---

## Data to Collect

The capture app should collect:

```txt
Camera frame
Camera pose
Timestamp
Tracking quality
Device motion / IMU data
Camera intrinsics, if available
```

Each frame should be associated with a pose and timestamp.

Example:

```json
{
  "frame_id": "frame_000123",
  "timestamp": 1720000000.123,
  "image_path": "frames/frame_000123.jpg",
  "camera_pose": {
    "position": [0.12, 1.45, -0.88],
    "rotation": [0.01, 0.34, 0.02, 0.94]
  },
  "tracking_quality": "normal"
}
```

---

## Capture Guidance MVP

At this stage, the guidance can be very simple.

The app can show:

```txt
Move slowly
Avoid fast rotation
Keep tracking stable
Scan left wall
Scan right wall
Scan floor area
Scan ceiling area
```

No advanced AI guidance is needed yet.

---

## Tasks

* [ ] Create minimal AR camera scene.
* [ ] Add Start Scan button.
* [ ] Add Stop Scan button.
* [ ] Capture image frames at a fixed interval.
* [ ] Record camera pose for each frame.
* [ ] Record timestamp for each frame.
* [ ] Record tracking quality.
* [ ] Save all data into a local scan session folder.
* [ ] Export metadata as `metadata.json`.
* [ ] Add a simple debug panel showing:

  * [ ] Number of frames captured
  * [ ] Current tracking quality
  * [ ] Current device pose
  * [ ] Scan duration

---

## Output Format

Each scan session should look like this:

```txt
scan_session_001/
├── frames/
│   ├── frame_000001.jpg
│   ├── frame_000002.jpg
│   ├── frame_000003.jpg
│   └── ...
├── metadata.json
└── session_info.json
```

---

## Completion Criteria

Phase 1 is complete when:

```txt
The phone can scan a small area.
Frames are saved.
Each frame has timestamp and pose data.
A metadata.json file is generated.
The session can be inspected manually.
```

---

# Phase 2 — Upload System

## Goal

Upload the scan session from the Capture App to the backend.

## Upload Data

The app should upload:

```txt
frames/
metadata.json
session_info.json
```

The backend should store the scan session in a clear folder structure.

Example backend storage:

```txt
storage/
└── scan_sessions/
    └── session_001/
        ├── frames/
        ├── metadata.json
        └── session_info.json
```

---

## Tasks

### Capture App

* [ ] Add Upload Session button.
* [ ] Compress scan session before upload.
* [ ] Upload session as `.zip` or multipart form data.
* [ ] Show upload progress.
* [ ] Show upload success or failure.

### Backend

* [ ] Create upload API endpoint.
* [ ] Receive scan session data.
* [ ] Validate file structure.
* [ ] Store uploaded session.
* [ ] Return a `scan_session_id`.

Example API:

```txt
POST /api/scan-sessions/upload
```

Example response:

```json
{
  "scan_session_id": "session_001",
  "status": "uploaded"
}
```

---

## Completion Criteria

Phase 2 is complete when:

```txt
The mobile capture app can upload one scan session.
The backend can receive and store the session.
The backend returns a scan_session_id.
```

---

# Phase 3 — Backend Pre-check MVP

## Goal

Build a basic pre-check system to determine whether the uploaded scan data is usable.

This phase does not need perfect AI yet.
Start with simple rule-based checks first.

---

## Pre-check Items

The backend should check:

```txt
Number of frames
Frame resolution
Timestamp continuity
Pose availability
Pose stability
Tracking quality
Blur level
Coverage roughness
```

---

## Basic Rules

Example rules:

```txt
If frame count < 100 → fail
If too many frames have bad tracking → fail
If motion is too fast → warning
If image blur is too high → warning
If pose data is missing → fail
```

---

## Output

Generate a `precheck_report.json`.

Example:

```json
{
  "scan_session_id": "session_001",
  "status": "pass",
  "frame_count": 326,
  "bad_tracking_ratio": 0.08,
  "blur_warning_ratio": 0.12,
  "pose_available": true,
  "coverage_score": 0.65,
  "recommendation": "Scan quality is acceptable for reconstruction."
}
```

---

## Tasks

* [ ] Create pre-check API endpoint.

```txt
POST /api/scan-sessions/{scan_session_id}/precheck
```

* [ ] Check if all required files exist.
* [ ] Check frame count.
* [ ] Check metadata completeness.
* [ ] Check pose continuity.
* [ ] Check tracking quality ratio.
* [ ] Add simple blur detection.
* [ ] Generate pre-check report.
* [ ] Return pass / warning / fail.

---

## Completion Criteria

Phase 3 is complete when:

```txt
The backend can analyze an uploaded scan session.
The system can return pass / warning / fail.
The system generates a readable precheck_report.json.
```

---

# Phase 4 — Simple Rescan Feedback

## Goal

Allow the Capture App to receive pre-check feedback and tell the user whether they should rescan.

This is still not the final intelligent guidance system.
It only needs basic feedback.

---

## Example Feedback

```txt
Scan passed. You can continue to final reconstruction.
```

```txt
Scan warning: some frames are blurry. You can still continue, but result quality may be lower.
```

```txt
Scan failed: tracking quality was unstable. Please rescan more slowly.
```

---

## Tasks

* [ ] Capture App sends uploaded session ID to backend.
* [ ] Capture App requests pre-check.
* [ ] Backend returns pre-check result.
* [ ] Capture App displays result.
* [ ] Add a Rescan button.
* [ ] Add a Continue to Final Build button.

---

## Completion Criteria

Phase 4 is complete when:

```txt
After upload, the app can show scan quality feedback.
The user can choose to rescan or continue.
```

---

# Phase 5 — Backend Final Build MVP

## Goal

Run a first 3D reconstruction pipeline using the uploaded scan session.

The final target is 3D Gaussian Splatting, but the first implementation can be simple and experimental.

---

## Input

```txt
scan_session_id
frames/
metadata.json
camera pose data
```

---

## Output

```txt
scene.ply
scene.splat
scene metadata
viewer-ready assets
```

---

## Tasks

* [ ] Create final build API endpoint.

```txt
POST /api/scan-sessions/{scan_session_id}/final-build
```

* [ ] Load frames and pose data.
* [ ] Convert scan session into the required 3DGS input format.
* [ ] Run the reconstruction process.
* [ ] Save output assets.
* [ ] Generate `build_report.json`.
* [ ] Return build status.

Example response:

```json
{
  "scan_session_id": "session_001",
  "build_id": "build_001",
  "status": "processing"
}
```

---

## Build Status

The backend should support:

```txt
queued
processing
completed
failed
```

Example endpoint:

```txt
GET /api/builds/{build_id}/status
```

---

## Completion Criteria

Phase 5 is complete when:

```txt
The backend can start a final build.
The system creates a build_id.
The build status can be checked.
The system can output at least one 3D scene asset.
```

---

# Phase 6 — Web Viewer MVP

## Goal

Create a simple browser viewer that can load the reconstructed room scene.

This viewer does not need to be beautiful yet.
It only needs to prove that the reconstructed result can be viewed online.

---

## Viewer Features

Minimum features:

```txt
Load scene asset
Orbit camera
Zoom
Pan
Reset view
Show build ID
Show basic scene info
```

---

## Tasks

* [ ] Create basic Three.js / WebGL viewer.
* [ ] Load `.ply`, `.splat`, or other scene output.
* [ ] Add orbit controls.
* [ ] Add loading indicator.
* [ ] Add error message if scene cannot load.
* [ ] Create viewer URL.

Example:

```txt
/viewer/build_001
```

---

## Completion Criteria

Phase 6 is complete when:

```txt
A reconstructed room scene can be opened in a browser.
The user can rotate, zoom, and inspect the result.
```

---

# Phase 7 — End-to-End Core Test

## Goal

Connect all Core components into one full working pipeline.

---

## Full Test Flow

```txt
1. Open minimal Capture App
2. Press Start Scan
3. Scan a small room area
4. Press Stop Scan
5. Upload scan session
6. Backend stores the data
7. Backend runs Pre-check
8. App shows pass / warning / fail
9. User continues to Final Build
10. Backend runs 3D reconstruction
11. Web Viewer opens the result
```

---

## Tasks

* [ ] Test with a small object.
* [ ] Test with a desk area.
* [ ] Test with a room corner.
* [ ] Test with a small room.
* [ ] Record failure cases.
* [ ] Compare reconstruction quality.
* [ ] Write testing notes.
* [ ] Save sample scan sessions.

---

## Completion Criteria

Phase 7 is complete when:

```txt
One complete scan-to-viewer pipeline works from phone to browser.
The output does not need to be perfect, but the full pipeline must run.
```

---

# Phase 8 — Improve Capture Guidance

## Goal

Improve the Capture App so users can scan better data before uploading.

---

## Possible Guidance Features

```txt
Move slower warning
Tracking lost warning
Too dark warning
Too blurry warning
Not enough left/right movement warning
Not enough coverage warning
Missing wall area warning
```

---

## Tasks

* [ ] Add real-time tracking quality display.
* [ ] Add motion speed warning.
* [ ] Add blur warning.
* [ ] Add low-light warning.
* [ ] Add simple coverage visualization.
* [ ] Add scan completeness score.
* [ ] Add user instruction messages.

---

## Completion Criteria

Phase 8 is complete when:

```txt
The app can guide the user to collect better scan data before upload.
```

---

# Phase 9 — Improve Pre-check with Coarse Reconstruction

## Goal

Upgrade pre-check from simple rule-based validation to a smarter coarse reconstruction system.

---

## Future Pre-check Features

```txt
Fast coarse reconstruction
Camera trajectory visualization
Missing area detection
Pose reliability scoring
Coverage heatmap
Rescan recommendation
```

---

## Tasks

* [ ] Generate rough camera trajectory.
* [ ] Visualize captured camera positions.
* [ ] Estimate scene coverage.
* [ ] Detect weak coverage areas.
* [ ] Generate rescan recommendation.
* [ ] Return missing area instructions to Capture App.

---

## Completion Criteria

Phase 9 is complete when:

```txt
The backend can provide useful scan quality feedback before final reconstruction.
```

---

# Phase 10 — Prepare for Product App Integration

## Goal

Prepare the Core system so that the future `RoomTour_App` can call it cleanly.

---

## Required APIs

```txt
POST /api/scan-sessions/upload
POST /api/scan-sessions/{scan_session_id}/precheck
POST /api/scan-sessions/{scan_session_id}/final-build
GET  /api/builds/{build_id}/status
GET  /api/builds/{build_id}/viewer
```

---

## Required Core Outputs

```txt
scan_session_id
precheck_report.json
build_id
build_status
scene assets
viewer URL
```

---

## Tasks

* [ ] Clean up API responses.
* [ ] Standardize error messages.
* [ ] Document all API endpoints.
* [ ] Document scan session format.
* [ ] Document scene output format.
* [ ] Add example requests and responses.
* [ ] Add sample data for testing.
* [ ] Add basic deployment instructions.

---

## Completion Criteria

Phase 10 is complete when:

```txt
Another app can call the Core backend through documented APIs.
The future product app does not need to understand the internal reconstruction details.
```

---

# 4. Minimal Capture App Definition

The Capture App in this Core project is not the final product app.

## It should do only this:

```txt
Open AR camera
Record frames
Record camera pose
Record timestamp
Record tracking quality
Save scan session
Upload scan session
Show pre-check result
Open viewer URL
```

---

## It should not do this yet:

```txt
Login
Payment
Room history
Team management
Beautiful onboarding
Customer dashboard
Commercial sharing system
Real estate listing system
```

---

# 5. MVP Success Definition

The Core MVP is successful when this works:

```txt
Phone scan
↓
Upload
↓
Pre-check
↓
Final Build
↓
Web Viewer
```

Final success condition:

```txt
A user can scan a small room area with the minimal Capture App,
upload the data,
run backend reconstruction,
and open the reconstructed scene in a browser.
```

---

# 6. Recommended Development Order

## Must do first

```txt
Phase 0 — Project Setup
Phase 1 — Minimal Capture App MVP
Phase 2 — Upload System
Phase 3 — Backend Pre-check MVP
Phase 6 — Web Viewer MVP
Phase 7 — End-to-End Core Test
```

## Do after the basic pipeline works

```txt
Phase 4 — Simple Rescan Feedback
Phase 5 — Backend Final Build MVP
Phase 8 — Improve Capture Guidance
Phase 9 — Improve Pre-check with Coarse Reconstruction
Phase 10 — Prepare for Product App Integration
```

---

# 7. Important Development Principle

Do not try to build the full app first.

The correct order is:

```txt
Build the Core engine first.
Make the scan-to-viewer pipeline work.
Then build the commercial app around it.
```

The future product app should treat `RoomTour_Core` like an external service:

```txt
Product App
↓
Calls Core API
↓
Gets scan result / viewer URL
```

The Core system should be reusable, testable, and independent from the final app UI.

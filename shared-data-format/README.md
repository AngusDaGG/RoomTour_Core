# Shared Data Format

This folder documents the data exchanged between the minimal capture app, backend pre-check, backend final build, and web viewer.

## Initial Scope

The first shared format will describe a captured scan session. A session is expected to contain:

```txt
scan_session_001/
  frames/
    frame_000001.jpg
    frame_000002.jpg
    frame_000003.jpg
  metadata.json
  session_info.json
```

## Expected Metadata Concepts

Each captured frame should eventually be associated with:

```txt
frame_id
timestamp
image_path
camera_pose
tracking_quality
camera intrinsics, if available
device motion / IMU data, if available
```

This is only the initial documentation placeholder for Phase 0. The exact JSON schema should be defined in a later phase when the capture and upload flow is implemented.

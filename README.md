# RoomTour Core

RoomTour_Core is the technical core project for validating a room scanning pipeline.
It is not the final commercial RoomTour app.

## Goal

Build and verify the core scan-to-viewer flow:

```txt
Minimal Capture App
-> Upload frames / pose / sensor data
-> Backend Pre-check
-> Backend Final Build
-> Web Viewer
```

## Phase 0 Status

Current phase: Phase 0 - Project Setup.

Phase 0 establishes the repository structure and shared project notes only.
It does not implement the capture app, backend services, final build pipeline, viewer, login, payments, dashboards, or commercial app features.

## Project Structure

```txt
RoomTour_Core/
  capture-app-minimal/
  backend-precheck/
  backend-final-build/
  web-viewer/
  shared-data-format/
  docs/
```

## First Capture Platform

Initial target platform: Unity AR Foundation.

Reason: it can later support both Android ARCore and iOS ARKit through one shared project structure.
For the first prototype, the implementation should still target one physical test phone first.

## Development Plan

See `docs/RoomTour_Core_PLAN.md` for the full phased development plan.

## Repository Scope

This Git repository should be initialized at `RoomTour_Core` only.
Do not initialize the parent `D:\AI\RoomTour` directory as the repository root.

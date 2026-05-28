# RoomTour_Core Agent Instructions

所有對話都用繁體中文。

## Required Reading

Before starting any task, read:

- `docs/RoomTour_Core_PLAN.md`

Follow the development phases in that file.

## Scope Rules

- Only work inside `RoomTour_Core`.
- Do not modify `RoomTour_App`.
- Do not initialize `D:\AI\RoomTour` as a Git repository.
- Do not implement multiple phases at once unless explicitly instructed.
- Complete one phase, then stop and report what changed.
- Do not add login, payment, dashboard, or commercial app features.
- Make small, verifiable changes.

## Safety Rules

Never bulk-delete files or directories.

Do not use:

- `del /s`
- `rd /s`
- `rmdir /s`
- `Remove-Item -Recurse`
- `rm -rf`

When deleting files, delete only one explicitly specified file path at a time.

## Coding Rules

- Inspect relevant files before editing.
- Prefer simple solutions.
- Make surgical changes only to files related to the task.
- Preserve existing behavior, APIs, outputs, and formatting unless explicitly asked.
- Ask before adding new production dependencies.
- Do not modify secrets, credentials, or environment files unless explicitly requested.
- Run available tests or provide exact verification steps.

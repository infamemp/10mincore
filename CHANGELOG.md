# Changelog

All notable changes to this project are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

## [1.0.2] — 2026-08-15

### Fixed
- Pressing the "next" arrow while resting skipped the upcoming exercise entirely and landed on the rest after it. Now it correctly jumps straight into the exercise you were already waiting for.

## [1.0.1] — 2026-08-15

### Fixed
- Rest, prep, and side-switch overlays (blurred photo, countdown, next-exercise preview) failed to display their text — a lookup ran before the element was attached to the page. The blur itself worked, but the label, countdown, and message never appeared. Now fixed.

## [1.0.0] — 2026-08-15

Initial public release.

### Added
- 10 core exercises with photo, step-by-step technique, breathing cues, common mistakes, and easier/harder variations.
- Three difficulty levels (Beginner / Intermediate / Advanced) adjusting work and rest duration, and highlighting the recommended variation per exercise.
- Guided timer with audio cues, optional voice announcements, and screen-wake-lock during the workout.
- Previous/next navigation to step through exercises one at a time, always respecting the rest before the next exercise.
- Clear rest and prep transition screens: blurred photo, countdown, and a preview of what's coming next.
- Side-switch banner for unilateral exercises, without blurring the photo.
- Automatic progress tracking (no manual checkbox) with a small badge on completed exercises, saved in the browser.
- Self-hosted Oswald and Barlow fonts — no external requests, works fully offline.
- Fully responsive layout for phone, tablet, and desktop.
- Save/print to PDF button.

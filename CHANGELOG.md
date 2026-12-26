# Changelog

All notable changes to DeadLinks. Versioning follows [Semantic Versioning](https://semver.org/); the version lives in `Directory.Build.props`.

## [1.2.1] - 2026-12-27

### Fixed
- **A link is checked again right before it is deleted.** If a real file had taken its place since the scan, that file was deleted for good. Items that were replaced, or whose target is back, are now kept and reported.
- A network target that does not answer in time is listed as *Drive offline* and no longer ticked for removal as dead.
- A target below a folder you may not open (for example in another user's profile), or one that Windows refuses to show, is *Not checked* instead of dead. Every folder above the target is now considered, not only the nearest.
- Symbolic links to a path without a drive letter (`\folder`) are checked on the drive the link is on.

## [1.2.0] - 2026-11-19

### Changed
- New look: Technical Glassmorphism v1.0, the design system of mdanamulhasan.com. Slate canvas, Precision Cobalt accent with PLM teal highlights in dark mode, hairline borders, crisp 6/10/14 px corners, restrained shadows.

## [1.1.1] - 2026-10-22

### Fixed
- Light theme: text on primary buttons (Scan, Remove selected) was dark on the blue accent; it is now white. Screenshots refreshed without the baked-in window border.

## [1.1.0] - 2026-10-22

First open-source release (MIT). Earlier builds were a paid product; this release removes licensing entirely, so every feature is free.

### Added
- Finds dead shortcuts (.lnk), internet shortcuts (.url) to local files, and symbolic links and junctions on the desktop, Start menu, taskbar pins and any folder you add.
- Review-first removal with Recycle Bin, backup copy, removal log and a History page with Restore.
- Offline drives and non-checkable shortcuts are never ticked or removed on their own.
- Light and dark themes; `DeadLinks.exe <folder>` command line.
- Self-contained single-file exe (.NET 10 included).

### Removed
- Licence-key activation, the licence dialog, evaluation limits and the licence-server connection. Everything is unlocked.

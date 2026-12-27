# Changelog

What changed in each version of Google Calendar Widget, newest first. Versions 1.0.0 to 1.1.1 were never tagged; their dates are the days the version number was raised in `package.json`.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- Tray menu switch **Start with the computer** (Windows and macOS). It stays on for everyone who has it now. The widget no longer turns it back on after you turn it off.

### Fixed

- New users now land on the sign-in page, not on Google's advertising page for Calendar. The same goes for logging out.
- macOS: the download is now signed as a whole, so its signature is valid. It is still not checked by Apple.
- macOS: closing the window and opening it again no longer leaves a second, broken tray icon.

### Changed

- Updated Electron from 38 to 45, which gets security updates. It needs macOS 13 or newer.
- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps. The hire and sponsor text was removed.

## [1.1.7] - 2026-09-20

### Added

- Two tray menu items, right above Quit: **Support this widget** and **Need a custom build?**
- Windows, macOS and Linux builds are now made on GitHub Actions and ship together with each release.
- Docs: a Sponsor button and a support section in the README.

## [1.1.6] - 2025-09-05

### Changed

- Updated Electron and electron-builder.

## [1.1.5] - 2025-08-21

### Fixed

- The installed app now stays on top of other windows as it should.

## [1.1.4] - 2025-03-02

### Added

- More calendar views in the right-click menu. The widget remembers the last view you picked.

### Changed

- Updated styles.

### Fixed

- Some small bugs.

## [1.1.3] - 2024-01-08

### Fixed

- More style fixes.

## [1.1.2] - 2023-09-17

### Fixed

- The calendar's height.

## [1.1.1] - 2023-09-16

### Added

- Dark mode and a layout for narrow windows.

### Fixed

- Some style issues.

## [1.1.0] - 2023-09-15

### Changed

- Black background and fixed colours.
- Limits on the window's smallest and largest size.

## [1.0.2] - 2023-08-16

### Added

- App icons and a Reload item in the menu.

### Changed

- Cleaner look, with some of Google Calendar's buttons hidden.

### Fixed

- Navigation inside the widget.

## [1.0.0] - 2023-08-10

### Added

- First version: Google Calendar as a small desktop widget for Windows, macOS and Linux.

[Unreleased]: https://github.com/p32929/google-calender-widget/compare/v1.1.7...master
[1.1.7]: https://github.com/p32929/google-calender-widget/releases/tag/v1.1.7
[1.1.6]: https://github.com/p32929/google-calender-widget/releases/tag/1.1.6
[1.1.5]: https://github.com/p32929/google-calender-widget/releases/tag/1.1.5
[1.1.4]: https://github.com/p32929/google-calender-widget/releases/tag/1.1.4
[1.1.3]: https://github.com/p32929/google-calender-widget/releases/tag/1.1.3
[1.1.2]: https://github.com/p32929/google-calender-widget/releases/tag/1.1.2

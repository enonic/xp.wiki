## 5.3.0 (unreleased)

### Added

- Exports include timestamps and permissions. (XP-861, XP-920)
- New command in toolbox: Dump (XP-892)
- The language property have been added to json content in the Content JavaScript API (XP-881)

### Changed

- All 'tools' commands have been rewritten in Java and moved to 'toolbox'.  This makes all the commands work on Windows as well. (XP-911, XP-912, XP-913, XP-915, XP-916, XP-917, XP-918)
- Exports and imports uses names instead of file-paths. (XP-947)

### Fixed

- In exports, `isNull` was not a legal attribute for numbers. (XP-901)
- Deleting a snapshot using only `before` parameter threw an exception. (XP-946)
- ContentSelector wizard got into a repeating loop, adding double set of values, when working with six or more content (XP-882)


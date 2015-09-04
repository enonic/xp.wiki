## 6.0.0 (unreleased)

### Added

- A Publishing Wizard (XP-419)
- New script features: getBean, toNative and global variables (XP-485)
- Indexing configuration to replace html_part (XP-567)
- PortalResponse made immutable (XP-616)
- Upgrade scripts for 6.0 (XP-645)
- SiteService, SiteDescriptor and several other site features to replace Module functionality. (XP-647)
- Added sorting to the Content Selector input type (XP-709)

### Changed

- Portal - Create image url function signature changed by adding a scale parameter. (XP-75)
- Portal - Image url endpoint has been changed by adding a scale part. (XP-75)
- Portal - Identify regions by name instead of position. (XP-217)
- XML Schema - "component" suffix removed from part, page, layout and image.  form-item-set renamed to item-set.  (XP-628)
- Enable sorting by clicking on "sort icon" in grid (XP-718)

### Fixed

- Logging of arrays in controllers not working (XP-1366)
- Comma not allowed in content name (XP-1314)
- Shoud encode path in URL functions (XP-1345)

### Removed

- Admin - Removed install/uninstall/update a module from UI. (XP-624)
- Removed unnecessary Component interface (com.enonic.xp.rendering.Component). Implemented Renderable directly instead. (XP-692)
- Remove module.name from script globals (replaced by app.name) (XP-1286)

### Deprecated

- N/A

### Security

- N/A

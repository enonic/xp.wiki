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
- File module.xml renamed to site.xml (XP-655)
- Format modification of site.xml (XP-660)
- Site config and meta steps are contained in SiteDescriptor instead of Module (XP-665)
- Removed cms folder in modules (XP-668)
- Enable sorting by clicking on "sort icon" in grid (XP-718)

### Fixed

- N/A

### Removed

- Admin - Removed install/uninstall/update a module from UI. (XP-624)
- Removed unnecessary Component interface (com.enonic.xp.rendering.Component). Implemented Renderable directly instead. (XP-692)

### Deprecated

- N/A

### Security

- N/A

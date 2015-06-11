## 6.0.0 (unreleased)

### Added

- Creation of SiteDescriptor containing the site form and meta steps (XP-650)
- Creation of SiteService and SiteServiceImpl to retrieve SiteDescriptor (XP-664)
- Added sorting to the Content Selector input type (XP-709)

### Changed

- Portal - Identify regions by name instead of position. (XP-217)
- Portal - Create image url function signature changed by adding a scale parameter. (XP-75)
- Portal - Image url endpoint has been changed by adding a scale part. (XP-75)
- File module.xml renamed to site.xml (XP-655)
- Format modification of site.xml (XP-660)
- Removed cms folder in modules (XP-668)
- Site config and meta steps are contained in SiteDescriptor instead of Module (XP-665)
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

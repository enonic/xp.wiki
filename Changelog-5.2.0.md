## 5.2.0 (unreleased)

### Added

- Support for deleting empty user stores

### Changed

- Improved detection of media type for uploaded content.
- Image selector in the Content Wizard will not render images until it's expanded for the first time

### Fixed

- Script - Object export does not work the same as module.export.
- TinyMCE editor didn't show glowing effect upon getting focus.
- Set default value to "true" for allow-child-content in content-type.xml
- When deleting a published content with children, the children are not marked for deletion
- Deletion of published content will not delete the unpublished children
- Reindex script usage is incorrect and optional values are not handled

### Removed

- N/A

### Deprecated

- N/A

### Security

- N/A

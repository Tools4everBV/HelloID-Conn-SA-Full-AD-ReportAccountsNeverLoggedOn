# Change Log

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## [2.0.0] - 2026-02-19

### Added
- Added workflow for release and CHANGELOG.md
- Added required field to dynamic form to prevent accidental form submission
- Added default header to datasource script following best practices
- Added config.json for datasource configuration

### Changed
- Renamed datasource from "AD-user-generate-table-report-never-logged-on" to "AD-Get-All-Users-Never-Logged-On"
- Renamed task from "AD-export-report-accounts-never-logged-on" to "AD account - report users never logged on"
- Applied generic error handling format to all scripts
- Updated README.md to adhere with template and improved documentation structure
- Refactored all-in-one setup script with improved code structure
- Updated dynamic form layout and field configuration
- Fixed AdUsersReportOu default value in datasource

### Removed
- Removed the export task to the agent server (task now only generates report without export)
- Removed INFO.md file (information integrated into README.md)
- Removed samAccountName from data model
- Removed linked access groups from form configuration

## [1.0.2] - 2022-08-03

### Added
- Added version number to README.md
- Added config.json for task configuration
- Added new task script structure for accounts that have never logged on

### Changed
- Updated code for SA-agent and auditlogging
- Refactored all-in-one setup script with improved structure
- Improved error handling and logging in task script

### Removed
- Removed deprecated mapping.json file
- Removed old export task script structure

### Fixed
- Updated to use exact category name instead of matching (2022-09-12)

## [1.0.1] - 2021-11-04

### Added
- Added forum link to README.md
- Added version number to documentation
- Added INFO.md with project information
- Added inputs.json and mapping.json for data source configuration
- Added duplicate form modus support

### Changed
- Generated all-in-one script with newest export script
- Updated all-in-one script with new script layout
- Refactored PowerShell data source structure
- Improved script output by replacing color output with PowerShell write-information/warning/error output
- Moved global variable definitions to top of script
- Updated README.md with improved documentation
- Restructured task and datasource files with proper naming convention

### Fixed
- Fixed bug in creating data sources (2021-01-14)

## [1.0.0] - 2020-12-01

### Added
- Initial release with delegated form for reporting AD accounts that never logged on
- All-in-one setup script (createform.ps1) for automated deployment
- Manual resources including:
  - Dynamic form configuration (dynamicform.json)
  - PowerShell data source for retrieving users never logged on
  - Task script for exporting report
- README.md with getting started guide and manual resources

### Changed
- Moved createform.ps1 to All-in-one setup directory
- Updated getting started instructions and manual resources documentation

### Removed
- Removed unnecessary post-setup steps from documentation
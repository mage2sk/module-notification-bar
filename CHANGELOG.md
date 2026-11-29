# Changelog

All notable changes to this extension are documented here. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.23] - 2026-11-29

### Added
- PHP 8.5 support. Magento 2.4.9 runs on PHP 8.5; the module was linted and its unit tests pass on PHP 8.5 with no deprecation notices.

### Fixed
- The notification bar edit form no longer uses null as an array key when it reopens after a failed save, which PHP 8.5 deprecates.

## [1.0.22] - 2026-10-30

### Changed
- Released under the MIT License: this module is free and open-source software.

## [1.0.21] - 2026-10-06

### Changed
- The close button has a 4px corner radius instead of 6px and a 44px wide tap area that fills the bar height on every screen size; on Luma the global 8px button radius no longer applies to it. From 769px up the bar text keeps 48px of space on each side so it never runs under the button.

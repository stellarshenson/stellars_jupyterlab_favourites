# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.6] - 2026-09-06

### Changed

- Theme dependency `galaxalabs_jupyterlab_concrete_light_theme` replaced with `galaxalabs_jupyterlab_titanium_light_theme`, following the rename of that theme's repository and packages. The old distribution is frozen at 1.0.14

## [1.0.5] - 2026-09-05

### Added

- `galaxalabs_jupyterlab_concrete_light_theme` and `galaxalabs_jupyterlab_steel_light_theme`, the light counterparts of the Concrete and Steel dark themes

### Fixed

- Theme dependencies named the repositories rather than the distributions, so `stellars_jupyterlab_darcula_theme` and `stellars_jupyterlab_sublime_theme` could not be resolved from PyPI and the metapackage failed to install
- README package counts corrected, 18 to 39 extensions and 4 to 9 fixes

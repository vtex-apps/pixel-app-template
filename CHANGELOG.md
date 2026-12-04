# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Pin vulnerable transitive dependencies to patched versions (VSC-1411174)

### Fixed

- Pin `node-releases` to 2.0.44 so the react builder installs on builder-hub's Node 16
- Restore the `uuid/v4` entrypoint on uuid 11.1.1 so deep imports keep working

### Changed

- Update GitHub actions/cache to v4

### Added

- Add interface for newsletter subscription event

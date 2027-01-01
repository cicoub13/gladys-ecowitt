# Changelog

## [Unreleased]

## [1.1.6] - 2027-01-01

### Security

- The `ws` WebSocket library is updated to 8.23.4, which fixes two denial of
  service vulnerabilities (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr).

## [1.1.5] - 2026-12-18

### Security

- The Docker image is now based on Alpine 3.25, which fixes the BusyBox and
  OpenSSL vulnerabilities of the previous base image.
- The `ws` WebSocket library is updated to 8.23, which fixes a memory-exhaustion
  denial of service (GHSA-37g9-w4hg-h9qr).
- BusyBox is upgraded in the Docker image, which fixes a heap buffer overflow
  in `wget` (CVE-2026-124747).

## [1.1.4] - 2026-11-30

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [1.1.3] - 2026-10-28

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [1.1.2] - 2026-10-13

### Changed

- Maintenance release: dependency and build updates, no functional change.

## [1.1.1] - 2026-10-13

### Fixed

- **Local polling mode now refreshes your readings on its own.** The gateway
  was only read during a discovery or a connection test, so the devices you
  created did not update. The integration now reads the gateway every 30 or
  60 seconds, as set in the polling interval, and refreshes every created
  device. Nothing to do on your side: existing devices are refreshed as they
  are.
- After creating a device, values that rarely change (battery, signal, yearly
  rain…) now show up with the next reading instead of staying empty until
  they change.

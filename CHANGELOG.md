# Changelog

Notable changes to the Docker WireGuard server are documented here.

## 2026-11-30

### Fixed

- Preserve the original deployment or upgrade classification when
  retrying a failed anonymous usage report on a later startup.

## 2026-09-07

### Changed

- Switched automatic public IPv4 detection to HTTPS with
  `api.ipify.org` as a fallback. The lookup rejects redirects and
  malformed responses.

## 2026-07-09

### Added

- Added anonymous aggregate deployment and upgrade counts. Opt out with
  `VPN_DISABLE_USAGE_COUNTS=1`.

## 2026-04-06

### Added

- Added support for bind-mounting the configuration file at `/vpn.env`.
  Settings in the mounted file take precedence over `--env-file`.

## 2026-03-28

### Added

- Added AMD64, ARM64, and ARMv7 images with persistent VPN data,
  automatic key setup, and the `wg_manage` client helper.
- Added automatic fallback to `wireguard-go` when kernel WireGuard is
  unavailable.
- Added IPv6 support for VPN clients when the host has a routable IPv6
  address and Docker IPv6 is enabled.

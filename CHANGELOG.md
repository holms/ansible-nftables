# Changelog

## v1.0.0 (2026-11-28)

Initial release.

### Added

- Structured accept rules (`name`, `port`, `protocol`, `source`) compiled
  into a single `inet`-family nftables configuration covering IPv4 and IPv6.
- Secure defaults: input policy drop, loopback/established/invalid handling,
  ICMPv6 Neighbor Discovery, configurable ICMP echo.
- SSH lockout protection, on by default.
- Kernel syntax validation (`nft -c`) before configuration replacement.
- Boot persistence via the distro `nftables` systemd unit.
- Optional firewalld disablement.
- Molecule tests on Debian 12/13, Ubuntu 24.04, Rocky Linux 9/10, Fedora 42,
  against ansible-core 2.16 and 2.22.

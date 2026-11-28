# Changelog

## v1.2.0 (2026-11-28)

### Added

- `protocol` accepts a list (`[tcp, udp]`); multi-protocol port rules render
  as `meta l4proto { tcp, udp } th dport …`.
- `port` is optional when `source` is set: source-only rules allow all
  traffic from that source (`ip saddr X accept`), optionally limited by
  `protocol` (`meta l4proto udp`). Rules with neither port nor source are
  rejected.
- Molecule coverage for multi-protocol and source-only rules plus three new
  invalid-rule cases.

## v1.1.0 (2026-11-28)

### Fixed

- Applying the role no longer flushes the whole ruleset: the generated
  configuration now creates-then-deletes only the `inet filter` table, so
  tables owned by Docker, libvirt, Kubernetes, fail2ban and friends survive.
- The apply handler runs `nft -f` atomically instead of `systemctl restart
  nftables`, whose `ExecStop` flushes the entire ruleset on both the Debian
  and RHEL families and opens a no-firewall window.
- Broken Galaxy downloads badge replaced by working Galaxy version and
  downloads badges.

### Added

- `source` accepts a single IP address without a prefix length.
- `port` accepts ranges (`"8000-8100"`) and lists mixing ports and ranges,
  with bounds validated.
- `nftables_forward_extra_rules` and `nftables_output_extra_rules` escape
  hatches for the forward and output chains.
- Molecule coverage: foreign-table preservation, single-IP sources, port
  ranges, extra chains rules and rejection of invalid rule entries.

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

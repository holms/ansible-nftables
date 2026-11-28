# ansible-nftables

[![Galaxy](https://img.shields.io/badge/dynamic/json?label=galaxy&url=https%3A%2F%2Fgalaxy.ansible.com%2Fapi%2Fv1%2Froles%2F43747%2F&query=summary_fields.versions%5B0%5D.name&logo=ansible)](https://galaxy.ansible.com/holms/nftables)
[![Galaxy downloads](https://img.shields.io/badge/dynamic/json?label=downloads&url=https%3A%2F%2Fgalaxy.ansible.com%2Fapi%2Fv1%2Froles%2F43747%2F&query=download_count&logo=ansible)](https://galaxy.ansible.com/holms/nftables)
[![Molecule](https://github.com/holms/ansible-nftables/actions/workflows/molecule.yml/badge.svg)](https://github.com/holms/ansible-nftables/actions/workflows/molecule.yml)

Dead-simple structured firewall rules, compiled into a proper modern
[nftables](https://nftables.org) configuration. Write this:

```yaml
nftables_rules:
  - { name: ssh, port: 22 }
  - { name: web, port: [80, 443] }
  - { name: dns, port: 53, protocol: [tcp, udp] }
  - { name: mysql, port: 3306, source: "10.0.0.0/8" }
  - { name: wg, port: 51820, protocol: udp, source: ["10.0.0.0/8", "fd00::/8"] }
  - { name: office, source: "198.51.100.0/24" }
```

Get an atomic, boot-persistent `inet`-family ruleset covering IPv4 and IPv6
in one place — with correct secure defaults you don't have to think about:

- input policy `drop`, with loopback, `established/related` and invalid-state
  handling already in place
- **IPv6 Neighbor Discovery allowed** — the detail most hand-rolled
  configurations miss, silently breaking IPv6
- **SSH lockout protection** — the SSH port is always accepted unless you
  explicitly opt out (see below)
- syntax validated against the kernel (`nft -c`) before the config file is
  ever replaced
- no raw nftables syntax required for the common cases

If you need something this role can't express, look at
[ipr-cnrs.nftables](https://github.com/ipr-cnrs/nftables), which exposes the
full nftables syntax instead.

## Requirements

- ansible-core >= 2.16
- Tested on Debian 12/13, Ubuntu 24.04, Rocky Linux 9/10, Fedora 42.
  Any Linux distribution with nftables and systemd should work.

## Rule format

Each entry in `nftables_rules`:

| Field | Required | Default | Description |
|---|---|---|---|
| `name` | yes | — | Becomes the rule comment. Letters, digits, space, dash, dot, underscore. |
| `port` | yes* | — | Port number, range `"START-END"`, or a list mixing both. *Required unless `source` is set. |
| `protocol` | no | `tcp` | `tcp`, `udp`, or a list like `[tcp, udp]`. The default `tcp` only applies when a `port` is present. |
| `source` | no | anywhere | IP address, CIDR, or a list of either. IPv4 and IPv6 are detected automatically. |

All rules are accepts in the input chain; everything else is dropped by policy.
A rule with only `source` (no `port`) allows all traffic from that source —
optionally limited by `protocol`. A rule with neither `port` nor `source` is
rejected, since it would accept everything.

## Role variables

| Variable | Default | Description |
|---|---|---|
| `nftables_rules` | `[]` | Structured accept rules, see above. |
| `nftables_input_policy` | `drop` | Input chain policy. |
| `nftables_forward_policy` | `accept` | Forward chain policy. **Deliberately not `drop`**: an inet-family forward drop silently breaks Docker/Kubernetes networking, because a drop in any netfilter hook wins over accepts in the ip-family rules those tools program. |
| `nftables_output_policy` | `accept` | Output chain policy. |
| `nftables_allow_icmp_echo` | `true` | Answer IPv4/IPv6 ping. |
| `nftables_ssh_protection` | `true` | Always accept the SSH port so applying the role can't lock you out of new sessions. Set `false` only if you know what you're doing. |
| `nftables_ssh_protection_port` | `{{ ansible_port \| default(22) }}` | Port the SSH protection applies to. Follows a non-standard `ansible_port` automatically. |
| `nftables_input_extra_rules` | `[]` | Escape hatch: raw nftables statements appended to the input chain. |
| `nftables_forward_extra_rules` | `[]` | Escape hatch: raw nftables statements appended to the forward chain. |
| `nftables_output_extra_rules` | `[]` | Escape hatch: raw nftables statements appended to the output chain. |
| `nftables_disable_firewalld` | `true` | Stop and disable firewalld if present. firewalld and this role both program nftables; running both is chaos. |
| `nftables_config_file` | `/etc/nftables.conf` on Debian/Ubuntu, `/etc/sysconfig/nftables.conf` on the RHEL family | Where the generated configuration is written. The default follows what the distro's `nftables` systemd unit actually loads. |
| `nftables_service_name` | `nftables` | systemd unit managing boot-time restoration. |

## Example playbook

```yaml
- hosts: webservers
  become: true
  vars:
    nftables_rules:
      - { name: ssh, port: 22 }
      - { name: web, port: [80, 443] }
  roles:
    - holms.nftables
```

Resulting `/etc/nftables.conf` (abridged):

```
table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;
        iifname "lo" accept comment "loopback"
        ct state invalid drop comment "invalid"
        ct state established,related accept comment "established"
        icmpv6 type { nd-neighbor-solicit, ... } accept comment "ipv6-neighbor-discovery"
        tcp dport 22 accept comment "ssh-protection"
        tcp dport 22 accept comment "ssh"
        tcp dport { 80, 443 } accept comment "web"
    }
    ...
}
```

## Warning: firewalls can lock you out

`ct state established,related` means your *current* session always survives
applying this role, and `nftables_ssh_protection` keeps new SSH sessions
working. But if you disable the protection and don't open your SSH port,
you will lock yourself out. Test against a VM first.

On apply the role replaces only its own `inet filter` table, atomically via
`nft -f`. Tables programmed by other tools (Docker, libvirt, Kubernetes,
fail2ban, ...) are left untouched.

What is *not* safe is the distro `nftables` systemd unit: on both the Debian
and RHEL families `systemctl stop` and `restart nftables` flush the *entire*
kernel ruleset, wiping everyone's tables and leaving a no-firewall window.
On the RHEL family `systemctl reload nftables` flushes everything too. To
reload rules, re-run the role or run `nft -f <config>` yourself.

## Testing

```
pip install -r requirements.txt
ansible-galaxy collection install -r molecule/default/requirements.yml
molecule test                       # all distros
MOLECULE_PLATFORM=molecule-debian13 molecule test   # one distro
```

Tests run against real systemd containers on Podman and verify the rules
are live in the kernel, not just written to disk.

## License

MIT

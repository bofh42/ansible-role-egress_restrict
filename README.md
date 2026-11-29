# egress_restrict

Keep AI agents off your LAN: per-user outbound firewall for Linux (nftables).

Ansible role that restricts outbound network traffic for selected local users on
RHEL 10 using nftables, while leaving firewalld fully functional. Built for hosts
where AI agents (or anything else you do not fully trust) run under their own
user: they get the public web on the allowed ports and nothing of your network.

## What it does

For every UID listed in `egress_restrict_uids`, outbound traffic is limited to:

- **TCP 80 and 443 to public internet addresses only**
- DNS (UDP/TCP 53) to the host's configured resolvers (from `/etc/resolv.conf`)
  plus any listed in `egress_restrict_dns_servers`, and only those
- optionally the same TCP ports to selected LAN hosts/networks
  (`egress_restrict_lan_allow`, empty by default)

- optionally loopback: everything, or only selected TCP/UDP ports (off by default)

Everything else is rejected with an ICMP "administratively prohibited" error,
including all traffic to private and local address ranges, even on ports 80/443:

| IPv4 (denied)                       | IPv6 (denied)                   |
|-------------------------------------|---------------------------------|
| `10.0.0.0/8` (RFC1918)              | `::1/128` (loopback)            |
| `172.16.0.0/12` (RFC1918)           | `fe80::/10` (link-local)        |
| `192.168.0.0/16` (RFC1918)          | `fc00::/7` (ULA)                |
| `127.0.0.0/8` (loopback, see below) | `fec0::/10` (old site-local)    |
| `169.254.0.0/16` (link-local)       | `ff00::/8` (multicast)          |
| `100.64.0.0/10` (CGNAT)             | `::/128` (unspecified)          |
| `0.0.0.0/8`, `224.0.0.0/4`, `240.0.0.0/4` | `::ffff:0:0/96` (IPv4-mapped) |
| `198.18.0.0/15` (benchmarking, VPN fake-IP) | `64:ff9b::/96`, `64:ff9b:1::/48` (NAT64) |
| `192.0.0.0/24` (IETF protocol assignments) | `2002::/16` (6to4), `2001::/32` (Teredo) |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (TEST-NET) | `2001:db8::/32` (doc), `100::/64` (discard) |

NAT64 prefixes are blocked because on a DNS64/NAT64 network they reach
internal IPv4 hosts; 6to4/Teredo addresses embed IPv4 addresses.

Other users on the host are not affected.

## How it works

- The rules live in their own nftables table, `inet egress_restrict`. firewalld
  only manages its own `inet firewalld` table, so `firewall-cmd --reload` and
  firewalld restarts do not touch these rules, and these rules do not touch
  firewalld's.
- Traffic is matched by socket owner (`meta skuid`) in the output hook, so only
  locally generated traffic from the listed UIDs is filtered.
- The users' subordinate UID ranges from `/etc/subuid` (matched by user name
  or numeric UID) are filtered too. Otherwise a rootless container with
  `--network=host` and a non-root container user (or `unshare -U` with a uid
  map) creates host sockets owned by a subuid and bypasses the filter.
  Ranges served by sssd/FreeIPA (subid via NSS) are not read; re-run the role
  after editing `/etc/subuid`.
- Allowed DNS resolvers and loopback exceptions come first, then the own-address
  reject, inbound replies and `egress_restrict_lan_allow`, then the
  private/local rejects. The private/local rejects come before the rest of the chain, and the 80/443 accept rules
  additionally require a public destination. Private addresses (except the
  `egress_restrict_lan_allow` entries on the allowed ports) are denied
  regardless of rule order or already-established connections.
- Rules are loaded by a dedicated systemd unit, `egress-restrict.service`. The
  stock `nftables.service` is deliberately **not** used: on RHEL it conflicts
  with firewalld, and its stop/reload actions run `flush ruleset`, which would
  remove firewalld's rules as well.
- The unit starts before `network-pre.target`, so the restrictions are active
  before networking comes up. Stopping the unit deletes only the
  `egress_restrict` table.
- The unit has `DefaultDependencies=no` and `IgnoreOnIsolate=yes`, so it is
  not stopped at shutdown/reboot; the rules stay until the end.
- Each (re)load is atomic; the ruleset is validated with `nft -c` before
  Ansible writes it to the host. The handlers only ever reload (never
  restart), so a role run never leaves an unfiltered gap.
- Lost reloads are caught: every start/reload writes the sha256 of the loaded
  file to `/run/egress-restrict.loaded`. At the end of each run the role
  flushes pending handlers, compares that value with the file, and reloads on
  mismatch. This covers a play that failed after the template task (Ansible
  then skips the queued handlers, and later runs see no file change).
- Fail-closed for user services: a drop-in makes `user@<uid>.service` of each
  restricted UID `Requires=`/`After=` the filter. If the filter fails to load
  or is stopped, the users' systemd managers (and their lingering services)
  do not run. Note: `systemctl stop|restart egress-restrict` therefore also
  stops/restarts those user managers; use `reload` to apply changes. Login
  sessions (SSH, console) are not covered by this and stay unfiltered if the
  unit fails.

## Files installed on the host

| Path                                          | Purpose                    |
|-----------------------------------------------|----------------------------|
| `/etc/nftables/egress-restrict.nft`           | nftables ruleset (template)|
| `/etc/systemd/system/egress-restrict.service` | loads/unloads the ruleset  |
| `/etc/systemd/system/user@<uid>.service.d/egress-restrict.conf` | user manager requires the filter |
| `/run/egress-restrict.loaded` (written by the unit) | sha256 of the ruleset last loaded |

## Role variables

Defaults in `defaults/main.yml`:

```yaml
# Numeric UIDs whose outbound traffic is restricted.
# Empty = nobody is restricted (the role warns); set it in your playbook.
egress_restrict_uids: []

# Also restrict the users' subordinate UID ranges from /etc/subuid.
egress_restrict_subuid_auto: true

# user@<uid>.service requires the filter (stale drop-ins are removed).
egress_restrict_require_for_user_manager: true

# TCP ports allowed to public (non-private / non-local) destinations.
egress_restrict_tcp_ports:
  - 80
  - 443

# Private/local hosts or networks allowed on the same TCP ports as the internet.
egress_restrict_lan_allow: []
#  - 192.168.10.20
#  - 10.49.12.0/24
#  - fd00:10::/64

# Use the nameservers configured in /etc/resolv.conf on the target host.
egress_restrict_dns_auto: true

# Additional DNS resolvers to allow, merged with the auto-detected ones.
egress_restrict_dns_servers: []
#  - 192.168.10.53
#  - fd00:10::53
```

`egress_restrict_lan_allow` opens exactly the ports of `egress_restrict_tcp_ports`
(TCP only) to the listed addresses; every other port and every other private/local
address stays blocked. The rules sit right before the private/local rejects and
have no `ct state` match, so the whole connection passes, not just its first
packet. The host's own addresses are rejected earlier and stay blocked even if
listed here (open them with the loopback settings). Entries are IPv4 or IPv6
addresses or networks in CIDR notation; `nft -c` rejects invalid ones before the
ruleset is installed.

With `egress_restrict_dns_auto: true` the role reads `/etc/resolv.conf` on each
target host and allows exactly the `nameserver` addresses found there (IPv6
zone suffixes such as `%eth0` are stripped). Entries in
`egress_restrict_dns_servers` are added on top. Only port 53 to these addresses
is opened; every other private/local destination stays blocked. The play prints
the resulting list, or a warning if it is empty.

### Loopback

```yaml
# Allow all loopback traffic (127.0.0.0/8, ::1). Off by default.
egress_restrict_allow_loopback: false

# Loopback ports to open when egress_restrict_allow_loopback is false.
egress_restrict_loopback_tcp_ports: []
#  - 3000
#  - 8080
egress_restrict_loopback_udp_ports: []
```

"Loopback" here means `127.0.0.0/8`, `::1` **and every IPv4 and IPv6
address of the host itself** (LAN, public, global IPv6 incl. rotating
privacy-extension addresses, ULA, link-local), matched with
`fib daddr type local` against the live routing table. All loopback
settings below (allow all, port lists, deny lists, privileged ports) apply
to these addresses the same way. Own addresses that are not opened are
rejected, also on the ports open to the internet. No address needs to be
known at rollout; new or changed addresses are covered immediately.

By default loopback is blocked like every other local address. This also
blocks local dev servers, databases reached over TCP, HTTP-based MCP servers,
IDE integrations and localhost login callbacks. Unix sockets are not affected
by nftables and keep working.

- `egress_restrict_allow_loopback: true` opens all of loopback. The restricted
  users can then reach every service listening on loopback, including services
  owned by other users (local databases, admin interfaces).
- The port lists open only selected ports. Each listed port works in both
  directions: the restricted users can connect to it on loopback, and servers
  they run on that port can answer local clients. Replies are matched with
  `ct direction reply`, so binding a listed port as the *source* port cannot
  be used to reach other loopback ports.

### Privileged loopback ports

```yaml
egress_restrict_loopback_deny_privileged: true
```

When loopback is opened (fully or through the port lists), all loopback ports
0-1023, TCP and UDP, stay blocked. Deny wins, so e.g. port 80 in
`egress_restrict_loopback_tcp_ports` stays blocked while this is `true`.
Allowed DNS resolvers are matched before this rule, so a resolver on
`127.0.0.1:53` listed in resolv.conf keeps working. Like the deny lists, only
new connections (`ct direction original`) are matched.

### Loopback ports that always stay blocked

```yaml
egress_restrict_loopback_deny_tcp_ports:
  - 22     # ssh
  - 25     # smtp
  - 111    # rpcbind (nfs)
  - 139    # smb (netbios session)
  - 445    # smb
  - 465    # smtp submission over TLS
  - 514    # syslog (tcp)
  - 587    # smtp submission
  - 601    # syslog reliable (RFC 3195)
  - 631    # ipp (cups)
  - 1514   # wazuh agent communication
  - 1515   # wazuh agent enrollment
  - 1883   # mqtt
  - 2049   # nfs
  - 2181   # zookeeper
  - 2375   # docker api (plain)
  - 2376   # docker api (tls)
  - 2379   # etcd client
  - 2380   # etcd peer
  - 3306   # mysql / mariadb
  - 3389   # rdp
  - 4460   # ntp nts-ke (network time security key exchange)
  - 5432   # postgresql
  - 5666   # nrpe (nagios remote plugin executor)
  - 5672   # rabbitmq amqp
  - "5900-5999"  # vnc
  - 5984   # couchdb
  - "6000-6063"  # x11
  - 6379   # redis / valkey
  - 6443   # kubernetes api
  - 6514   # syslog over TLS
  - 8086   # influxdb
  - 8200   # hashicorp vault
  - 8428   # victoriametrics
  - 8500   # hashicorp consul
  - 8883   # mqtt over TLS
  - 9090   # cockpit (also prometheus default)
  - 9092   # kafka
  - 9100   # prometheus node_exporter
  - 9200   # elasticsearch / opensearch http
  - 9300   # elasticsearch / opensearch transport
  - 10250  # kubelet
  - 11211  # memcached
  - 15672  # rabbitmq management
  - 20048  # nfs mountd
  - 26379  # redis sentinel
  - 27017  # mongodb
  - 33060  # mysql x protocol
egress_restrict_loopback_deny_udp_ports:
  - 111    # rpcbind (nfs)
  - 123    # ntp
  - 137    # netbios name service (smb)
  - 138    # netbios datagram (smb)
  - 323    # chronyd command port (chronyc)
  - 514    # syslog
  - 631    # ipp (cups browsing)
  - 1514   # wazuh agent communication (udp mode)
  - 2049   # nfs (v3 over udp)
  - 11211  # memcached
  - 20048  # nfs mountd
  - 51820  # wireguard (adjust to your ListenPort)
```

These ports are rejected on loopback whenever loopback is opened, either fully
or through the port lists. Deny wins: a port in both an allow list and a deny
list stays blocked. The rules match `ct direction original` only, so they block
new connections to these ports but never interfere with replies to local
clients that happen to use one of these numbers as an ephemeral source port.
If loopback is not opened at all, these rules are not generated (everything on
loopback is blocked anyway). Set a list to `[]` to drop its rules.

UIDs are matched numerically, so the users do not need to exist (or be
resolvable via NSS/sssd) when the ruleset is loaded.

## Requirements

- RHEL 10 (or compatible) with nftables; firewalld may be running
- Ansible 2.16 or later (ansible-core, `ansible.builtin` only)
- Privilege escalation (`become: true`)

## Example playbook

```yaml
- hosts: rhel10_servers
  become: true
  roles:
    - role: egress_restrict
      vars:
        egress_restrict_uids:
          - 6667  # claude (AI coding agent)
          - 6668  # hermes (AI agent)
          - 6669  # opencode (AI coding agent)
```

## Verification

```bash
# Both tables should be present
nft list tables

# Rules survive a firewalld reload
firewall-cmd --reload && nft list table inet egress_restrict

# Must fail (private destination)
sudo -u claude env -u http_proxy -u https_proxy curl -m 3 -sI http://192.168.1.1

# DNS via the allowed resolvers must work
sudo -u hermes getent hosts example.com

# Must work (public destination on 443)
sudo -u hermes curl -sI https://example.com

# Watch the counters
nft list chain inet egress_restrict restricted_out
```

## Notes and limitations

- **DNS:** the resolver list is taken from `/etc/resolv.conf` at the time the
  role runs. If it later changes (e.g. NetworkManager/DHCP assigns new
  resolvers), re-run the role. If the host points at `127.0.0.53` or another
  loopback stub, that address is allowed too, since it is what resolv.conf says. DNS-over-TLS (853) and DNS-over-HTTPS to other
  servers are not covered by this exception.
- **HTTP/3 (QUIC)** uses UDP 443 and is blocked; clients fall back to TCP.
- **Inbound services:** with `egress_restrict_allow_inbound_replies: true`
  (default), servers run by these users can answer remote clients, including
  clients on private networks (`ct direction reply`, i.e. only connections the
  client opened). Which ports are reachable is up to firewalld. Replies to the
  host's own addresses still follow the loopback rules. With `false`, LAN
  clients get a timeout because the replies are rejected. Small side channel:
  a LAN host that sends a UDP datagram to such a user's port can get an answer.
- **Bypasses:** the restriction is per UID. Make sure the restricted users have
  no sudo rights, no setuid helpers that switch user, and no access to the
  container runtime socket.
- **Proxies:** a proxy on loopback is unreachable unless its port is in
  `egress_restrict_loopback_tcp_ports`. A proxy on an RFC1918 address is
  reachable only if it is in `egress_restrict_lan_allow` and listens on one of
  `egress_restrict_tcp_ports` (e.g. 443); a proxy on 3128 needs that port in
  `egress_restrict_tcp_ports`, which opens it to the internet too.
- **Git over SSH** (port 22) is blocked. Use HTTPS remotes.

## License

GPL-2.0-or-later, see `LICENSE`.
Copyright (C) 2026-present Peter Tuschy (foss@bofh42.de)

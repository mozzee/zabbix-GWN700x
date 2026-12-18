# Zabbix templates for Grandstream GWN700x routers

Zabbix template for monitoring **Grandstream GWN7001, GWN7002 and GWN7003** Multi-WAN VPN routers over SNMP,
with a built-in dashboard.

The template is generic. It learns each router's normal WAN count and CPU core count, and alerts on optional
features (PPPoE, Multi-WAN, DDNS, routing, AP controller) only when they stop after having run. Site-specific
details such as port names, WAN interfaces and ISP bandwidth are set per host with macros.

| | |
|---|---|
| Template | `Grandstream GWN700x by SNMP` |
| Zabbix | 7.0 or later (export format 7.0; imports into 7.2 and 7.4) |
| SNMP | v3 recommended, v2c supported, v1 not supported |
| Built and tested on | GWN7003, firmware 1.0.11.63 (Net-SNMP 5.9.4) |
| Contents | 99 items, 5 discovery rules (25 item prototypes), 55 triggers, a 4-page dashboard |

## Repository layout

```
zabbix-grandstream-gwn700x/
├── README.md                                   This file
└── zbx_template_grandstream_gwn700x_snmp.yaml  Template with dashboard (import this)
```

## What it monitors

**Availability**
- ICMP reachability, loss and response time; SNMP agent availability
- Optional external checks of each WAN's public IP or DDNS name (reachability, loss, latency)
- Optional HTTPS check of the web GUI

**WAN and routing** (Grandstream router MIB and MIB-II)
- WAN IPv4 and IPv6 addresses, number of WANs holding an IP, WAN IP changes
- Default gateway (alerts when it disappears or changes, which is how a failover shows)
- Routing table size

**System**
- Model, firmware, serial number, MAC, uptime and reboots, firmware changes
- CPU utilization from raw tick counters (user, system, softirq, iowait), per-core load, load average
- Memory (total, available, cached, buffers), RAM-backed filesystems
- Router clock drift against the Zabbix server (NTP problems)

**Ports and interfaces** (discovered automatically)
- Link state, traffic in bits per second, packets, multicast, errors, discards, speed, MTU
- Utilization against the link speed or a per-interface ISP bandwidth you set
- Link-down alerts only on an up-to-down change, so unused ports stay quiet; WAN ports raised to High

**Clients and wireless**
- Wired clients (Grandstream client table), wireless clients, ARP neighbors, sudden client drops
- SSIDs pushed to managed GWN access points, with an alert on weak or no encryption

**Services and security**
- 17 firmware processes (netifd, dnsmasq, procd, ubusd, mwan3track, pppd, zebra, cfmanager, AP controller,
  client tracking, nginx, ntpd, logd, crond, DDNS updater, DPI, LLDP) plus the firmware's own snmpd process checks
- SNMP authentication failures (wrong keys, unknown users, bad communities)

## Quick start

1. Enable SNMP on the router (see [Router configuration](#router-configuration)).
2. Check access from the Zabbix server or proxy:
   ```bash
   snmpget -v3 -l authPriv -u <user> -a SHA -A '<auth key>' -x AES -X '<priv key>' <router> 1.3.6.1.2.1.1.1.0
   ```
3. In Zabbix go to **Data collection → Templates → Import**, choose
   `zbx_template_grandstream_gwn700x_snmp.yaml`, keep **Update existing** and **Create new** ticked, and import.
4. Create the host with an SNMP interface (see [Zabbix host configuration](#zabbix-host-configuration)) and link
   **Grandstream GWN700x by SNMP**.
5. Set the per-host macros you need (see [Per-host macros](#per-host-macros)).
6. Open the dashboard from **Monitoring → Hosts → Dashboards** in the router's row.

## Router configuration

### SNMP

Web GUI: **Maintenance → SNMP**.

1. Enable SNMP.
2. Prefer **SNMPv3**. Under user management add a read-only user:
   - Authentication: **SHA** (MD5 works but is weaker)
   - Encryption: **AES** (DES works but is weaker, and some newer Linux builds no longer support DES)
   - Allowed Source IP: the address the Zabbix server or proxy polls from. When polling over the internet,
     this is the Zabbix side's **public** IP.
3. If the router is polled through a WAN, allow inbound UDP 161 on that WAN only from the Zabbix address.

SNMPv2c also works with this template, but its community string travels in plain text. Use it only on a
management VLAN, through a VPN, or from a Zabbix proxy on the router's LAN. SNMPv1 is not supported because it
has no 64-bit interface counters.

## Zabbix host configuration

**Data collection → Hosts → Create host**

| Field | Value |
|---|---|
| Host name | A unique name, for example `GWN7003-HQ` |
| Templates | `Grandstream GWN700x by SNMP` |
| Interface | SNMP: router IP, or DNS name with **Connect to: DNS** for a dynamic IP; port 161 |
| SNMP version | SNMPv3 |
| Security name | the SNMPv3 user |
| Security level | authPriv |
| Authentication protocol / passphrase | SHA / `{$SNMP.AUTH}` |
| Privacy protocol / passphrase | AES / `{$SNMP.PRIV}` |
| Use combined requests | On (turn off if the router times out) |

Store the passphrases as **secret** host macros (`{$SNMP.AUTH}`, `{$SNMP.PRIV}`) so they are hidden in the
UI and in exports.

## Per-host macros

Most macros work as they are. These are the ones to set per router.

### Port labels

GWN700x routers do not report physical port numbers over SNMP. Each port appears as a VLAN interface `eth0.N`
of the internal switch, next to `br-lan` (LAN bridge), `pppoe-wanN` (PPPoE sessions) and `eth0` (switch-to-CPU
trunk). Give them readable names for the dashboard:

```
{$IF.LABEL:"eth0.9"}       = P1 LAN
{$IF.LABEL:"eth0.3"}       = P8 WAN ISP-A
{$IF.LABEL:"pppoe-wan0"}   = ISP-A PPPoE
{$IF.LABEL:"eth0.4"}       = P9 WAN ISP-B
{$IF.LABEL:"br-lan"}       = LAN bridge
{$IF.LABEL:"eth0"}         = CPU trunk
```

To find which `eth0.N` is which physical port, connect or disconnect a cable and watch the **Ports** dashboard
page: the tile changes color within a minute. The `eth0.N` numbering is not the same as the port number on the
front panel. Labels are applied when interface discovery runs, so after setting them go to the host's
**Discovery** list and click **Execute now** on *Network interfaces discovery*.

To match `eth0.N` to a WAN, compare the WAN IPs in **Latest data → WAN IPv4 addresses** with the router's WAN
status page. The interface carrying a PPPoE session has MTU 1492 and a `pppoe-wanN` interface on top of it.

### WAN interfaces and ISP bandwidth

```
{$GWN.WAN.IFNAME.MATCHES}       = ^(pppoe-wan0|eth0\.3|eth0\.4)$     link-down on these becomes High
{$IF.BW.MBPS:"pppoe-wan0"}      = 100                                   ISP-A plan in Mbps
{$IF.BW.MBPS:"eth0.4"}          = 50                                    ISP-B plan in Mbps
```

For a PPPoE WAN, set the bandwidth on the `pppoe-wanN` interface, which carries the internet traffic.
PPPoE and VLAN interfaces report a link speed of 0, so utilization and bandwidth alerts on them only work once
`{$IF.BW.MBPS:"…"}` is set.

### External WAN checks (optional)

```
{$GWN.WAN1.PUBLIC.IP} = <WAN1 public IP or DDNS name>
{$GWN.WAN2.PUBLIC.IP} = <WAN2 public IP or DDNS name>
```

Then enable the six disabled **WAN1:** and **WAN2:** items. They ping each WAN from the Zabbix side, so an ISP
outage is visible even while the router stays reachable over the other WAN. Use a DDNS name for a dynamic IP.

### Optional overrides

| When | Set |
|---|---|
| You want a fixed WAN count instead of the learned one | `{$GWN.WAN.EXPECTED}` = number of WANs |
| Some processes should not be monitored on this router (for example a site without PPPoE, Multi-WAN or DDNS) | `{$GWN.PROC.IGNORE}` = `pppd,mwan3track,dynamic_dns_upd` (comma-separated; also closes their open alerts) |
| A single process should not be monitored (alternative form) | `{$GWN.PROC.CHECK:"<process>"}` = `0` |
| An interface should never raise link-down | `{$IFCONTROL:"<ifname>"}` = `0` |
| You know the normal minimum number of clients | `{$GWN.CLIENTS.MIN}` = that number |
| Higher-latency path (satellite, long-haul) | `{$ICMP_RESPONSE_TIME_WARN}` = seconds, e.g. `0.4` |

### How the template adapts to each router

- **WAN count:** "WAN link down" compares the current number of WANs holding an IPv4 address with the highest
  number seen in the last `{$GWN.WAN.BASELINE}` (1 day). A single-WAN router and a dual-WAN router both work
  without changes. After a WAN is removed for good, its alert clears once that period has passed, or set
  `{$GWN.WAN.EXPECTED}`.
- **CPU cores:** counted from the router and used to scale the load-average threshold.
- **Feature processes** (pppd, mwan3track, DDNS updater, zebra, AP controller, client tracking, ntpd, DPI,
  LLDP): alert only when a process that was running stops, and clear when it runs again. Routers that never use a
  feature never alert for it. pppd, mwan3track and the DDNS updater are suppressed while "WAN link down" is
  active, because the firmware stops them with the WAN. To switch off several process checks on one router, list
  them in `{$GWN.PROC.IGNORE}`, for example `pppd,mwan3track,dynamic_dns_upd`.
- **Core processes** (procd, ubusd, netifd, dnsmasq, logd, nginx, cfmanager): alert whenever missing.
- **Ports:** link-down alerts fire only on an up-to-down change, so ports that were never connected stay quiet.

## Dashboard

The SNMP template includes the dashboard **GWN700x router overview**, opened per host from **Monitoring → Hosts →
Dashboards**.

| Page | Content |
|---|---|
| Overview | Status tiles (reachability, active WANs, default gateway, uptime, clients), gauges (CPU, memory, ping loss, ping time), identity strip (WAN IPs, model, firmware, serial, load), port link-state honeycomb, graphs for CPU, memory, PPPoE and LAN traffic, clients, ping, WAN count, forwarding and load |
| Ports | One tile per port for link state, traffic in and out, utilization, link speed and errors |
| Interfaces | Traffic, utilization, errors and discards for all interfaces, plus per-interface traffic graphs |
| Services and health | One tile per monitored process, router clock, SNMP authentication failures, filesystem use, TCP and IP error graphs |

## Macro reference

| Macro | Default | Description |
|---|---|---|
| `{$CPU.UTIL.CRIT}` | `85` | CPU utilization threshold, %. |
| `{$GWN.CLIENTS.DROP.PCT}` | `50` | Alert when clients drop this % below the previous hour. |
| `{$GWN.CLIENTS.MIN}` | `0` | Minimum expected wired clients. Set to your normal floor after a few days. |
| `{$GWN.HTTPS.PORT}` | `443` | Web GUI HTTPS port. |
| `{$GWN.PROC.CHECK}` | `1` | Process checks on (1) or off (0). Use context, e.g. {$GWN.PROC.CHECK:"pppd"}=0. |
| `{$GWN.PROC.IGNORE}` | (empty) | Comma-separated processes not monitored on this host, e.g. pppd,mwan3track,dynamic_dns_upd. Also closes their open alerts. |
| `{$GWN.PRTABLE.NOT_MATCHES}` | `^(smbd\|nmbd)$` | Firmware process checks to ignore. |
| `{$GWN.SNMP.AUTHFAIL.MAX}` | `0` | SNMP auth failures allowed per 5-minute poll. |
| `{$GWN.TIME.DIFF.MAX}` | `60` | Maximum allowed clock difference, seconds. |
| `{$GWN.WAN.BASELINE}` | `1d` | Look-back period used to learn the normal WAN count. |
| `{$GWN.WAN.EXPECTED}` | `0` | Expected number of WANs with an IPv4 address. 0 = learn it automatically from the last {$GWN.WAN.BASELINE}. |
| `{$GWN.WAN.IFNAME.MATCHES}` | `^pppoe-wan[0-9]+$` | Regex of WAN interface names; their link-down alerts become HIGH. Default covers PPPoE WANs. Set per host, e.g. ^(pppoe-wan0\|eth0\.3\|eth0\.4)$ |
| `{$GWN.WAN1.PUBLIC.IP}` | (empty) | WAN1 public IP or DDNS name for external checks. |
| `{$GWN.WAN2.PUBLIC.IP}` | (empty) | WAN2 public IP or DDNS name for external checks. |
| `{$GWN.WLAN.INSECURE.MATCHES}` | `^(none\|open\|wep.*\|psk\+.*\|.*tkip.*)$` | Security modes considered weak. |
| `{$ICMP_LOSS_WARN}` | `20` | ICMP loss warning threshold, %. |
| `{$ICMP_RESPONSE_TIME_WARN}` | `0.2` | ICMP response time warning threshold, seconds. |
| `{$IF.BW.MBPS}` | `0` | Interface bandwidth override in Mbps (context per interface, e.g. {$IF.BW.MBPS:"pppoe-wan0"}=100). 0 = use link speed. |
| `{$IF.DISCARDS.WARN}` | `50` | Interface discards per second threshold. |
| `{$IF.ERRORS.WARN}` | `2` | Interface errors per second threshold. |
| `{$IF.LABEL}` | (empty) | Friendly port name shown on the dashboard. Set per interface with context, e.g. {$IF.LABEL:"eth0.4"}=WAN2. |
| `{$IF.UTIL.MAX}` | `90` | Interface utilization threshold, %. |
| `{$IFCONTROL}` | `1` | Link-down alerting (1 on, 0 off). Context per interface. |
| `{$LOAD_AVG_PER_CPU.MAX.WARN}` | `3` | Load per core threshold. Set high because kernel threads inflate load on this platform. |
| `{$MEMORY.UTIL.MAX}` | `90` | Memory utilization threshold, %. |
| `{$NET.IF.IFADMINSTATUS.MATCHES}` | `^1$` | Discover only administratively enabled interfaces. |
| `{$NET.IF.IFNAME.MATCHES}` | `^.*$` | Interfaces to discover. |
| `{$NET.IF.IFNAME.NOT_MATCHES}` | `^(lo\|tunl0\|gre0\|gretap0\|erspan0\|ip_vti0\|ip6_vti0\|sit0\|ip6tnl0\|ip6gre0\|dummy[0-9]*\|ifb[0-9]+\|nas[0-9]+\|(lan\|wan)_int[0-9]+_if)$` | Kernel placeholder interfaces to ignore. |
| `{$SNMP.TIMEOUT}` | `5m` | Time without SNMP data before alerting. |
| `{$VFS.FS.FSNAME.NOT_MATCHES}` | `^(/dev\|/sys\|/proc)$` | File systems to ignore. |
| `{$VFS.FS.FSTYPE.MATCHES}` | `.+4$\|hrStorageFixedDisk` | hrStorageFixedDisk only. |
| `{$VFS.FS.PUSED.MAX.CRIT}` | `95` | File system critical threshold, %. |
| `{$VFS.FS.PUSED.MAX.WARN}` | `85` | File system warning threshold, %. |

## Trigger reference

Interface and filesystem triggers are created per discovered object; `{#IFNAME}`, `{#FSNAME}` and `{#SSID}`
are replaced with the real names.

| Severity | Trigger |
|---|---|
| Disaster | GWN700x: All WAN links down |
| High | GWN700x: No default route |
| High | GWN700x: Process dnsmasq is not running |
| High | GWN700x: Process netifd is not running |
| High | GWN700x: Process procd is not running |
| High | GWN700x: Process ubusd is not running |
| High | GWN700x: Unavailable by ICMP ping |
| High | GWN700x: WAN link down (fewer WAN IPs than normal) |
| High | GWN700x: WAN1 unreachable from Zabbix |
| High | GWN700x: WAN2 unreachable from Zabbix |
| High | SSID {#SSID} [{#BAND}]: weak or no encryption |
| Average | GWN700x: High memory utilization |
| Average | GWN700x: Process cfmanager is not running |
| Average | GWN700x: Process mwan3track is not running |
| Average | GWN700x: Process pppd is not running |
| Average | GWN700x: Process zebra is not running |
| Average | GWN700x: Web management (HTTPS) is not responding |
| Average | Interface {#IFNAME}: Link down |
| Average | {#FSNAME}: Space critically low |
| Warning | GWN700x: Firmware process check failed for {#PROC.NAME} |
| Warning | GWN700x: High CPU utilization |
| Warning | GWN700x: High ICMP ping loss |
| Warning | GWN700x: High ICMP ping response time |
| Warning | GWN700x: Load average is too high |
| Warning | GWN700x: No SNMP data collection |
| Warning | GWN700x: Process clients_center is not running |
| Warning | GWN700x: Process controller is not running |
| Warning | GWN700x: Process crond is not running |
| Warning | GWN700x: Process dynamic_dns_upd is not running |
| Warning | GWN700x: Process logd is not running |
| Warning | GWN700x: Process nginx is not running |
| Warning | GWN700x: Process ntpd is not running |
| Warning | GWN700x: Router clock is out of sync |
| Warning | GWN700x: Router has been restarted |
| Warning | GWN700x: SNMP authentication failures |
| Warning | GWN700x: Sudden drop in connected clients |
| Warning | GWN700x: WAN1 latency above {$ICMP_RESPONSE_TIME_WARN}s |
| Warning | GWN700x: WAN1 packet loss above {$ICMP_LOSS_WARN}% |
| Warning | GWN700x: WAN2 latency above {$ICMP_RESPONSE_TIME_WARN}s |
| Warning | GWN700x: WAN2 packet loss above {$ICMP_LOSS_WARN}% |
| Warning | GWN700x: Wired clients below expected minimum |
| Warning | Interface {#IFNAME}: High bandwidth usage |
| Warning | Interface {#IFNAME}: High discard rate |
| Warning | Interface {#IFNAME}: High error rate |
| Warning | {#FSNAME}: Space low |
| Info | GWN700x: Default gateway changed |
| Info | GWN700x: Firmware version changed |
| Info | GWN700x: Process gsdpi is not running |
| Info | GWN700x: Process lldpd is not running |
| Info | GWN700x: Router hardware replaced (serial number changed) |
| Info | GWN700x: Routing table changed |
| Info | GWN700x: System name has changed |
| Info | GWN700x: WAN IP address changed |
| Info | Interface {#IFNAME}: Link renegotiated at lower speed |
| Info | SSID {#SSID} [{#BAND}]: security mode changed |

## Tuning and troubleshooting

**Items show "Not supported"**
Hover over the red icon for the reason. A different model or firmware may not expose every OID. Disable the
item on that host, or collect a walk (see [Checking a new model or firmware](#checking-a-new-model-or-firmware)) and compare it with a working router.

**SNMP timeouts**
Most items use the classic single-OID format, which follows the global timeout in
**Administration → General → Timeouts → SNMP agent** (or the proxy's own timeouts). Raise it to about 10 s for
routers polled over the internet. On the host's SNMP interface, turning off **Use combined requests** or lowering
**Max repetition count** to 5 can help a busy router. Avoid very high timeouts: Zabbix retries, so an unreachable
router can hold a poller for several times the timeout.

**High CPU during polling**
SNMP table walks are the heaviest requests for these routers. The process list (every 2 minutes), ARP table and
client table (every 5 minutes) are the largest. Raise their update intervals on the template if CPU stays high.

**Load average looks high but CPU is fine**
Kernel networking threads raise load average on this platform (about 4 on 2 cores was observed as normal).
The load trigger allows 3 per core by default; judge by CPU utilization first.

**WAN link down right after linking a router**
The WAN baseline needs history. If a router really has fewer WANs than another router you monitor, nothing is
wrong; each router is compared only with itself. Set `{$GWN.WAN.EXPECTED}` if you prefer a fixed number.

## Checking a new model or firmware

Before relying on the template for another GWN700x model or firmware, walk the router from the Zabbix server or
proxy and compare the output with a working router:

```bash
read -rsp 'Auth key: ' AUTH; echo; read -rsp 'Priv key: ' PRIV; echo
V3="-v3 -l authPriv -u <user> -a SHA -A $AUTH -x AES -X $PRIV -t 10 -r 2"
snmpbulkwalk $V3 -Cr25 -Cc -On <router> .1           > walk_numeric.txt
snmpbulkwalk $V3 -Cr25 -Cc -On <router> .1.3.6.1.4.1 > walk_enterprise.txt
unset AUTH PRIV V3
```

The template relies mainly on these branches:

| OID branch | Used for |
|---|---|
| `1.3.6.1.4.1.42397.1.3.1` | Grandstream device info: model, firmware, serial, WAN IPs, uptime |
| `1.3.6.1.4.1.42397.1.2` | Grandstream wired and wireless clients, managed SSIDs |
| `1.3.6.1.2.1.2` and `1.3.6.1.2.1.31` | Interfaces (IF-MIB) |
| `1.3.6.1.2.1.4` | Routes, ARP, IP counters |
| `1.3.6.1.2.1.25` | Uptime, clock, CPU cores, storage, process list (HOST-RESOURCES-MIB) |
| `1.3.6.1.4.1.2021` | CPU ticks, memory, load, firmware process checks (UCD-SNMP-MIB) |
| `1.3.6.1.6.3.15` | SNMPv3 authentication failure counters |

Walks contain WAN and LAN IPs and client MAC addresses. Mask them before sharing outside your team.

## Limitations

- Physical port numbers are not exposed by the router; ports are identified by their `eth0.N` interface and the
  optional labels.
- NAT session count, per-WAN Multi-WAN policy state, VPN tunnel state and PoE per-port power are not available
  over SNMP on the tested firmware. To track a VPN peer,
  add the peer as its own Zabbix host with an ICMP check and make it depend on this router.
- The router does not send SNMP traps on the tested firmware. A fallback trap item is included in case a later
  firmware does.
- The SSID table's state column is undocumented by Grandstream and is kept for change tracking only.

## Security notes

- Use SNMPv3 with SHA and AES, a dedicated read-only user, and an Allowed Source IP.
- Do not expose UDP 161 to the whole internet; restrict it to the Zabbix address.
- SNMP walks contain WAN and LAN IPs and client MAC addresses. Mask them before sharing outside your team.

## Changelog

**1.0.1**
- `{$GWN.PROC.IGNORE}`: one comma-separated macro to switch off several process checks per host.
- Setting a process to ignored also closes its open alert.
- WAN IP value refreshes every 10 minutes even when unchanged, so WAN triggers re-evaluate after template changes.

**1.0.0**
- Initial release: SNMP template and dashboard for GWN7001/7002/7003.
- Generic behavior: learned WAN count, detected CPU cores, transition-based alerts for optional feature
  processes.

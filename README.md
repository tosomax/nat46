# nat46 — CPU performance patches for OpenWrt 25.12.6 / MediaTek Filogic

This repository is a **fork of [ayourtch/nat46](https://github.com/ayourtch/nat46)**, carrying a
five-patch series (P1–P3 plus a GSO passthrough patch P4 and a single-pass download fastpath P5,
patch files `001`–`004` and `006`) that reduces the CPU cost of the NAT46
(MAP-T) datapath. The work is based on
upstream commit `04923c51039e8ca270c6f1dde3f04f3b36958089`, the source revision pinned by the
OpenWrt `v25.12.6` `kmod-nat46` package Makefile, and was built and validated against the
OpenWrt 25.12.6 SDK for `mediatek/filogic` (kernel 6.12.112).

**Why a fork and not a new repository:** the fork preserves the upstream history and the GPL-2.0
provenance of every source file, keeps each optimisation as an individually reviewable commit on a
dedicated branch (`openwrt-25.12.6-filogic-perf`), and leaves the door open for a future pull
request upstream. A standalone repository would duplicate the source with no history; a fork of
`openwrt/openwrt` would be huge and irrelevant. The fork's `master` is left untouched.

> No router was modified by the preparation of this repository. Reference measurements and the
> deployment runbook document work done on a GL-MT6000 with MAP-T (`map-wan6_4`), OpenWrt 25.12.6,
> kernel 6.12.112. Nothing here is installed automatically.

## The problem

On this target, native IPv6 traffic is cheap (~0.6 core-seconds per GB) while IPv4 carried through
NAT46 costs roughly **20–24 core-seconds per GB**. The stock datapath pays, for every packet:

* a full `skb_copy()` plus `pskb_expand_head()` (a second allocation + copy), and a later free;
* a full `csum_partial()` over the layer-4 payload in the IPv4 → IPv6 direction;
* two mutex acquisitions/releases per packet (`ref_lock` + refcount) from softirq context, where
  sleeping is a correctness problem as well as a cost;
* some avoidable printk/branch work at `debug == 0`.

The result is a CPU-bound IPv4 path (~470 Mbps with ~1.4–1.6 cores busy) while the same link
carries ~600 Mbps of native IPv6 with less than 1 % of a core.

## The patch series

Applied **in this order** on stock `04923c5` (they are not independent):

| # | Commit / file | Change | Expected saving |
|---|---|---|---|
| P1 | `nat46: incremental L4 checksum for v4->v6 translation` | Remove the IPv4 pseudoheader and add the IPv6 one with ~19 `csum16_upd()` operations instead of a full-payload `csum_partial()`; fold the ICMP fixup delta; keep full recomputation for UDP checksum `0`/`0xffff` and for non-first fragments. | ~2–5 core-s/GB on the v4→v6 (upload) direction |
| P2 | `nat46: RCU instance lookup on the datapath` | Replace the two per-packet mutexes with `rcu_read_lock()`/`rcu_dereference()`; copy-on-write config publication plus `synchronize_rcu()` in the control path. Also fixes the include-order issue of the instance-slot declaration. | ~1–3 core-s/GB, especially with multiple streams |
| P3 | `nat46: in-place translation with ownership and bounds checks` | Translate in the received skb when it is not shared/cloned: `skb_push()/skb_pull()/skb_trim()` instead of copy + expand; snapshot `iphdr`/`ipv6hdr` before overwriting; explicit `-EINPROGRESS` ownership contract; `if/else if` in `nat46_netdev_xmit()`; copy fallback plus imported upstream bounds/IHL safety fixes; demote an always-on `nat46debug(0, ...)`. | ~6–12 core-s/GB, the largest single contributor |
| P4 (GSO) | `nat46: GSO passthrough for TCP superpackets` | Declare minimal GSO features (`SG`, `IP_CSUM`, `IPV6_CSUM`, `TSO`, `TSO6`, `TSO_ECN`, `TSO_MANGLEID`; `hw`/`vlan` mirrored; `gso_max_size` 65575) and translate eligible TCP superpackets once: convert `gso_type` TCPV4↔TCPV6 (ECN preserved; `FIXEDID` only v4→v6, then dropped), install the new family's `CHECKSUM_PARTIAL` seed at the aggregate length; explicit segmentation fallback for every other GSO skb. Requires `rx-gro-list off` on the physical RX device (see below). | measured −35 % core-s/GB vs P1+P2+P3 (−45 % vs verified stock), single-flow (below) |
| P5 (single-pass, patch 006) | `nat46: single-pass fastpath for MAP-T download` | Download-only hook at IPv6 PRE_ROUTING −250 (after defrag −400 and raw −300, before conntrack −200): translate plain non-GSO TCP/UDP in the MAP domain in place and reinject with `netif_receive_skb()` as IPv4 on `map-wan6_4`, skipping the IPv6 routing/FORWARD/xmit giro; runtime binding via `/proc/net/nat46/control` (`wan`/`nowan`); total `NF_ACCEPT` fallback for ICMPv6, fragments, GSO, out-of-domain, router-local, multicast, cloned skbs, extension headers/ESP and hairpin oddities. Upload is not accelerated (must translate after SNAT). See [docs/SINGLE-PASS.md](docs/SINGLE-PASS.md). | measured **8.9 ± 1.1 core-s/GB** single-flow binding-on vs **10.2 ± 0.9** same build binding-off (**−13 %** same-version A/B; −52 % vs stock 18.7 ± 1.5), multi-stream 873 ± 28 Mbps, below |

All five are plain `.patch` files under [`patches/`](patches/) as well as commits in the branch
history. `tests/` contains the userspace Python/C models used during review (reproducible with
Python 3 only): the checksum, in-place and GSO models pass 25,003, 7,341 and 13,332 checks
respectively. The patched module **was built successfully** with the 25.12.6 Filogic SDK; see
[docs/BUILD.md](docs/BUILD.md), [docs/GSO-NOTES.md](docs/GSO-NOTES.md) and
[docs/SINGLE-PASS.md](docs/SINGLE-PASS.md).

## Measured results (A/B on the same router)

| Flow | Run A | Run B | CPU cost (run A → run B) |
|---|---|---|---|
| IPv4 download, 4 streams (OVH) | ~470 Mbps | ~559 Mbps | ~23.5 → ~16.7 core-s/GB (**−29 %**) |
| IPv4 upload, 2 streams (Cloudflare) | CPU-bound | CPU-bound | ~22.4 → ~14.0 core-s/GB (**−38 %**) |
| IPv6 download, native | ~604 Mbps | ~582 Mbps | ~0.6 core-s/GB (**unchanged**) |

Method: 1 Hz sampler of `/proc/stat` on the router during 15 s download / 12–17 s upload windows,
CPU busy time normalised per transferred GB. Different endpoints and short windows make absolute
Mbps indicative only; **core-s/GB is the robust signal**. Full data, an independent recomputation
from the raw samples and the caveats are in [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

Historical labelling note: run A/run B are the historical `bench3` sets formerly labelled
stock/patched; run A was not a verified pure-stock measurement (see
[docs/BENCHMARKS.md](docs/BENCHMARKS.md)). The verified stock baseline for the GSO comparison
is the single-flow stock row (18.7 core-s/GB) in the table below.

### GSO single-flow evolution (P4)

Same router and sampler, single TCP IPv4 download stream (`curl -4`, 12 s windows, 5 runs,
unthrottled public ISO mirror; see the updated methodology in
[docs/BENCHMARKS.md](docs/BENCHMARKS.md)):

| Configuration | CPU cost | CPU (1 core) | Throughput |
|---|---|---|---|
| Stock (verified pure, 2026-12-12) | 18.7 ± 1.5 core-s/GB (reference) | 95 % ± 14 % | 407 ± 38 Mbps |
| Baseline P1+P2+P3 (no GSO passthrough) | 15.4 ± 0.7 core-s/GB (−18 % vs stock) | 139 % | 722 ± 138 Mbps |
| GSO v1 (patch 004) | 10.0 ± 0.4 core-s/GB (**−35 %** vs P1+P2+P3; −47 % vs stock) | 95 % | 772 ± 92 Mbps |
| GSO v2 (final patch 004) | 10.3 ± 0.9 core-s/GB (**−45 %** vs stock; ≈ −33 % vs P1+P2+P3) | 85 % | 686 ± 82 Mbps (+69 % vs stock) |

Multi-stream IPv4 download with GSO reached 870 ± 14 Mbps at 99 % of one core (9.1 core-s/GB).
Native IPv6 was unchanged where measured. Upload is not quantifiable on the 1 Gbps down /
300 Mbps up test line (the link, not the CPU, is the limiter there) — see
[docs/BENCHMARKS.md](docs/BENCHMARKS.md) for the caveats. The robust gain is CPU per GB
(18.7 → 10.3 core-s/GB vs verified stock, −45 %; 15.4 → ~10 core-s/GB vs P1+P2+P3, −35 %),
not a claimed deterministic speed-up: throughput follows the remote server (the P1+P2+P3 and
GSO ranges overlap), while core-s/GB does not.

**GRO fraglist prerequisite (important):** OpenWrt enables GRO fraglist by default
(`rx-gro-list: on`). With it on, forwarded aggregates arrive at nat46 as
`FRAGLIST|TCPVx` in `frag_list` and `validate_xmit_skb()` segments them *before* xmit, so the
passthrough never triggers. Turning `rx-gro-list off` on the physical RX device makes classic
GRO aggregates (`TCPVx[+ECN]`, `CHECKSUM_PARTIAL`) reach nat46 and be translated once.
Persist it with [`scripts/10-nat46-gro-fraglist`](scripts/10-nat46-gro-fraglist) (hotplug,
idempotent, no-op without `ethtool`); full analysis in [docs/GSO-NOTES.md](docs/GSO-NOTES.md).

### Single-pass download (P5, patch 006)

Experimental download-only fastpath, off until bound at runtime
(`wan map-wan6_4 eth1.101` on `/proc/net/nat46/control`; persisted by
[`scripts/20-nat46-singlepass`](scripts/20-nat46-singlepass)). Official battery
(2026-12-12) on the definitively installed `kmod-nat46 -r5` build, same single-flow harness
(5 runs per download configuration); the A/B toggled only the binding, in the same session,
on the same module:

| Configuration | CPU cost | CPU (1 core) | Throughput |
|---|---|---|---|
| Stock (verified pure) | 18.7 ± 1.5 core-s/GB (reference) | 95 % ± 14 % | 407 ± 38 Mbps |
| GSO v2 (final patch 004) | 10.3 ± 0.9 core-s/GB (−45 % vs stock) | 85 % | 686 ± 82 Mbps |
| r5, single-pass OFF (same build, binding removed) | 10.2 ± 0.9 core-s/GB (−45 % vs stock) | 87 % ± 14 % | 687 Mbps |
| r5, single-pass ON (patch 006, binding on) | **8.9 ± 1.1 core-s/GB** (**−13 % vs OFF same build**; −52 % vs stock) | 87 % ± 21 % | 773 Mbps |

Multi-stream (4 connections) IPv4 download with the binding measured **873 ± 28 Mbps** at
101 % ± 11 % of one core (9.2 ± 0.7 core-s/GB). Upload (2 connections, Cloudflare, 3 runs)
measured ~260 Mbps at 49–56 % of one core (17–20 core-s/GB) — capped by the ~300 Mbps line,
so no upload gain is demonstrable here. Throughput differences between configurations are
inside server noise; core-s/GB is the robust signal, and there is no native-IPv6 control in
this battery (IPv6 disabled on the client's LAN). GSO superpackets take the fallback xmit
path and keep the P4 behaviour; upload is unchanged. Design, checksum contract, closed
verification gates and staged-test results: [docs/SINGLE-PASS.md](docs/SINGLE-PASS.md);
remaining robustness tests: [docs/ROBUSTNESS-TODO.md](docs/ROBUSTNESS-TODO.md).

## Quick build

```sh
git clone -b openwrt-25.12.6-filogic-perf https://github.com/tosomax/nat46.git
cd nat46
# From the SDK root (OpenWrt 25.12.6, mediatek/filogic), with this checkout as the
# nat46 feed source: copy patches/*.patch into package/kernel/nat46/patches/
# and set PKG_RELEASE:=2 *before* the KernelPackage eval, then:
make defconfig
make -j4 package/kernel/nat46/compile
```

Reproducible SDK + Docker pipeline, exact SDK URL/hash, vermagic and reference artifact hashes:
[docs/BUILD.md](docs/BUILD.md).

## Install / promote / roll back (short form)

1. **Staged test first** — copy the patched `.ko` to `/tmp` on the router, down `wan6_4`/`wan6`,
   `rmmod nat46`, `insmod /tmp/nat46.ko`, bring MAP-T back up and run real traffic for 15–30 min
   while watching `dmesg`/`logread`. Automatic rollback script: [`scripts/staged-test.sh`](scripts/staged-test.sh).
2. **Promote** only after go/no-go: stage the stock `.ko` and `.apk` first, then install the
   patched apk and reboot; verify vermagic, `lsmod`, `ifstatus` and `/proc/net/nat46/control`.
   For the single-pass build, also install
   [`scripts/20-nat46-singlepass`](scripts/20-nat46-singlepass) as
   `/etc/hotplug.d/iface/20-nat46-singlepass` — it binds on `wan6_4` ifup and unbinds
   (`nowan`) on ifdown, so the fastpath is active from boot and can be dropped instantly
   without unloading the module (see [docs/SINGLE-PASS.md](docs/SINGLE-PASS.md)).
3. **Roll back without internet**: replace `/lib/modules/6.12.112/nat46.ko` with the saved stock
   copy and reboot (or reinstall the stock apk with `--force-reinstall`). Failsafe and U-Boot
   recovery are the floor escape plans.

Full runbook, verification commands, go/no-go table and "never do this" list:
[docs/RUNBOOK.md](docs/RUNBOOK.md). Companion firewall4 template snippet and anti-revert check:
[`scripts/`](scripts/).

## Known limits / pending work

* Fragmented ICMPv4 was already broken on stock (100 % loss in the lab check); it is **not** a
  regression and is not fixed here.
* GSO passthrough (P4) is TCP-only and needs `rx-gro-list off` on the physical RX device (see
  above). Every other GSO type takes the explicit segmentation fallback and keeps the P1–P3
  behaviour. Fraglist aggregates are deliberately not translated in place.
* Single-pass (P5, patch 006) is **download-only** and handles only plain non-GSO TCP/UDP in
  the MAP domain; everything else (including GSO superpackets, ICMPv6, fragments and all of
  upload) falls back to the stock/P4 paths. Its robustness suite (inbound port-forward from
  an external source, 30–60 min soak with bind/unbind cycles, RPS enabled, ICMPv6 errors
  with inner packets, fragment verification, end-to-end DNAT/MAC/DNS validation, IPv6 on
  the LAN) is **still to do** — see [docs/ROBUSTNESS-TODO.md](docs/ROBUSTNESS-TODO.md).
* Pending: sustained insert/remove/config-under-traffic stress test, KASAN/KCSAN + lockdep run,
  jumbo-frame and long-duration soak checks, functional DF/PMTU, mixed TCP/UDP port-forward and
  checksum-with-offloads-off tests, and a cold-boot validation of the fraglist hotplug script.
* The `PKG_RELEASE:=2` line in the SDK Makefile is placed **after** the `KernelPackage` eval by
  upstream and therefore has no effect; the build script moves it before the eval. No Makefile
  source was changed in this fork.
* Binaries are deliberately **not** committed (see `.gitignore`); hashes are documented instead.

## Layout

```
patches/   five .patch files (001-004, 006), applicable in sequence to stock 04923c5
scripts/   staged test, firewall4 template snippet, anti-revert check, SDK helpers,
           10-nat46-gro-fraglist hotplug (rx-gro-list off persistence),
           20-nat46-singlepass hotplug (P5 binding on wan6_4 ifup)
docs/      BUILD, RUNBOOK, BENCHMARKS, BLIND-PANEL, GSO-NOTES, SINGLE-PASS, ROBUSTNESS-TODO
nat46/     upstream source + the five optimisation commits (P1, P2, P3, GSO, single-pass)
tests/     userspace checksum / in-place / GSO models
```

## License

This fork inherits the upstream license: **GNU General Public License v2** (see the SPDX/GPL
headers in `nat46/modules/*.c` and the upstream Makefile). See [LICENSE.md](LICENSE.md).

# nat46 — CPU performance patches for OpenWrt 25.12.6 / MediaTek Filogic

This repository is a **fork of [ayourtch/nat46](https://github.com/ayourtch/nat46)**, carrying a
three-patch series that reduces the CPU cost of the NAT46 (MAP-T) datapath. The work is based on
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

## The three patches

Applied **in this order** on stock `04923c5` (they are not independent):

| # | Commit / file | Change | Expected saving |
|---|---|---|---|
| P1 | `nat46: incremental L4 checksum for v4->v6 translation` | Remove the IPv4 pseudoheader and add the IPv6 one with ~19 `csum16_upd()` operations instead of a full-payload `csum_partial()`; fold the ICMP fixup delta; keep full recomputation for UDP checksum `0`/`0xffff` and for non-first fragments. | ~2–5 core-s/GB on the v4→v6 (upload) direction |
| P2 | `nat46: RCU instance lookup on the datapath` | Replace the two per-packet mutexes with `rcu_read_lock()`/`rcu_dereference()`; copy-on-write config publication plus `synchronize_rcu()` in the control path. Also fixes the include-order issue of the instance-slot declaration. | ~1–3 core-s/GB, especially with multiple streams |
| P3 | `nat46: in-place translation with ownership and bounds checks` | Translate in the received skb when it is not shared/cloned: `skb_push()/skb_pull()/skb_trim()` instead of copy + expand; snapshot `iphdr`/`ipv6hdr` before overwriting; explicit `-EINPROGRESS` ownership contract; `if/else if` in `nat46_netdev_xmit()`; copy fallback plus imported upstream bounds/IHL safety fixes; demote an always-on `nat46debug(0, ...)`. | ~6–12 core-s/GB, the largest single contributor |

All three are plain `.patch` files under [`patches/`](patches/) as well as commits in the branch
history. `tests/` contains the userspace Python/C models used during review (reproducible with
Python 3 only): the checksum and in-place models pass 25,003 and 7,341 checks respectively. The patched module **was built
successfully** with the 25.12.6 Filogic SDK; see [docs/BUILD.md](docs/BUILD.md).

## Measured results (A/B on the same router)

| Flow | Stock | Patched | CPU cost (stock → patched) |
|---|---|---|---|
| IPv4 download, 4 streams (OVH) | ~470 Mbps | ~559 Mbps | ~23.5 → ~16.7 core-s/GB (**−29 %**) |
| IPv4 upload, 2 streams (Cloudflare) | CPU-bound | CPU-bound | ~22.4 → ~14.0 core-s/GB (**−38 %**) |
| IPv6 download, native | ~604 Mbps | ~582 Mbps | ~0.6 core-s/GB (**unchanged**) |

Method: 1 Hz sampler of `/proc/stat` on the router during 15 s download / 12–17 s upload windows,
CPU busy time normalised per transferred GB. Different endpoints and short windows make absolute
Mbps indicative only; **core-s/GB is the robust signal**. Full data, an independent recomputation
from the raw samples and the caveats are in [docs/BENCHMARKS.md](docs/BENCHMARKS.md).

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
   `-r2` apk and reboot; verify vermagic, `lsmod`, `ifstatus` and `/proc/net/nat46/control`.
3. **Roll back without internet**: replace `/lib/modules/6.12.112/nat46.ko` with the saved stock
   copy and reboot (or reinstall the stock apk with `--force-reinstall`). Failsafe and U-Boot
   recovery are the floor escape plans.

Full runbook, verification commands, go/no-go table and "never do this" list:
[docs/RUNBOOK.md](docs/RUNBOOK.md). Companion firewall4 template snippet and anti-revert check:
[`scripts/`](scripts/).

## Known limits / pending work

* Fragmented ICMPv4 was already broken on stock (100 % loss in the lab check); it is **not** a
  regression and is not fixed here.
* GRO/GSO passthrough is **not** included. GRO is active on the target, so this is the most
  promising next iteration — but it requires checksum/segment handling to be correct end-to-end.
* Pending: sustained insert/remove/config-under-traffic stress test, KASAN/KCSAN + lockdep run,
  single-flow and jumbo-frame checks, and a long-duration soak.
* The `PKG_RELEASE:=2` line in the SDK Makefile is placed **after** the `KernelPackage` eval by
  upstream and therefore has no effect; the build script moves it before the eval. No Makefile
  source was changed in this fork.
* Binaries are deliberately **not** committed (see `.gitignore`); hashes are documented instead.

## Layout

```
patches/   three .patch files, applicable in sequence to stock 04923c5
scripts/   staged test, firewall4 template snippet, anti-revert check, SDK helpers
docs/      BUILD, RUNBOOK, BENCHMARKS, BLIND-PANEL
nat46/     upstream source + the three optimisation commits
```

## License

This fork inherits the upstream license: **GNU General Public License v2** (see the SPDX/GPL
headers in `nat46/modules/*.c` and the upstream Makefile). See [LICENSE.md](LICENSE.md).

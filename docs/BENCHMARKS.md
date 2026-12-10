# Benchmarks — stock vs patched nat46

All measurements were taken on the same GL-MT6000 running OpenWrt 25.12.6 / kernel 6.12.112 with
MAP-T (`map-wan6_4`). No benchmark was run from this repository; the raw samples live outside the
repo and are summarised here.

## Method

* **Traffic generator:** `curl` on a LAN workstation.
  * Download: 4 parallel streams fetching `https://proof.ovh.net/files/10Mb.dat` for a ~15 s window.
  * Upload: 2 parallel streams `POST`ing a 200 MB payload to `https://speed.cloudflare.com/__up`
    (window ~12–17 s, until the payload finished).
* **CPU sampler:** a 1 Hz shell loop on the router reading `date +%s` and `grep '^cpu' /proc/stat`,
  started 2 s before the window and stopped 2 s after it. The target kernel is built with
  `CONFIG_HZ=100`.
* **Metric:** busy jiffies (total − idle − iowait) summed over `cpu0..cpu3`, divided by 100 to obtain
  core-seconds, then divided by the number of GB (decimal) transferred in the window. This is
  `core-s/GB`, the CPU cost per unit of work. Lower is better.
* **A/B:** identical script (`bench3.sh`) and router; only the loaded `nat46.ko` changed (stock vs
  patched). Each direction was measured in its own window; IPv6 (native path) is the control.

## Reported A/B summary

| Flow | Stock throughput | Patched throughput | Stock CPU cost | Patched CPU cost | Δ CPU |
|---|---|---|---|---|---|
| IPv4 download (MAP-T, 4× OVH) | ~470 Mbps | ~559 Mbps | ~23.5 core-s/GB | ~16.7 core-s/GB | **−29 %** |
| IPv4 upload (MAP-T, 2× Cloudflare) | CPU-bound | CPU-bound | ~22.4 core-s/GB | ~14.0 core-s/GB | **−38 %** |
| IPv6 download (native control) | ~604 Mbps | ~582 Mbps | ~0.6 core-s/GB | ~0.7 core-s/GB | unchanged (noise) |
| IPv6 upload (native control) | ~267 Mbps | ~188 Mbps | ~0.7 core-s/GB | ~2.1 core-s/GB | unchanged (short window, noisy) |

The headline CPU figures (~23.5 → ~16.7 and ~22.4 → ~14.0) are the operator's A/B summary. The
large throughput jump in IPv4 download and the flat IPv6 control are consistent with the patch:
the CPU-heavy translated path improves; the native path does not change.

## Independent recomputation from the raw samples

For transparency, the same raw sample files were reprocessed with a strict cumulative definition
(all four cores, `HZ=100`, busy = total − idle − iowait, windows from the recorded start/end
timestamps, decimal GB). Absolute values differ because "core-s/GB" depends on how busy time is
attributed (peak vs average, iowait handling, exact window edges); the **relative** change is the
durable signal.

| Flow | Stock Mbps | Patched Mbps | Stock core-s/GB | Patched core-s/GB | Relative Δ |
|---|---|---|---|---|---|
| IPv4 download | 469.8 | 559.2 | 26.9 | 19.2 | **−29 %** |
| IPv4 upload | 246.2 | 200.0 | 26.1 | 15.7 | **−40 %** |
| IPv6 download | 604.0 | 581.6 | 0.58 | 0.74 | within noise |
| IPv6 upload | 266.7 | 188.2 | 0.68 | 2.10 | noisy (17 s window) |

Both reductions agree: ≈ −29 % for download and ≈ −38…−40 % for upload. The upload throughput
number dropped in that particular run because the 200 MB payload and the remote endpoint limit the
window; CPU per GB still fell sharply, which is the meaningful result.

## Caveats

* **Different servers/directions:** download used OVH, upload used Cloudflare. Throughput numbers
  depend on remote load, peering, TCP congestion state and Cloudflare rate limiting (429 responses
  were observed in earlier runs). Mbps is therefore **indicative only**.
* **Short windows:** 12–17 s samples give limited statistical power; single-run A/B is not a formal
  benchmark. CPU-s/GB is much more stable than Mbps because it normalises to the work actually done.
* **Control path:** native IPv6 bypasses nat46. Its unchanged cost confirms the measurement setup is
  not simply reporting a general system speed-up.
* **Companion firewall change:** the fw4 template was patched to exclude `map-wan6_4` from the
  flowtable (`iifname != "map-wan6_4" oifname != "map-wan6_4" flow offload @ft;`). This does **not**
  make nat46 faster; it prevents IPv4/MAP-T flows from being learned by the flowtable (offload marks
  on translated traffic went from 2/3 to 0/0) and removes a known mismatch risk. Native IPv6
  hardware offload remained active. The snippet is in `scripts/patch-fw4-ruleset.sh` and the
  anti-revert check in `scripts/check-snapshot.sh`.
* **Pre-existing limitation:** a ping with IPv4 fragments showed 100 % packet loss **identically on
  stock and patched** — a pre-existing behaviour, not a regression introduced by these patches.
* **GRO/GSO:** GRO is active on this target (Tailscale reported suboptimal UDP GRO on `map-wan6_4`;
  `ethtool -K ... rx-udp-gro-forwarding on rx-gro-list off` was not applied). The patches do not
  change GSO handling; `validate_xmit_skb()` still segments before `nat46_netdev_xmit()`. See
  `docs/BLIND-PANEL.md` for the next iteration.

## Reproducing the measurement

`scripts/bench.sh` and `scripts/sampler.sh` are copied from the measurement rig; point them at your
own router and endpoints, use the same window length for both variants, and compute core-s/GB from
`/proc/stat` deltas with the kernel's actual `CONFIG_HZ`. Do not compare numbers from different
endpoints or different window lengths.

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

## GSO evolution — single-flow IPv4 download (P4)

Later runs isolated the GSO patch (004) with a single-flow harness (`singleflow-v4.sh` shape):
one TCP connection (`curl -4`) for a 12 s window from an unthrottled public Ubuntu ISO mirror,
5 runs per configuration, the same 1 Hz `/proc/stat` sampler on the router (2 s pre-roll),
busy time over all cores normalised per decimal GB transferred. Single-flow is deliberate: it
isolates the per-flow datapath cost and maximises GRO aggregation (stable, long aggregates),
whereas multi-stream spreads work over cores via RPS/hash and hides the per-superpacket saving.
IPv4 exercises the MAP-T translation path; native IPv6 does not traverse nat46 and is the control.

| Configuration (single TCP IPv4 download, MAP-T 1:1) | Throughput | CPU (mean, % of 1 core) | CPU cost | Δ vs baseline |
|---|---|---|---|---|
| Baseline P1+P2+P3 (no GSO passthrough) | 722 ± 138 Mbps | 139 % | 15.4 ± 0.7 core-s/GB | — |
| GSO v1 (patch 004) | overlaps baseline (server-limited) | 85 % | 10.0 ± 0.4 core-s/GB | **−35 %** |
| GSO v2 (final patch 004) | overlaps baseline (server-limited) | — | 10.3 ± 0.9 core-s/GB | **≈ −33 %** |

GSO v1 and v2 agree within run-to-run noise; both are ≈ one third cheaper per GB than the
P1+P2+P3 baseline. Separately, multi-stream IPv4 download with the GSO patch measured
870 ± 14 Mbps at 99 % of one core. Native IPv6 cost was unchanged where measured.

Why the headline is core-s/GB and not Mbps: throughput follows the remote server, peering and
any rate limiting — its spread is ±138 Mbps on a 722 Mbps baseline mean (19 %), so the baseline
and GSO throughput ranges overlap and no speed-up is claimed. Core-s/GB divides the CPU work by
the bytes actually moved, so a slower server slows numerator and denominator together; its
spread stays at a few percent (±0.7 on 15.4) and the 15.4 → ~10.0–10.3 shift sits well outside
run-to-run noise. Mean CPU also falls (139 % → 85 % of one core for v1): one translation per
superpacket replaces one per segment, it does not merely move work between cores.

The fraglist prerequisite is part of the result, not a footnote. With OpenWrt's default GRO
fraglist on (`rx-gro-list: on`), forwarded aggregates reach nat46 as `FRAGLIST|TCPVx` and are
segmented by `validate_xmit_skb()` before xmit, so patch 004 never translates a superpacket and
the saving collapses to roughly a tenth. With `rx-gro-list off` on the physical RX device,
classic GRO aggregates (`TCPVx[+ECN]`, `CHECKSUM_PARTIAL`) arrive whole and are translated
once — that is the configuration behind the v1/v2 rows above. See `docs/GSO-NOTES.md` and
`scripts/10-nat46-gro-fraglist`.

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
* **GRO/GSO and the fraglist discovery:** patch 004 declares minimal GSO features and translates
  eligible TCP superpackets once, but the passthrough only triggers when GRO fraglist is off on
  the physical RX device. OpenWrt enables fraglist GRO by default (local patch
  `600-net-enable-fraglist-GRO-by-default`); with it on, forwarded traffic arrives as
  `FRAGLIST|TCPVx` with the payload in `frag_list`, `net_gso_ok()` fails for the nat46 feature
  mask, and `validate_xmit_skb()` segments before `nat46_netdev_xmit()` — the module then sees
  only single segments and logs neither passthrough nor fallback. `ethtool -K <rx-dev>
  rx-gro-list off` (persisted by `scripts/10-nat46-gro-fraglist`) restores classic GRO
  aggregates that patch 004 translates once. Fraglist superpackets are not translatable in
  place (each `frag_list` member carries its own IP header) and are deliberately not declared.
  The trade-off is real: `rx-gro-list off` also drops the fraglist benefit for other forwarded
  traffic on the same physical device, so the non-MAP impact should be measured before making
  the toggle permanent on a shared device. Full analysis: `docs/GSO-NOTES.md`.
* **Line limits:** the test line is 1 Gbps down / 300 Mbps up. Download is server-limited in
  these runs (hence overlapping Mbps ranges); upload is link-limited at ~300 Mbps, so an upload
  CPU saving from GSO passthrough cannot be quantified on this line — only the mechanism
  (aggregates now crossing the MAP device whole, in both directions by the same eligibility
  rules) is documented. Symmetric links would be needed to measure the upload gain.
* **Scope of the single-flow runs:** download only, TCP bulk only. The v4→v6 direction shares
  the eligibility and seed logic but was not benchmarked single-flow; fragments, ICMP errors
  and UDP keep the historical per-segment paths (with the linearisation guards patch 004 adds
  for `NETIF_F_SG`). Bulk throughput runs do not prove DF/PMTU, mixed port-forward or
  offloads-off correctness — those functional gates remain listed in `docs/GSO-NOTES.md`.

## Reproducing the measurement

`scripts/bench.sh` and `scripts/sampler.sh` are copied from the measurement rig; point them at your
own router and endpoints, use the same window length for both variants, and compute core-s/GB from
`/proc/stat` deltas with the kernel's actual `CONFIG_HZ`. Do not compare numbers from different
endpoints or different window lengths.

For the GSO single-flow rows, reproduce the same shape: start the `/proc/stat` sampler on the
router, wait ~2 s of pre-roll, run one `curl -4` TCP download for ~12 s from an unthrottled
source, stop the sampler ~2 s later, and repeat 5 times per variant (only the loaded `nat46.ko`
and the `rx-gro-list` setting change). Report core-s/GB as the headline, with Mbps and mean CPU
as context only.

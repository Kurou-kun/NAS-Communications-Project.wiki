# Quirks & Troubleshooting

## `-1` means "no reading"

| Value | Meaning |
|---|---|
| `-1` | Prometheus unreachable, an HTTP error, or the exporter does not publish this metric |
| `0` | a genuine zero — an idle NIC, an empty swap |

Zero is never used to mean failure. That distinction is the whole point: before 1.1.0 an unreachable backend rendered as a confident `0.0 %`.

`status` carries the most information:

| `status` | Meaning |
|---|---|
| `1` | Prometheus answered, the target is up |
| `0` | Prometheus answered, the target is **down** |
| `-1` | **Prometheus itself** could not be reached |

```ini
Substitute="1":"up","0":"down","-1":"unreachable"
```

Everything reads `-1` for the first second or two after a skin loads — the first poll has not returned yet.

---

## Everything reads `-1` and never recovers

In order of likelihood:

1. **Wrong `Device=`.** It is matched against the label named by `DeviceLabel=` — `job` unless you changed it. Run `up{job="yourvalue"}` in Prometheus; if it returns nothing, that is your answer.
2. **Wrong `Proxy=`.** Behind a reverse proxy you need `Proxy=1` (HTTPS on 443 by hostname). Direct to Prometheus you need `Proxy=0`, which uses port 9090 unless `URL=` carries one.
3. **The endpoint is not reachable from this machine.** Open `https://your-prometheus/api/v1/query?query=up` in a browser on the Windows box. An IP allowlist that covers your LAN does not necessarily cover a VPN.
4. **Set `Debug=1`** and refresh. The log shows every resolved option, the normalized endpoint, and the reason a gather failed.

## One metric reads `-1` while the rest work

The exporter does not publish it for that host. Common cases:

- `cpu_clock` — no `scaling_frequency` in VMs and most containers
- `cpu_temp` — no hwmon chip matched `TempChip=`, see below
- `net_speed` — virtual interfaces often report nothing

## A measure reads 1 or 0 when you expected a number

**An unrecognised `Data=` value silently falls back to `status`.** Check the spelling against [Metrics Reference](Metrics-Reference).

---

## `cpu_temp` reads `-1` on a host that definitely has sensors

**Prometheus regexes are fully anchored.** `chip=~"coretemp.*"` matches a chip named exactly `coretemp…` and nothing else — it does *not* match `platform_coretemp_0`, which is what Linux actually calls it on many systems. This is why TrueNAS SCALE appeared to have no CPU temperature at all until the default became `.*coretemp.*`.

Find what your host exposes:

```promql
node_hwmon_temp_celsius{job="myserver"}
```

Read the `chip` label, then set `TempChip=` to a pattern with leading `.*`:

```
TempChip=.*coretemp.*
```

The plugin always filters `sensor="temp1"`, so a chip whose package sensor is `temp2` needs a different approach — use `Query=` with raw PromQL.

---

## The `device` label collision

node_exporter uses the label `device` for **NICs, disks and filesystems**. If your scrape config also sets a target label called `device`, the two collide — and Prometheus resolves it by keeping the target's label and renaming the metric's one to **`exported_device`**:

```
node_network_receive_bytes_total{device="myserver", exported_device="eth0", ...}
```

The plugin handles this: when `DeviceLabel=device`, the interface filter switches to `exported_device` automatically.

What it means for you:

- `DeviceLabel=device` works, including the `lo` / `docker*` / `veth*` exclusion
- **Hand-written `Query=` expressions do not get this treatment.** If you filter on `device!~"lo"` in a custom query on such a setup, you are filtering the *host* label and excluding nothing — loopback silently joins your network totals, and `net_speed` reports a docker bridge's 10 Gbit instead of the real NIC
- If you have not set up labels yet, prefer `host` or `node`. They do not collide with anything

---

## Disk numbers look wrong on a NAS

`Mount=` defaults to `/`, which on a NAS is the boot pool — frequently a small SSD at 0% while the actual storage is elsewhere. Point it at a dataset:

```
Mount=/mnt/Data/Torrents
```

To list what is available:

```promql
node_filesystem_size_bytes{job="myserver",fstype!~"tmpfs|overlay"}
```

**On ZFS, a dataset's reported size is its used space plus the pool's free space.** Two datasets in one pool therefore report different totals, and `drive_usedpercent` is per-dataset, not per-pool. That is ZFS semantics, not a plugin bug.

`drive_readspeed` / `drive_writespeed` ignore `Mount=` entirely — node_exporter reports disk I/O per block device, so they sum every disk on the host.

---

## RAM sits at 95% on a healthy host

"Used" is `MemTotal − MemAvailable`. On ZFS the ARC counts as used, and ZFS deliberately fills memory with cache it will hand back under pressure. A TrueNAS box idling at 93% is normal.

---

## Values are a second or two stale

By design. Measures read a cache; a background thread refreshes it every `PollInterval` (default 2000ms). Nothing in a measure's update path touches the network, which is what keeps a slow backend from stalling Rainmeter.

Lowering `PollInterval` below the Prometheus scrape interval (usually 15s) does not make data fresher — it just re-reads the same samples more often.

---

## A newly added measure reads `-1` for one poll

A metric group is only queried once a measure has asked for it. The first `Update()` registers the need; the next gather fetches it.

---

## Installing over a running Rainmeter

The `.rmskin` installer handles it — it closes Rainmeter, replaces the DLL, restarts it. Copying a DLL by hand over one a loaded skin is using will fail, sometimes without an error. Close Rainmeter first.

If you built a fix and the behaviour did not change, check the installed file's **FileVersion**: the installer compares the version resource, so two different builds sharing a version number means the old DLL stays.

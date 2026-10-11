# Metrics Reference

Every `Data=` value, what it returns, and the query behind it. In the PromQL below, `L` is the label named by `DeviceLabel=` (default `job`), `D` is `Device=`, and `M` is `Mount=`.

**All values are node_exporter's raw base units.** The plugin scales nothing — no kB, no MHz, no GiB. Percentages are `0-100`, not `0-1`. Use `AutoScale=1` on the meter for byte counts, and a `Calc` measure for Hz → MHz.

**`-1` means "no reading"**, never a value. See [Quirks & Troubleshooting](Quirks-and-Troubleshooting).

---

## General

| `Data=` | Returns | Unit |
|---|---|---|
| `status` | `1` up, `0` scraped but down, `-1` Prometheus unreachable | — |
| `uptime` | seconds since boot, **and** a formatted string (`3d 4h 12m 8s`) via `GetString` | seconds |
| `load` | 1-minute load average | — |

`uptime` is the one metric with both a number and a string: a `String` meter shows `3d 4h 12m 8s`, while a `Calc` or `IfCondition` sees the number of seconds.

Source: a single selector fetching `up`, `node_boot_time_seconds`, `node_load1` and the memory series together.

## CPU

| `Data=` | Returns | Unit |
|---|---|---|
| `cpu_usage` | utilisation across all cores | % (0-100) |
| `cpu_temp` | average of `sensor="temp1"` on chips matching `TempChip=` | °C |
| `cpu_clock` | average scaling frequency | **Hz** |

```promql
cpu_usage:  100 - avg by (L) (rate(node_cpu_seconds_total{L="D",mode="idle"}[1m])) * 100
cpu_temp:   avg(node_hwmon_temp_celsius{L="D",chip=~"<TempChip>",sensor="temp1"})
cpu_clock:  avg by (L) (node_cpu_scaling_frequency_hertz{L="D"})
```

`cpu_clock` reads `-1` on hosts whose kernel does not expose `scaling_frequency` — common in VMs and containers. For MHz:

```ini
[MeasureClockMHz]
Measure=Calc
Formula=MeasureClock / 1000000
```

## RAM

| `Data=` | Returns | Unit |
|---|---|---|
| `ram_percent` | used / total | % |
| `ram_used` | total − available | bytes |
| `ram_total` | `node_memory_MemTotal_bytes` | bytes |
| `ram_free` | `node_memory_MemAvailable_bytes` | bytes |

"Used" is `MemTotal − MemAvailable`, so caches and buffers count as free — the same number `free -h` calls *available*. On ZFS hosts the ARC counts as used, which is why a healthy TrueNAS sits near 95%.

## Swap

| `Data=` | Returns | Unit |
|---|---|---|
| `swap_percent` | used / total | % |
| `swap_used` | total − free | bytes |
| `swap_total` | `node_memory_SwapTotal_bytes` | bytes |
| `swap_free` | `node_memory_SwapFree_bytes` | bytes |

`swap_percent` reads `0` where no swap is configured (total is 0), not `-1`.

## Network

| `Data=` | Returns | Unit |
|---|---|---|
| `net_download` | receive rate over 1m | bytes/s |
| `net_upload` | transmit rate over 1m | bytes/s |
| `net_speed` | NIC link speed | **bytes/s** |
| `net_downloadtotal` | bytes received since boot | bytes |
| `net_uploadtotal` | bytes sent since boot | bytes |

```promql
net_download: sum (rate(node_network_receive_bytes_total{L="D",<if>!~"lo|docker.*|veth.*|br.*|virbr.*"}[1m]))
net_speed:    max by (L) (node_network_speed_bytes{L="D",<if>!~"..."})
```

All interfaces are summed except loopback, docker, veth and bridges. `<if>` is normally `device` — node_exporter's label for the interface — but becomes `exported_device` when `DeviceLabel=device`; see [Quirks & Troubleshooting](Quirks-and-Troubleshooting).

`net_speed` is **bytes** per second: a 1 Gbit NIC reads `125000000`, 10 Gbit reads `1250000000`. It reports what node_exporter sees, so inside a container that is the veth, not the host NIC.

## Drive

Describes the filesystem named by `Mount=` (default `/`).

| `Data=` | Returns | Unit |
|---|---|---|
| `drive_usedpercent` | (size − avail) / size | % |
| `drive_used` | size − avail | bytes |
| `drive_free` | `node_filesystem_avail_bytes` | bytes |
| `drive_total` | `node_filesystem_size_bytes` | bytes |
| `drive_readspeed` | read rate over 1m, all disks | bytes/s |
| `drive_writespeed` | write rate over 1m, all disks | bytes/s |
| `drive_read` | bytes read since boot, all disks | bytes |
| `drive_write` | bytes written since boot, all disks | bytes |

```promql
size/avail:  {L="D",__name__=~"node_filesystem_size_bytes|node_filesystem_avail_bytes",mountpoint="M",fstype!~"tmpfs|overlay"}
read rate:   sum (rate(node_disk_read_bytes_total{L="D"}[1m]))
```

The capacity four respect `Mount=`; the disk I/O four do **not** — they sum every block device on the host, because node_exporter reports I/O per device, not per mountpoint.

On ZFS, a dataset's `size` is its used space plus the pool's free space, so `drive_total` differs between datasets of the same pool and `drive_usedpercent` is per-dataset rather than per-pool.

## Custom

| `Data=` | Returns |
|---|---|
| `custom` | the first value of whatever `Query=` returns |

Setting `Query=` implies `Data=custom`. `Device=`, `DeviceLabel=` and `Mount=` are not applied — the expression is sent exactly as written.

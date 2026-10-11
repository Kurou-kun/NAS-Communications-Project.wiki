# Configuring Measures

A measure is one metric from one machine:

```ini
[MeasureCpu]
Measure=Plugin
Plugin=NASCP
URL=prometheus.example.com
Device=myserver
Type=prometheus
Proxy=1
Data=cpu_usage
```

Every option below is read on reload, so `DynamicVariables=1` is not needed to change them from a skin variable — a refresh is.

---

## URL

The Prometheus endpoint: hostname, IP, or either with a port.

```
URL=prometheus.example.com
URL=192.168.1.50
URL=192.168.1.50:9090
```

With `Proxy=0` and no port, `:9090` is assumed. The name is handed to WinHTTP as-is; the plugin does not resolve it itself.

## Proxy

```
Proxy=0    ; plain HTTP, port from URL or 9090      (default)
Proxy=1    ; HTTPS on 443, addressed by hostname
```

`Proxy=1` is what you want behind Traefik, nginx or any reverse proxy terminating TLS. It ignores any port in `URL=`.

## Device

Which machine to read. Matched against the label named by `DeviceLabel=`.

```
Device=myserver
```

An empty `Device=` matches nothing and says so in the Rainmeter log.

## DeviceLabel

The Prometheus label `Device=` is matched against.

```
DeviceLabel=job       ; default - matches job="myserver"
DeviceLabel=host      ; matches host="myserver"
```

`job` is the only label stock node_exporter always carries, which is why it is the default. If your scrape config labels targets itself, point this at that label. See [Quirks & Troubleshooting](Quirks-and-Troubleshooting) before choosing the name `device`.

## Mount

Which filesystem the `drive_*` metrics describe. Default `/`.

```
Mount=/
Mount=/mnt/Data/Torrents
```

On a NAS, `/` is the boot pool — usually not what you want to see on your desktop. One host can be read at several mountpoints at once: each `Device` + `Mount` pair is tracked independently, so this is fine:

```ini
[MeasureBootPool]
Measure=Plugin
Plugin=NASCP
URL=prometheus.example.com
Device=nas
Proxy=1
Mount=/
Data=drive_usedpercent

[MeasureDataPool]
Measure=Plugin
Plugin=NASCP
URL=prometheus.example.com
Device=nas
Proxy=1
Mount=/mnt/Data/Torrents
Data=drive_usedpercent
```

Only the `drive_*` metrics look at `Mount=`; everything else ignores it.

## TempChip

`chip=~` regex selecting which hwmon sensor `cpu_temp` averages. Default:

```
TempChip=.*coretemp.*|.*k10temp.*|.*zenpower.*|.*pci.*
```

Prometheus regexes are **fully anchored**, so `coretemp.*` does *not* match a chip named `platform_coretemp_0` — hence the leading `.*`. To see what a host exposes, query `node_hwmon_temp_celsius{job="myserver"}` and read the `chip` and `sensor` labels. The plugin always filters `sensor="temp1"`.

## PollInterval

How often the plugin queries Prometheus, in milliseconds. Default `2000`, minimum `250`.

```
PollInterval=5000
```

This is independent of the skin's `Update=`, which only controls how often meters re-read the cached value. Scrapes are typically 15s apart, so polling much faster mostly buys requests rather than freshness.

Set per measure, but it belongs to the client — the last measure to reload wins for a given host.

## Type

The backend. Only `prometheus` is implemented.

```
Type=prometheus
```

## Data

Which metric to read. See [Metrics Reference](Metrics-Reference) for the full list.

```
Data=cpu_usage
```

**An unrecognised value silently falls back to `status`.** If a measure reads 1 or 0 when you expected a temperature, check the spelling first.

## Query

Raw PromQL, overriding `Data=`.

```
Query=rate(node_cpu_seconds_total{job="myserver",mode="idle"}[1m])
```

The expression is sent verbatim, so `Device=`, `DeviceLabel=` and `Mount=` do not apply — write the label matchers yourself. Only the first value of the result is read, so aggregate to a single series.

## Debug

```
Debug=0    ; errors only (default)
Debug=1    ; full trace - every option, the normalized endpoint, each failure
```

`Debug=1` logs the resolved options on reload, which is the fastest way to confirm a skin variable actually reached the plugin.

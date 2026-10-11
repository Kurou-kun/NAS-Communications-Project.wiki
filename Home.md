# NAS Communications Project

A native C++ [Rainmeter](https://www.rainmeter.net/) plugin that reads hardware metrics from **remote** machines, over HTTP, from [Prometheus](https://prometheus.io/) + [node_exporter](https://github.com/prometheus/node_exporter). Nothing is installed on the Windows box beyond the plugin itself, and nothing is installed on the monitored machine beyond the exporter you probably already run.

It is the remote counterpart to a local hardware plugin: a NAS, a homelab host or a VPS on the other side of a reverse proxy, on your desktop.

## Contents

- **[Installation](Installation)** — install the `.rmskin`, build from source, requirements.
- **[Configuring Measures](Configuring-Measures)** — every measure option in detail.
- **[Metrics Reference](Metrics-Reference)** — every `Data=` value, its unit, and the PromQL behind it.
- **[How It Works](How-It-Works)** — clients, the polling model, and which queries actually get sent.
- **[Quirks & Troubleshooting](Quirks-and-Troubleshooting)** — what `-1` means, label collisions, and the traps.

## Requirements

- Windows 10/11
- [Rainmeter](https://www.rainmeter.net/) 4.5.26 or newer
- A reachable Prometheus server scraping node_exporter on the machines you want to read

No Visual C++ redistributable: the DLL links the static CRT.

## Install

1. Download `NASCP_<version>.rmskin` from [Releases](https://github.com/Kurou-kun/NAS-Communications-Project/releases)
2. Open it — the installer picks the right architecture, keeps a copy in `@Vault`, and installs the example skin
3. Reference it from any measure with `Plugin=NASCP`

## Quick example

```ini
[MeasureCpu]
Measure=Plugin
Plugin=NASCP
URL=prometheus.example.com
Device=myserver
Proxy=1
Data=cpu_usage

[MeterCpu]
Meter=String
MeasureName=MeasureCpu
NumOfDecimals=1
Text="CPU %1 %"
```

`Device=myserver` matches `job="myserver"` by default. If your scrape config labels targets itself, point `DeviceLabel=` at that label instead — see [Configuring Measures](Configuring-Measures).

## Two things worth knowing up front

**`-1` means "no reading", not zero.** Prometheus unreachable, an HTTP error, or a metric the exporter does not publish all read `-1`. A genuine zero — an idle NIC — reads `0`. See [Quirks & Troubleshooting](Quirks-and-Troubleshooting).

**Values are raw base units.** Hz, bytes, bytes per second, seconds, degrees C, percentages as `0-100`. The plugin scales nothing; `AutoScale=1` on the meter handles byte counts.

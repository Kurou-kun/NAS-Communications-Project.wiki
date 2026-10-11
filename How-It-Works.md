# How It Works

```
Rainmeter measure
      │  Update()            reads a cached double, never the network
      ▼
Plugin.cpp                   per-measure options
      │
      ▼
Query::Builder               one client per endpoint + device + mount
      │
      ▼
Providers::Prometheus::PrometheusQuery
      │  poll thread          HTTP + PromQL + parsing
      ▼
Prometheus /api/v1/query
```

## Clients

`Query::Builder` hands out one `PrometheusQuery` per **endpoint + device + mount**, cached in a process-wide map. Measures sharing all three share a client, its poll thread and its value cache.

The device is part of the key because a client's cache is keyed by metric alone — two devices sharing one client would overwrite each other's readings, across skins, not just within one. The mount is part of the key because every measure pushes its own `Mount=` on reload, so a measure that left it at the default would otherwise reset the setting of one that did not.

Practical consequence: a skin reading three hosts runs three clients and three threads. A skin reading one host at two mountpoints runs two.

## Polling

Each client runs **one background thread**. It gathers, sleeps `PollInterval` (default 2000ms) in 50ms slices so shutdown is prompt, and gathers again.

`Update()` on Rainmeter's thread does three things: record which metric group this measure wants, make sure the poller is running, and return the cached value. It never issues a request and never waits on one, so a slow or unreachable Prometheus cannot stall Rainmeter's update loop.

The trade is freshness: a value can be up to one poll interval old, and a measure reads `-1` until the first gather lands.

## Which queries actually get sent

Metrics are grouped by the query that serves them, and **only groups some measure has asked for are fetched**:

| Group | Serves | Requests |
|---|---|---|
| Raw | status, uptime, load, all RAM, all swap | 1 |
| CpuUsage / CpuClock / CpuTemp | the three CPU metrics | 1 each |
| NetRates | net_download, net_upload | 2 |
| NetTotals | net_downloadtotal, net_uploadtotal | 1 |
| NetSpeed | net_speed | 1 |
| DiskRates | drive_readspeed, drive_writespeed | 2 |
| DiskTotals | drive_read, drive_write | 1 |
| Filesystem | drive_usedpercent, used, free, total | 1 |

A skin reading CPU and RAM costs two requests per poll; reading every metric costs twelve.

Counters and filesystem size/avail are batched with `__name__=~` selectors and told apart by the `__name__` label in the response. **Rates cannot be batched that way** — `rate()` drops `__name__`, so receive and transmit would come back as two series with identical labelsets, and Prometheus rejects that outright with *"vector cannot contain metrics with the same labelset"*.

A group is registered the first time a measure asks for it, so a newly added measure gets its first value one poll later.

## Failure handling

HTTP timeouts are 3s per phase (WinHTTP's default is 60s). The status code is checked, and the return values of `WinHttpSendRequest` / `WinHttpReceiveResponse` are too — a 401 or 500 body would otherwise parse into plausible numbers.

Any failure during a gather clears a `healthy_` flag, and **every read returns `-1` while it is clear**, so an unreachable backend is never mistaken for a reading of zero. The flag is set again by the next successful gather.

## Shutdown, and why the client map is leaked

The client map is allocated once and **never destroyed**. As a plain static it would be torn down at process detach — inside `DllMain`, under the loader lock — and each client's destructor joins its poll thread. Joining a thread under the loader lock is a classic deadlock, and it is exactly what froze Rainmeter in the sibling plugin ([NativeHardwareMonitor](https://github.com/Kurou-kun/NativeHardwareMonitor)) until 2.1.4.

Clients are released explicitly instead, from `Finalize` when the last measure goes away. `Builder::Shutdown` signals every poller to stop *before* releasing any of them, so they wind down in parallel rather than one 3s request at a time on Rainmeter's thread.

# Installation

## Install the .rmskin

1. Download `NASCP_<version>.rmskin` from [Releases](https://github.com/Kurou-kun/NAS-Communications-Project/releases)
2. Open it. Rainmeter's skin installer picks the right architecture, writes a copy into `@Vault\Plugins\NASCP\<version>\`, and installs the `NASCP` example skin
3. The installer closes and restarts Rainmeter itself

The installer decides whether to replace an installed plugin by comparing the DLL's **FileVersion resource**, not the file name. Release 1.0.0 shipped a DLL with no version resource at all, so Rainmeter reads it as `0.0.0.0` — any later release replaces it cleanly.

### Installing while Rainmeter runs

The installer handles this: it closes Rainmeter, swaps the DLL and restarts it. What does *not* work is copying a DLL over one that a loaded skin is currently using — the file is locked and the copy fails, sometimes silently. If you install by hand, close Rainmeter first.

## Manual install

Rename the `.rmskin` to `.zip` and copy the DLL out of it:

```
Plugins\64bit\NASCP.dll   ->   %APPDATA%\Rainmeter\Plugins\NASCP.dll
Plugins\32bit\NASCP.dll        (only if you run 32-bit Rainmeter)
```

## Build from source

### Requirements

- Visual Studio 2022 or newer with the **Desktop development with C++** workload
- Windows 10 / 11 SDK

The Rainmeter API header and both import libraries are vendored in `external/rainmeter/`, so there is nothing else to fetch.

### Build

```
git clone https://github.com/Kurou-kun/NAS-Communications-Project.git
cd NAS-Communications-Project

msbuild NASCP.vcxproj /p:Configuration=Release /p:Platform=x64
msbuild NASCP.vcxproj /p:Configuration=Release /p:Platform=Win32
```

Output: `x64\Release\NASCP.dll` and `Win32\Release\NASCP.dll`. Both link the static CRT, so no Visual C++ redistributable is required anywhere.

### Package

```
.\tools\build-package.ps1       # -> dist\NASCP_<version>.rmskin
```

A `.rmskin` is a plain zip (`RMSKIN.ini`, `Skins\`, `Plugins\32bit\`, `Plugins\64bit\`) with a 16-byte footer appended: the zip length as a little-endian `uint64`, then `0x00`, `"RMSKIN"`, `0x00`. Rainmeter reads that footer to find the archive, so a zip without it is not installable.

The script refuses to package DLLs whose FileVersion or architecture marker disagrees with `package/RMSKIN.ini` — **bump `NASCP.rc` and `RMSKIN.ini` together** on anything that ships, or the installer will keep the old DLL and you will debug a fix that is not loaded.

### A trap worth knowing if you touch the resource script

`rc.exe` does not define `_WIN64` the way `cl.exe` does. The `.rc` guards Rainmeter's `(64-bit)` / `(32-bit)` architecture marker on `#ifdef _WIN64`, so the x64 configuration passes it explicitly under `<ResourceCompile>`. Without that, an x64 build stamps itself `(32-bit)` and Rainmeter reads the wrong architecture.

## Prometheus side

Nothing special is required — a standard scrape of node_exporter is enough:

```yaml
scrape_configs:
  - job_name: "myserver"
    static_configs:
      - targets: ["192.168.1.50:9100"]
```

If you want to address hosts by a label of your own rather than by job name, add it here and set `DeviceLabel=` to match:

```yaml
        labels:
          host: "myserver"
```

`host` or `node` are safe choices. **`device` is not** — node_exporter already uses that label for NICs, disks and filesystems; see [Quirks & Troubleshooting](Quirks-and-Troubleshooting).

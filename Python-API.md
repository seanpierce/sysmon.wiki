
# Python API

Starting with version `0.2.0`, SysMon can be used as an importable Python library in addition to its command-line interface.

The Python API provides direct access to system metrics without requiring subprocess execution, terminal output parsing, or a running background service.

## Installation

```bash
pip install seanpierce-sysmon
```

Although the distribution name is `seanpierce-sysmon`, the Python package is imported as `sysmon`.

```python
import sysmon
```

## Public API

SysMon exposes two public functions:

| Function | Description |
|---|---|
| `get_metrics()` | Collect a comprehensive system metrics snapshot |
| `get_top_processes()` | Retrieve processes ranked by resident memory usage |

```python
from sysmon import get_metrics, get_top_processes
```

---

## get_metrics()

Collects and returns a single snapshot of the current system's resource utilization, hardware information, and optional process statistics.

### Function signature

```python
get_metrics(
    *,
    host=False,
    processes=False,
    top=10,
    cpu_interval=1.0
)
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `host` | `bool` | `False` | Collect Windows host metrics using PowerShell |
| `processes` | `bool` | `False` | Include processes ranked by memory usage |
| `top` | `int` | `10` | Maximum number of processes to include |
| `cpu_interval` | `float` | `1.0` | Local CPU sampling duration in seconds |

All parameters are keyword-only.

### Return value

Returns a Python dictionary containing system metrics. Values vary depending on the operating system, execution environment, and available hardware information.

The returned dictionary is JSON-compatible and follows the same data structure used by the CLI's JSON output.

### Basic example

```python
from sysmon import get_metrics

metrics = get_metrics()

print(f"Hostname: {metrics['hostname']}")
print(f"CPU: {metrics['cpu_usage']}%")
print(f"RAM: {metrics['ram_usage']}%")
print(f"Disk: {metrics['disk_usage']}%")
print(f"Uptime: {metrics['uptime_seconds']} seconds")
```

---

## Response schema

### System information

| Field | Type | Description |
|---|---|---|
| `hostname` | `str` | System hostname |
| `environment` | `str` | Detected operating environment |
| `cpu_usage` | `float` or `None` | Overall CPU utilization percentage |
| `ram_usage` | `float` or `None` | Memory utilization percentage |
| `disk_usage` | `float` or `None` | Primary filesystem utilization percentage |
| `system_uptime` | `float` or `int` | System boot time as a Unix timestamp |
| `uptime_seconds` | `int` | Elapsed seconds since system boot |
| `physical_cores` | `int` or `None` | Number of physical CPU cores |
| `logical_processors` | `int` or `None` | Number of logical processors |
| `warnings` | `list` | Collection warnings |

**Important:** The `system_uptime` field represents the system boot timestamp for backward compatibility. Use `uptime_seconds` when calculating elapsed uptime.

### CPU utilization

The `per_cpu` field contains utilization information for individual logical processors.

```json
{
    "cpu_usage": 12.5,
    "physical_cores": 4,
    "logical_processors": 8,
    "per_cpu": [
        {
            "id": 0,
            "percent": 15.2
        },
        {
            "id": 1,
            "percent": 8.4
        }
    ]
}
```

Individual CPU records contain:

| Field | Type | Description |
|---|---|---|
| `id` | `int` | Logical processor identifier |
| `percent` | `float` | Processor utilization percentage |

The example shows a subset of the available processor records.

### Memory information

The `memory` field contains detailed system memory statistics.

```json
{
    "memory": {
        "total_bytes": 17179869184,
        "available_bytes": 10737418240,
        "used_bytes": 6442450944,
        "percent": 37.5
    }
}
```

| Field | Type | Description |
|---|---|---|
| `total_bytes` | `int` | Total available system memory capacity |
| `available_bytes` | `int` | Memory currently available |
| `used_bytes` | `int` | Total memory minus available memory |
| `percent` | `float` or `None` | Memory utilization percentage |

Memory sizes are expressed in bytes to allow consuming applications to perform their own unit conversions.

### Mounted volumes

The `volumes` field contains information about discovered and readable mounted filesystems.

```json
{
    "volumes": [
        {
            "device": "/dev/sda1",
            "mountpoint": "/",
            "fstype": "ext4",
            "total_bytes": 107374182400,
            "used_bytes": 42949672960,
            "free_bytes": 64424509440,
            "percent": 40.0
        }
    ]
}
```

| Field | Type | Description |
|---|---|---|
| `device` | `str` | Device or drive identifier |
| `mountpoint` | `str` | Filesystem mount location |
| `fstype` | `str` | Filesystem type |
| `total_bytes` | `int` | Total filesystem capacity |
| `used_bytes` | `int` | Used filesystem space |
| `free_bytes` | `int` | Available filesystem space |
| `percent` | `float` | Filesystem utilization percentage |

Windows host volume records may also contain `label` and `drive_type` fields.

Depending on the operating system and filesystem, used and free space may not sum exactly to total capacity due to reserved filesystem space.

### Hardware inventory

Additional fields may be available when collecting Windows host information.

| Field | Description |
|---|---|
| `processors` | Physical processor information |
| `memory_modules` | Installed physical memory modules |
| `physical_disks` | Physical storage device information |
| `system_drive` | Windows system drive, available in host mode |

Hardware inventory fields may be `None` when collecting local Linux or WSL guest metrics.

Applications should account for missing or unavailable values.

---

## get_top_processes()

Returns processes ranked by resident memory usage, from highest to lowest.

### Function signature

```python
get_top_processes(limit=10, host=False)
```

### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `limit` | `int` | `10` | Maximum number of processes returned |
| `host` | `bool` | `False` | Collect Windows host processes |

Use a positive integer for `limit`. PID is used as a secondary sorting criterion when processes have equal memory usage.

### Return value

Returns a list of process dictionaries:

```json
[
    {
        "pid": 1234,
        "name": "python",
        "rss_bytes": 157286400
    },
    {
        "pid": 5678,
        "name": "nginx",
        "rss_bytes": 52428800
    }
]
```

| Field | Type | Description |
|---|---|---|
| `pid` | `int` | Process identifier |
| `name` | `str` | Process name |
| `rss_bytes` | `int` | Resident memory or Windows working set in bytes |

### Example

```python
from sysmon import get_top_processes

for process in get_top_processes(limit=5):
    memory_mib = process["rss_bytes"] / 1024**2

    print(
        f"{process['pid']:>6} "
        f"{process['name']:<20} "
        f"{memory_mib:.2f} MiB"
    )
```

Process memory measurements may include shared memory pages. Adding the resident memory of multiple processes does not necessarily represent their unique combined physical memory consumption.

---

## CPU sampling behavior

CPU utilization is measured over a sampling interval rather than captured instantaneously.

The default local sampling duration is one second:

```python
metrics = get_metrics()
```

For applications requiring more responsive updates, a shorter interval can be specified:

```python
metrics = get_metrics(cpu_interval=0.25)
```

Shorter intervals reduce collection time but may produce more variable readings.

The `cpu_interval` parameter controls local CPU collection only. Windows host mode uses Windows performance counters retrieved through PowerShell.

SysMon's Python API is synchronous. Calling `get_metrics()` blocks until the requested collection has completed.

---

## Continuous monitoring

The Python API collects one snapshot per function call. It does not automatically start a monitoring loop or background thread.

Continuous monitoring can be implemented by the consuming application.

```python
import time

from sysmon import get_metrics

try:
    while True:
        metrics = get_metrics(cpu_interval=0.25)

        print(
            f"CPU: {metrics['cpu_usage']}% | "
            f"RAM: {metrics['ram_usage']}%"
        )

        time.sleep(5)

except KeyboardInterrupt:
    print("Monitoring stopped.")
```

This example waits five seconds after each completed collection.

---

## Windows and WSL environments

When executed within WSL, SysMon collects metrics from the Linux guest environment by default.

```python
guest = get_metrics()
```

To retrieve information about the physical Windows host instead:

```python
host = get_metrics(host=True)
```

Windows host mode requires access to Windows PowerShell. When running from WSL, Windows interoperability must be enabled.

Guest and host metrics describe different operating environments and may report different CPU counts, memory capacities, disk utilization, and uptime values.

For more information, see the [Environments](Environments) documentation.

---

## JSON serialization

SysMon returns standard Python data structures that can be serialized using Python's built-in JSON module.

```python
import json

from sysmon import get_metrics

metrics = get_metrics()

print(json.dumps(metrics, indent=2, allow_nan=False))
```

Metrics can also be written to a file:

```python
import json

from sysmon import get_metrics

with open("metrics.json", "w", encoding="utf-8") as file:
    json.dump(
        get_metrics(),
        file,
        indent=2,
        allow_nan=False,
    )
```

---

## Unit conversions

SysMon returns raw byte counts and uptime values in seconds.

Consuming applications can format these values as needed.

### Bytes to MiB

```python
memory_mib = metrics["memory"]["used_bytes"] / 1024**2
```

### Bytes to GiB

```python
memory_gib = metrics["memory"]["used_bytes"] / 1024**3
```

### Human-readable uptime

```python
from datetime import timedelta

uptime = timedelta(
    seconds=metrics["uptime_seconds"]
)

print(uptime)
```

### System boot time

```python
from datetime import datetime, timezone

boot_time = datetime.fromtimestamp(
    metrics["system_uptime"],
    tz=timezone.utc,
)

print(boot_time)
```

---

## Error handling

SysMon validates the CPU sampling interval and process count supplied to `get_metrics()`.

Invalid values raise `ValueError`.

```python
try:
    metrics = get_metrics(cpu_interval=-1)
except ValueError as exc:
    print(f"Invalid configuration: {exc}")
```

System collection can also fail because of operating system restrictions, unavailable resources, PowerShell errors, or subprocess timeouts.

```python
import subprocess

from sysmon import get_metrics

try:
    metrics = get_metrics()

except (
    ValueError,
    OSError,
    RuntimeError,
    subprocess.SubprocessError,
) as exc:
    print(f"Unable to collect metrics: {exc}")
```

Some partial collection failures are recorded in the returned `warnings` list rather than raised as exceptions.

```python
metrics = get_metrics(processes=True)

for warning in metrics.get("warnings", []):
    print(f"Warning: {warning}")
```

For example, failure to inspect an individual mounted volume does not necessarily prevent the remaining system metrics from being collected.

---

## Integration examples

### Resource threshold monitoring

```python
from sysmon import get_metrics

metrics = get_metrics()

cpu = metrics["cpu_usage"]

if cpu is not None and cpu >= 90:
    print("High CPU utilization detected.")
```

### Django integration

SysMon can be used inside Django views, management commands, scheduled tasks, or administrative dashboards.

```python
from django.contrib.auth.decorators import (
    login_required,
    permission_required,
)
from django.http import JsonResponse
from django.views.decorators.cache import never_cache
from django.views.decorators.http import require_GET

from sysmon import get_metrics


@login_required
@permission_required("auth.view_user", raise_exception=True)
@require_GET
@never_cache
def system_metrics(request):
    metrics = get_metrics(cpu_interval=0.25)

    return JsonResponse({
        "cpu_usage": metrics["cpu_usage"],
        "ram_usage": metrics["ram_usage"],
        "disk_usage": metrics["disk_usage"],
        "uptime_seconds": metrics["uptime_seconds"],
    })
```

The permission used here is illustrative. Applications should enforce an appropriate dedicated monitoring permission or administrator-only access.

System metrics may contain hostnames, process names, storage information, and other potentially sensitive infrastructure details. Do not expose unrestricted monitoring endpoints publicly.

For high-traffic applications, consider collecting metrics periodically outside the request-response cycle and serving cached snapshots instead.

Django is not a required dependency of SysMon.

---

## API design principles

The SysMon Python API is intentionally lightweight.

- No automatically started background threads.
- No database requirements.
- No web framework dependencies.
- No persistent metrics storage.
- No terminal output from normal API calls.
- No subprocess invocation for ordinary local collection.
- Shared collection logic between the Python API and CLI.
- JSON-compatible results.

Scheduling, historical storage, visualization, alerting, authentication, and network communication are responsibilities of the consuming application.

## See also

- [Home](Home)
- [CLI Reference](CLI)
- [Usage](Usage)
- [Environments](Environments)
- [Source Repository](https://github.com/seanpierce/sysmon)

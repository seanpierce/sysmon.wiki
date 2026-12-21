## Usage

### Basic System Monitoring

Display a snapshot of the current operating environment:

```bash
sysmon
```

SysMon displays CPU utilization, individual logical
processors, memory statistics, mounted storage volumes,
and system uptime.

Resource utilization is displayed using horizontal meters
with one decimal place of precision.

### Windows Host Monitoring

When running inside WSL, the default metrics represent
the Linux environment rather than the entire Windows
machine.

To monitor the Windows host, use the --host argument:

```bash
sysmon --host
```

Windows host mode additionally provides:

- Processor model and socket information.
- Physical CPU core counts.
- Physical memory module capacities.
- Memory manufacturer identifiers.
- Configured memory speeds.
- Windows storage volumes.
- Physical disk models and capacities.

This mode uses read-only PowerShell commands and Windows
CIM queries.

Windows PowerShell and WSL interoperability must be
available.

### Process Monitoring

Display the ten processes consuming the most resident
memory:

```bash
sysmon --processes
```

To monitor Windows processes from WSL:

```bash
sysmon --host --processes
```

Specify a custom number of processes:

```bash
sysmon --host --processes --top 25
```

Process information includes:

- Process ID (PID).
- Process name.
- Resident memory usage in MiB.
- Percentage of total visible system memory.

Shared memory may be counted against multiple processes.
Individual process memory percentages should therefore
not be summed to calculate total system memory usage.

### Continuous Monitoring

Enable continuous monitoring:

```bash
sysmon --watch
```

By default, SysMon waits five seconds between samples.

Specify a custom interval:

```bash
sysmon --watch --interval 10
```

Continuously monitor Windows hardware and processes:

```bash
sysmon --host --processes --watch --interval 5
```

Press Ctrl+C to stop monitoring.

### JSON Output

SysMon supports structured JSON output for scripting,
automation, and integration with external applications.

```bash
sysmon --json
```

Retrieve Windows hardware and process information as JSON:

```bash
sysmon --host --processes --json
```

Format JSON output for readability:

```bash
sysmon --host --json | python3 -m json.tool
```

JSON output includes aggregate utilization, individual
processor utilization, memory details, storage volumes,
and available hardware inventory.

Process information is included when --processes is used.

The system_uptime field contains a Unix boot timestamp
for backward compatibility. The uptime_seconds field
contains elapsed system uptime in seconds.

When JSON output is combined with continuous monitoring,
each sample is emitted as a separate JSON object on its
own line (newline-delimited JSON).

## Utilization Colors

Resource utilization meters use the following thresholds:

| Utilization | Color |
|-------------|-------|
| Below 70% | Green |
| 70% to below 90% | Yellow |
| 90% and above | Red |
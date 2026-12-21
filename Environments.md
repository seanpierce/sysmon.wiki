## Operating Environment

SysMon distinguishes between the local operating
environment and the Windows host.

| Feature | Local | Windows Host |
|---------|-------|--------------|
| CPU utilization | Yes | Yes |
| Per-processor utilization | Yes | Yes |
| System RAM utilization | Yes | Yes |
| Physical RAM inventory | No | Yes |
| Mounted storage volumes | Yes | Yes |
| Physical disk inventory | No | Yes |
| Process monitoring | Yes | Yes |
| System uptime | Yes | Yes |
| JSON output | Yes | Yes |

When running inside WSL, local metrics describe resources
visible to the Linux environment. Use --host to inspect
the Windows machine itself.

CPU utilization represents a sampled reading rather than
an instantaneous measurement.

Disk usage represents occupied storage capacity, not
disk activity or read/write throughput.
```
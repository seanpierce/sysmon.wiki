# Command-Line Arguments

| Argument | Description | Default |
|----------|-------------|---------|
| `--host` | Monitor the Windows host | Disabled |
| `--json` | Output structured JSON | Disabled |
| `--watch` | Enable continuous monitoring | Disabled |
| `--interval N` | Delay between samples in seconds | 5 |
| `--processes` | Display processes ranked by memory | Disabled |
| `--top N` | Number of processes to display | 10 |
| `--version` | Display the installed version | — |
| `--help` | Display available commands | — |

## Argument Notes

- `--interval` accepts finite positive numbers, including
  decimal values.
- `--interval` is used when `--watch` is enabled.
- `--top` accepts positive integers.
- `--top` is used when `--processes` is enabled.
- `--host` requires Windows PowerShell.
- Most monitoring arguments can be combined.
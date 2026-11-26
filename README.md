# Linux Shell Scripting & Git Assignment

Two Bash scripts for system health checks and web server log analysis, with full setup instructions and sample outputs.

## Scripts

- `sysinfo.sh`: Prints hostname, current date and time, logged-in user, disk usage for `/`, memory usage, and top 5 processes by memory. Also saves output to `sysinfo_YYYY-MM-DD.txt`.
- `log_report.sh`: Takes a log file path as an argument and prints total requests, number of `404` errors, and top 3 IP addresses. Prints a usage message if no argument is given.

## How to Run

1. Clone the repository and open the folder:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Make both scripts executable:
   ```bash
   chmod +x sysinfo.sh log_report.sh
   ```
3. Run `sysinfo.sh`:
   ```bash
   ./sysinfo.sh
   ```
4. Run `log_report.sh` (without arguments for usage message, or with a log file):
   ```bash
   ./log_report.sh
   ./log_report.sh access.log
   ```
5. Optional bonus cron job (runs `sysinfo.sh` every hour):
   ```cron
   0 * * * * cd /path/to/repo && ./sysinfo.sh >/dev/null 2>&1
   ```

## Sample / Dummy Outputs

### `./sysinfo.sh`

```text
==========================================
System Information Report
==========================================
Hostname      : DESKTOP-A1B2C3D
Date & Time   : 2026-11-26 15:51:00 IST
Logged-in User: chirag

--- Disk Usage (/) ---
Filesystem            Size  Used Avail Use% Mounted on
C:/Program Files/Git  238G  162G   76G  69% /

--- Memory Usage ---
              total        used        free      shared  buff/cache   available
Mem:           15Gi       9.4Gi       5.6Gi       0.0Ki        0.0Ki       5.6Gi
Swap:         2.0Gi       412Mi       1.6Gi

--- Top 5 Processes by Memory ---
    PID COMM             %MEM %CPU
   1420 chrome           18.4  4.2
   2890 Code              7.1  1.5
   3412 java              5.8  2.1
   4108 bash              0.3  0.0
   4155 ps                0.1  0.0
==========================================
```

### `./log_report.sh` (No Argument)

```text
Usage: ./log_report.sh <path_to_logfile>
```

### `./log_report.sh access.log`

```text
Log Report for: access.log
Total Requests: 12
404 Errors    : 3

Top 3 IP Addresses:
  203.0.113.42 (5 requests)
  198.51.100.19 (4 requests)
  192.0.2.88 (3 requests)
```

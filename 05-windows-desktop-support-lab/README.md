# Windows Desktop Support Lab

A hands-on lab where I practiced finding and fixing common Windows 10/11 issues that come up in daily L1 desktop support.

## What I Practiced
- Checking network settings and DNS issues from Command Prompt (`ipconfig /all`, `ping`, `nslookup`).
- Scanning system files and image health using `sfc` and `DISM`.
- Reading System logs in Event Viewer to find errors and warnings.
- Checking and restarting Windows services like `Print Spooler` (`spoolsv.exe`) when printers stop responding.
- Managing slow startups and stuck apps through Task Manager and `msconfig`.

## Screenshots

### 1. Command Prompt Diagnostics (`ipconfig` / `sfc` / `DISM`)
![Command Prompt Diagnostics](01-sfc-dism-cmd.png)

### 2. Event Viewer System Logs
![Event Viewer Logs](02-event-viewer.png)

### 3. Print Spooler Service Status
![Print Spooler Service](03-task-manager-spooler.png)

## Tools Used
Windows 10/11, Command Prompt, Event Viewer, Services (`services.msc`), Task Manager, System Configuration (`msconfig`)

# ⏱️ Linux Systemd Service & Timer Automation (`Cron Replacement`)

**System Administrator / Security Engineer:** Rawan Semrin  
**Program:** NCSC — Masar Cybersecurity Training (Linux System Administration & Automation)  
**Target Environment:** Kali Linux (`systemd` User Session Manager)  
**Components Engineered:** `~/.config/systemd/user/move-pdf.service` & `move-pdf.timer`  
**Classification:** `TLP:WHITE` — Linux Administration & Automation Portfolio Case Study  

---

## 1. Objective & Architectural Overview

To automate recurring file-archiving operations without relying on legacy `cron` daemons, a user-level **`systemd` Service and Timer** architecture was engineered. The automation scans `~/Downloads` every **2 minutes** and moves all detected `*.pdf` files into `~/archive`, leveraging `systemd`'s built-in `journald` logging, portable home-directory specifiers (`%h`), and real-time status monitoring.

### Created Systemd Unit Files

| Unit File | Deployment Path | Unit Type | Operational Role |
| :--- | :--- | :---: | :--- |
| **`move-pdf.service`** | `~/.config/systemd/user/move-pdf.service` | `Type=oneshot` | Executes `/usr/bin/bash -c 'mv %h/Downloads/*.pdf %h/archive/'` |
| **`move-pdf.timer`** | `~/.config/systemd/user/move-pdf.timer` | `Timer` | Triggers `move-pdf.service` `1 min` after boot and every `2 min` thereafter |

---

## 2. Step-by-Step Implementation

### Step 1 & 2: Directory Structure & Service Unit (`move-pdf.service`)
Created the user `systemd` configuration directory alongside `~/Downloads` and `~/archive`, then authored `move-pdf.service` using portable `%h` specifiers:

```bash
mkdir -p ~/.config/systemd/user/ ~/archive ~/Downloads
cat << 'EOF' > ~/.config/systemd/user/move-pdf.service
[Unit]
Description=Archive PDF files from Downloads to Archive

[Service]
Type=oneshot
ExecStart=/usr/bin/bash -c 'mv %h/Downloads/*.pdf %h/archive/'
EOF
```

<p align="center">
  <img src="images/01-systemd-move-pdf-service.png" alt="Configuring move-pdf.service Unit File" width="850" />
</p>

### Step 3: Timer Unit Configuration (`move-pdf.timer`)
Authored `move-pdf.timer` to fire `1 minute` post-boot (`OnBootSec=1min`) and repeat every `2 minutes` (`OnUnitActiveSec=2min`):

```bash
cat << 'EOF' > ~/.config/systemd/user/move-pdf.timer
[Timer]
OnBootSec=1min
OnUnitActiveSec=2min
Unit=move-pdf.service

[Install]
WantedBy=timers.target
EOF
```

<p align="center">
  <img src="images/02-systemd-move-pdf-timer.png" alt="Configuring move-pdf.timer Scheduling Unit" width="850" />
</p>
---

### Step 4: Reloading `systemd` & Enabling the Timer
Reloaded the user `systemd` manager daemon and enabled `move-pdf.timer` to start immediately and persist across user sessions:

```bash
systemctl --user daemon-reload
systemctl --user enable --now move-pdf.timer
```

<p align="center">
  <img src="images/03-systemctl-enable-timer.png" alt="Reloading Systemd Daemon and Enabling move-pdf.timer" width="850" />
</p>

---

## 3. Verification & Operational Testing

Validated active timer scheduling and execution intervals using `systemctl --user status` and `systemctl --user list-timers`:

```bash
systemctl --user status move-pdf.timer
systemctl --user list-timers
```

* **Status Verification:** Confirmed `Loaded: loaded (...; enabled)` and `Active: active (waiting)`, triggering `move-pdf.service` at exact `2-minute` intervals (`NEXT: 15:51:30`, `LAST: 15:49:30`).

<p align="center">
  <img src="images/04-systemctl-timer-status.png" alt="Checking Active Status of move-pdf.timer" width="850" />
</p>
<p align="center">
  <img src="images/05-systemctl-list-timers.png" alt="Listing Scheduled Systemd Timers and Next Trigger Window" width="850" />
</p>

---

## 4. Why `systemd` Timers Outperform Traditional `cron`

1. **Structured `journald` Logging:** Every execution's `stdout`/`stderr` and exit status are automatically captured and queryable via `journalctl --user -u move-pdf.service`.
2. **Real-Time State Inspection:** Administrators can inspect last run timestamps, next scheduled triggers, and service health natively via `systemctl status` and `list-timers`.
3. **Granular Scheduling & Dependencies:** Supports monotonic intervals (`OnBootSec`, `OnUnitActiveSec`), randomized delays (`RandomizedDelaySec`), and unit dependencies (`After=network.target`).

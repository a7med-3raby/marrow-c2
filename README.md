# 🦴 Marrow — Red Team C2 Framework

Marrow is a stealthy, custom-built Command & Control (C2) framework designed for post-exploitation management and red team operations. 

## 🎯 Dashboard View
*(Dashboard deployed in production on AWS)*
![Marrow Dashboard](https://raw.githubusercontent.com/HusseinTahaDEV/marrow-c2-public/main/assets/dashboard.png)

## ⚡ Core Features

- **Real-Time Heartbeat:** Tracks target online/offline status with millisecond precision.
- **Stealth Agent:** PowerShell-based payload with Anti-VM and Anti-Analysis checks.
- **Privilege Escalation:** Built-in UAC bypass via `fodhelper`.
- **Modular Execution:** Supports running custom Python, PowerShell, CMD, or EXE payloads directly from memory.
- **Live Recon:** Real-time system monitoring, process listing, and live screen capture.

## 🏗️ Technical Architecture

### 1. The Controller (Dashboard)
- **Tech:** PHP 8, MySQL, Tailwind CSS
- **Features:** JWT Authentication, task queueing, live activity feed, and module builder.
- **Deployment:** Nginx reverse proxy on AWS t3.micro.

### 2. The Agent (`agent.ps1`)
- **Tech:** PowerShell 5.1+
- **Features:**
  - Fingerprints targets via HWID.
  - Communicates over HTTP(S) via stealthy JSON payloads.
  - Implements a background runspace for keylogging.
  - Includes `m_stealth_enable` for persistence (Registry/Scheduled Tasks).

## 🛡️ Security Posture
- Payloads are memory-resident where possible.
- Communications blend with normal HTTP traffic.
- Built-in evasion for common analysis tools (Process Hacker, Wireshark, x64dbg).

*(Note: Marrow is for educational and authorized red team engagements only. The public repository contains limited payload functionality.)*


## ??? Evasion Capabilities
- The payload utilizes living-off-the-land techniques and fileless execution.
- **Bypasses almost every modern Antivirus**, including Windows Defender, due to dynamic memory invocation and AMSI patching.

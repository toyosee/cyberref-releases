# CyberRef

**Fast, offline command reference and scenario trainer for cybersecurity practitioners.**

Single binary. No install. No server. No internet required.

Built by [ToyotechICT Solutions](https://toyotechict.com.ng).

---

## What is CyberRef?

CyberRef is a searchable command reference **and** a guided scenario trainer for
cybersecurity work — pentesting, blue team, SOC, and Linux administration. It serves a
modern web UI on `localhost` from a single executable. Everything is embedded: the
interface, the datasets, the styling. It runs fully offline, which makes it usable in
air-gapped labs, isolated VMs, and from a USB stick.

---

## Download

Grab the latest `cyberref.exe` from the
[**Releases page**](https://github.com/toyotechict/cyberref-releases/releases).

---

## Run It

1. Double-click `cyberref.exe`
2. Your default browser opens to `http://localhost:8787`
3. Use it — search, browse, copy commands, run scenarios
4. Press **Ctrl+C** in the console window to stop

That's it. No configuration, no first-run setup, nothing to install.

### Optional flags

cyberref.exe --port 9000 # use a different port
cyberref.exe --no-open # don't auto-open the browser
text


---

## What's Inside

### 📖 Command Reference

**25 categories, ~600 Linux / Kali commands** with descriptions, notes, and danger flags.

Highlights include:

- **Netcat & Shells** — listen, connect, scan, transfer, bind/reverse shells
- **Reverse Shell One-Liners** — bash, python, perl, php, ruby, powershell, socat
- **Tunneling & Pivoting** — SSH forwards, chisel, socat, proxychains
- **Security tools** — nmap, sqlmap, hydra, hashcat, gobuster, and more
- File operations, networking, permissions, processes, package management, and more

### 🎯 Scenarios & Labs

**15 guided workflows** covering the full attack lifecycle — mapped to the Cyber Kill
Chain, MITRE ATT&CK, and the CIA triad:

- **Brute Force SSH** — credential access
- **SQL Injection → Database Dump** — web exploitation
- **Password Hash Cracking** — post-compromise
- **FTP Anonymous Login** — misconfiguration
- **SYN Flood DoS** — availability attack
- **Password Spraying (AD)** — credential access without lockouts
- **Web Directory Brute Force** — reconnaissance
- **Slowloris DoS** — application-layer DoS
- **XSS → Session Hijacking** — client-side exploitation
- **XXE Injection** — XML external entity file read + SSRF
- **SMB Relay Attack** — NTLM relay via forced authentication
- **Kerberoasting** — service account credential extraction
- **Linux Privilege Escalation** — SUID, sudo, cron, and PATH hijacking
- **Reverse Shell Establishment** — from RCE to interactive session
- **Log Analysis & Detection Engineering** — blue-team detection scenario

Each scenario includes:

- Narrative overview and prerequisites
- Step-by-step commands with rationale and expected output
- CIA triad impact analysis
- Defense guidance — hardening, detection, response
- MITRE ATT&CK references
- **Purple team notes** connecting attack to detection in practice

### 🔵 Blue-Team Content

Scenarios can include:

- **Log Sources** — where the attack appears, with pattern matching
- **SIEM Queries** — ready-to-run Splunk, Elastic, Wazuh queries
- **Purple Team Notes** — how to run an attack and observe its detection

### 📋 Placeholder Substitution

Commands with `{TARGET}`, `{USER}`, `{DOMAIN}` prompt you for values inline. Type once,
reuse everywhere. Values persist across sessions.

### ⭐ Favorites & Recents

Star any command or scenario. See your last 20 opens and copies in the sidebar. Persisted
across reloads and restarts.

### 🎛️ Filters

Narrow the scenario list by Kill Chain phase, CIA impact, or difficulty.

### ⌘ Command Palette

Press `Ctrl+K` anywhere to search commands, scenarios, or run quick actions.

### ⬇ Export Scenarios as `.sh`

Any scenario can be downloaded as a runnable bash script, with your placeholder values
already substituted and defense notes included as comments.

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `/` | Focus the search box |
| `Ctrl+K` | Open the command palette |
| `Esc` | Clear the search / close the palette |
| `Ctrl+C` | Stop the server |

---

## Usage Tips

### Placeholder substitution

Commands with `{TOKEN}` placeholders (like `{TARGET}`, `{USER}`, `{DOMAIN}`) show inline
inputs under the command. Fill them in once:

- The **Preview** line shows the final command with your values substituted
- The **Copy** button copies the substituted version — paste-ready
- Values are **shared across all commands** using the same token
- Values **persist** across page reloads and restarts

To clear all saved values, open your browser DevTools console and run:

```js
localStorage.removeItem("cyberref.placeholders");

Search

Just start typing in the search box. Results are ranked by relevance and updated live.
Both commands and scenarios are searched; results are split into two sections.
Purple team exercises

For any attack scenario, run the attack in one terminal and watch the corresponding
detection (from the Purple Team Notes and SIEM Queries sections) in another. The gap
between "attack happened" and "alert fired" is your detection latency — measure it,
then reduce it.
Windows SmartScreen Notice

Windows may show a "Windows protected your PC" warning the first time you run
cyberref.exe. This is normal for unsigned binaries — many open-source tools trigger it.

To run: click More info → Run anyway.

Code signing is on the roadmap. Once the binary is signed, this warning disappears.
Platform Support

Currently shipping Windows 64-bit (.exe).

macOS and Linux builds are planned. If you need them sooner, get in touch.
Feedback

    Bug reports / feature requests:
    open an issue

    Direct contact:
    ToyotechICT Solutions

About

CyberRef is developed by ToyotechICT Solutions. This public repository hosts binary
releases only. Source is maintained privately.

© ToyotechICT Solutions. All rights reserved.

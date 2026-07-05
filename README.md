# Hardened OS Audit Lab — Provisioning Engine

This directory contains the provisioning script `hardened_os_audit_lab.sh` for setting up a Kali Linux Security Auditing & Configuration Assessment Lab. The script sets up exactly 10 Problem Statement (PS) directories with a total of 80 interactive misconfigurations and dynamic flag retrieval mechanisms.

---

## ⚠️ WARNING
This lab provisions **intentional security misconfigurations** for educational auditing and threat assessment exercises. 
* **Run this ONLY in an isolated virtual machine (VM) or container sandbox.**
* **DO NOT run this script on production systems or live hosts.**

---

## Prerequisites
* **Operating System**: Kali Linux, Debian, or Ubuntu (Debian-based systems recommended).
* **Privileges**: Root access (`sudo`) is required to create lab users, install tools, and modify system parameters.

---

## Quick Setup Instructions

1. **Make the script executable**:
   ```bash
   chmod +x hardened_os_audit_lab.sh
   ```

2. **Run the provisioning script** as root:
   ```bash
   sudo ./hardened_os_audit_lab.sh
   ```

3. **Verify Deployment**:
   * A new system user named `hackathon_lab` will be created with password `lab123`.
   * The home directory `/home/hackathon_lab` will contain 10 directories (`PS-01` through `PS-10`).
   * Each directory will have `easy`, `medium`, and `hard` subfolders with challenges.

---

## Flag Discovery & Retrieval Methods

Flags are **not** static text files. They must be discovered dynamically using administrative and security auditing techniques:

| Difficulty | Retrieval Methods | Example Tools |
| :--- | :--- | :--- |
| **Easy** | Read metadata, extended attributes, hidden strings, and basic configuration files. | `getfattr`, `attr`, `strings`, `cat`, `ls -la` |
| **Medium** | Inspect system logs, journald streams, database schemas, and trigger specific system events. | `journalctl`, `logger`, `rsyslog`, `sqlite3` |
| **Hard** | Decrypt AES-encrypted flag archives in `/home/hackathon_lab/PS-10/hard/encrypted_flags/` using decryption passwords/keys uncovered via dynamic analysis, socket sniffing, or process tracing. | `openssl enc`, `strace`, `ltrace`, `socat`, `nc` |

---

## Lab Structure & Problem Statements

The lab contains the following 10 Problem Statements (8 challenges each: 3 Easy, 3 Medium, 2 Hard):

1. **[PS-01](file:///home/hackathon_lab/PS-01)**: Kernel Parameters and System Call Auditing
2. **[PS-02](file:///home/hackathon_lab/PS-02)**: Identity Management, Sudoers, and Access Control
3. **[PS-03](file:///home/hackathon_lab/PS-03)**: Package Management and Deployment Supply Chain
4. **[PS-04](file:///home/hackathon_lab/PS-04)**: Network Stack Boundaries and Internal Services
5. **[PS-05](file:///home/hackathon_lab/PS-05)**: Boot Integrity and Systemd Unit Lifecycles
6. **[PS-06](file:///home/hackathon_lab/PS-06)**: Display Servers, IPC, and GUI Layers
7. **[PS-07](file:///home/hackathon_lab/PS-07)**: Storage Boundaries, Symlinks, and File Systems
8. **[PS-08](file:///home/hackathon_lab/PS-08)**: Log Rotation, Auditing Engines, and Monitoring
9. **[PS-09](file:///home/hackathon_lab/PS-09)**: Cryptographic Deployments and Protocol Standards
10. **[PS-10](file:///home/hackathon_lab/PS-10)**: Restricted Access, Sockets, and System Hardening Validation

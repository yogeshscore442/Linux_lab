# Hardened OS Audit Lab — Provisioning Engine v1.0

Welcome to the **Hardened OS Audit Lab**! This project provides a production-grade, automated provisioning engine to set up an interactive security auditing and Linux configuration assessment environment. 

This repository provisions exactly **10 Problem Statement (PS) modules** containing a total of **80 interactive challenges** (30 Easy, 30 Medium, 20 Hard) mapped directly to real-world Linux security vulnerabilities and CIS hardening benchmarks.

---

> [!WARNING]
> **EDUCATIONAL USE ONLY**
> This lab provisions **intentional security misconfigurations** (e.g., loose permissions, weak pam configs, exposed private keys, vulnerable mounts). 
> * **DO NOT** run this script on production systems or live hosts.
> * **ONLY** execute this in an isolated virtual machine (VM), container sandbox, or lab environment.

---

## 🚀 Key Features

* **80 Dynamic Auditing Scenarios**: Across 10 distinct system hardening categories.
* **Non-Static Flags**: Flags are not simple text files. They are generated or accessed dynamically using system state diagnostics (e.g., sniffing Unix sockets, tracing system calls, reading kernel memory mappings, or decoding metadata attributes).
* **CIS Benchmark Alignment**: Simulates configuration flaws in kernel parameters, user administration, systemd, display layers, file permissions, and cryptographic policies.

---

## 🛠️ Prerequisites

* **Operating System**: Kali Linux, Debian, or Ubuntu (Debian-based systems recommended).
* **Privileges**: Root access (`sudo`) is mandatory for installation as the script alters system users, permissions, and log setups.
* **Required Packages** (installed automatically by the script):
  * `acl`, `attr` (POSIX Extended Attributes)
  * `strace`, `ltrace` (System Call & Library Call tracing)
  * `socat`, `netcat-openbsd` (Socket diagnostics)
  * `openssl` (Encryption/Decryption)
  * `xxd`, `binutils` (Binary inspection)
  * `coreutils`, `util-linux`, `e2fsprogs` (System utilities)

---

## 📥 Step-by-Step Setup Guide

Follow these steps to deploy the lab in your isolated environment:

### Step 1: Clone the Repository
Open a terminal in your Kali Linux VM and clone the repository:
```bash
git clone https://github.com/yogeshscore442/Linux_lab.git
cd Linux_lab
```

### Step 2: Make the Script Executable
```bash
chmod +x hardened_os_audit_lab.sh
```

### Step 3: Execute the Provisioner
Run the script with `sudo` or as the `root` user:
```bash
sudo ./hardened_os_audit_lab.sh
```
*The script will update package repositories, install necessary tools, create the lab user (`hackathon_lab`), and configure all 80 challenge states.*

### Step 4: Access the Lab User Session
Switch to the target lab user to begin the challenge:
```bash
su - hackathon_lab
# Enter the default password when prompted: lab123
```

---

## 🔍 How to Use the Lab

Once logged in as `hackathon_lab`, your home directory `/home/hackathon_lab` will contain ten directories named `PS-01` through `PS-10`. Each directory represents a unique cybersecurity auditing domain.

### Challenge Structure
```text
/home/hackathon_lab/
├── PS-01/
│   ├── README.md   <-- Contains instructions and hints for the specific module
│   ├── easy/       <-- 3 Easy challenges
│   ├── medium/     <-- 3 Medium challenges
│   └── hard/       <-- 2 Hard challenges
```

### Dynamic Flag Harvesting Methods
Flags follow the format `Flag{PS<Module_Number>_<Difficulty>_<Descriptor>}`. Since they are dynamic, you must use the appropriate tools to extract them:

| Difficulty | Characteristics | Typical Commands & Techniques |
| :--- | :--- | :--- |
| **Easy** | Basic permission audits, file properties, and hidden descriptors. | `getfattr -d <file>`, `strings`, `ls -la`, `cat`, hidden variables |
| **Medium** | System log tracking, process communication audits, and SQL database inspections. | `journalctl -u <service>`, `logger`, `sqlite3`, environment variables |
| **Hard** | Requires intercepting active socket communication, system call tracing, or decrypting AES files using keys found during system enumeration. | `strace`, `ltrace`, `socat`, `openssl enc -d -aes-256-cbc` |

---

## 📚 Problem Statements (Module Directory)

Here is a summary of the 10 Problem Statements you will audit:

### [PS-01: Kernel Parameters and System Call Auditing](file:///home/hackathon_lab/PS-01)
* **Objective**: Audit sysctl settings, identify kernel ring buffer leaks, and trace system calls.
* **Key Commands**: `sysctl -a`, `dmesg`, `strace`, `lsmod`

### [PS-02: Identity Management, Sudoers, and Access Control](file:///home/hackathon_lab/PS-02)
* **Objective**: Find wildcards in `/etc/sudoers`, identify world-writable path variables, and locate processes running with high POSIX capabilities.
* **Key Commands**: `sudo -l`, `getcap -r /`, `groups`, `getfacl`

### [PS-03: Package Management and Deployment Supply Chain](file:///home/hackathon_lab/PS-03)
* **Objective**: Identify unsigned repositories, trace malicious environment injection, and audit shared library hijacking.
* **Key Commands**: `apt-cache policy`, `dpkg --audit`, check `/etc/ld.so.preload`

### [PS-04: Network Stack Boundaries and Internal Services](file:///home/hackathon_lab/PS-04)
* **Objective**: Scan local network socket boundaries, audit open firewall forward chains, and check insecure IPC paths.
* **Key Commands**: `ss -tlnp`, `iptables -L -n -v`, `nc`, `socat`

### [PS-05: Boot Integrity and Systemd Unit Lifecycles](file:///home/hackathon_lab/PS-05)
* **Objective**: Audit readable boot configurations, weak systemd service units, and crontabs.
* **Key Commands**: inspect `grub.cfg`, `systemctl cat <unit>`, `crontab -l`

### [PS-06: Display Servers, IPC, and GUI Layers](file:///home/hackathon_lab/PS-06)
* **Objective**: Audit permissions on display authentication cookies (`.Xauthority`) and eavesdrop on weak D-Bus policies.
* **Key Commands**: `xauth list`, check `dbus` config templates, search autostart directories

### [PS-07: Storage Boundaries, Symlinks, and File Systems](file:///home/hackathon_lab/PS-07)
* **Objective**: Audit symbolic links to administrative files, sticky bit behavior, and mount options.
* **Key Commands**: `find / -nouser`, `readlink`, `findmnt`

### [PS-08: Log Rotation, Auditing Engines, and Monitoring](file:///home/hackathon_lab/PS-08)
* **Objective**: Discover log suppression rules, unrotated bulky logs, and auditing engine bypasses.
* **Key Commands**: `auditctl -l`, `ausearch`, check `rsyslog.conf`, `logrotate`

### [PS-09: Cryptographic Deployments and Protocol Standards](file:///home/hackathon_lab/PS-09)
* **Objective**: Locate hardcoded SSH private keys, inspect invalid certificate paths, and locate legacy MD5 hashes.
* **Key Commands**: `openssl x509 -text`, `ssh-keygen -l`, check `/etc/shadow` simulations

### [PS-10: Restricted Access, Sockets, and System Hardening Validation](file:///home/hackathon_lab/PS-10)
* **Objective**: Sniff Docker socket exposures, database credentials, and trace live Unix domain sockets.
* **Key Commands**: `docker ps`, `sqlite3`, query Unix socket buffers with `socat`

---

## 🧹 Cleaning Up / Resetting the Lab
To restore your system and completely remove all created directories, lab configurations, and the `hackathon_lab` user:
```bash
sudo userdel -r hackathon_lab
sudo rm -rf /var/log/.audit_flags
```

## 🤝 Contribution & License
This project is licensed under the MIT License. Contributions are welcome! Please submit a Pull Request or open an issue to suggest new audit scenarios or hardening benchmarks.

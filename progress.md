# Linux learning progress

Book: **How Linux Works, 3rd Edition** by Brian Ward (`Linux.pdf`, 467 pages)
Goal: master Linux and land a job as a Linux engineer.
Lab machines: this Raspberry Pi (Ubuntu 26.04) and the VM (`ssh vm`, Ubuntu 24.04). Open both with `./dual-terminal.sh`.

**PDF page = book page + 26.** For example, book page 1 (Chapter 1) is PDF page 27.

How each section works: **Learn** it (what and why), **Lab** it (hands-on on the Pi/VM), **Check** it (quiz), and note the **Interview** angle.
Mark a section `[x]` only after the quiz is passed.

Priority: **Core** = commonly needed on the job and asked in interviews. **Medium** = useful background. **Low** = skim.

## Learning path for a trading-infra job (decided 2026-11-18)

Focus on what a Linux/infra engineer at a trading firm uses every day. Low-value chapters are removed; old or rarely used sections are marked **skim** (5-minute summary, no lab) or ~~struck through~~ (skipped).

| Order | Chapter | Why it matters for trading infra |
|---|---|---|
| ✅ | Ch1, Ch2 | foundations |
| 1 | Ch3 Devices (finish fast) | disk speed/health, stable NIC and disk names (udev) |
| 2 | Ch4 Disks & filesystems | "disk full" is a top incident; mounts, fstab, UUIDs |
| 3 | **Ch9 Networking** | market data (UDP multicast), orders (TCP), latency, routing, firewalls |
| 4 | **Ch10 Network services** | ss, tcpdump, sockets, SSH server, network security |
| 5 | Ch6 systemd | every trading service runs as a unit (INC-001 fix) |
| 6 | Ch7 Logs, time, cron, users | time sync is critical in trading; cron jobs; log rotation |
| 7 | Ch8 Processes & resources | CPU/memory/IO troubleshooting, cgroups (needed for containers) |
| 8 | Ch11 Shell scripts | automation, health checks, runbooks |
| 9 | Ch5 Boot (fast) | GRUB, kernel parameters, "server won't boot" |
| 10 | Ch12 File transfer (rsync only) | backups, moving tick data |
| 11 | **Ch17 + Docker → Kubernetes** | containers and orchestration |
| 12 | Beyond the book | Ansible, Prometheus/Grafana, firewalls, cloud, RHEL |
| skim | Ch13 User environments, Ch15 Dev tools | one short session each |
| removed | ~~Ch14 Desktop & printing~~, ~~Ch16 Compiling C source~~ | not used on trading servers |

## Chapter 1: The Big Picture
Book p.1 (PDF p.27) · Priority: Core

- [x] 1.1 Levels and Layers of Abstraction in a Linux System
- [x] 1.2 Hardware: Understanding Main Memory
- [x] 1.3 The Kernel
- [x] 1.4 User Space
- [x] 1.5 Users
- [x] 1.6 Looking Forward

## Chapter 2: Basic Commands and Directory Hierarchy
Book p.11 (PDF p.37) · Priority: Core

- [x] 2.1 The Bourne Shell: /bin/sh
- [x] 2.2 Using the Shell
- [x] 2.3 Basic Commands
- [x] 2.4 Navigating Directories
- [x] 2.5 Intermediate Commands
- [x] 2.6 Changing Your Password and Shell
- [x] 2.7 Dot Files
- [x] 2.8 Environment and Shell Variables
- [x] 2.9 The Command Path
- [x] 2.10 Special Characters
- [x] 2.11 Command-Line Editing
- [x] 2.12 Text Editors
- [x] 2.13 Getting Online Help
- [x] 2.14 Shell Input and Output
- [x] 2.15 Understanding Error Messages
- [x] 2.16 Listing and Manipulating Processes
- [x] 2.17 File Modes and Permissions
- [x] 2.18 Archiving and Compressing Files
- [x] 2.19 Linux Directory Hierarchy Essentials
- [x] 2.20 Running Commands as the Superuser
- [x] 2.21 Looking Forward

## Chapter 3: Devices
Book p.47 (PDF p.73) · Priority: Core

- [ ] 3.1 Device Files
- [ ] 3.2 The sysfs Device Path
- [ ] 3.3 dd and Devices
- [ ] 3.4 Device Name Summary
- [ ] 3.5 udev
- [ ] ~~3.6 In-Depth: SCSI and the Linux Kernel~~ (skipped)

## Chapter 4: Disks and Filesystems
Book p.69 (PDF p.95) · Priority: Core

- [ ] 4.1 Partitioning Disk Devices
- [ ] 4.2 Filesystems
- [ ] 4.3 Swap Space
- [ ] 4.4 The Logical Volume Manager
- [ ] 4.5 Looking Forward: Disks and User Space
- [ ] 4.6 Inside a Traditional Filesystem (skim)

## Chapter 5: How the Linux Kernel Boots
Book p.117 (PDF p.143) · Priority: Core

- [ ] 5.1 Startup Messages
- [ ] 5.2 Kernel Initialization and Boot Options
- [ ] 5.3 Kernel Parameters
- [ ] 5.4 Boot Loaders
- [ ] 5.5 GRUB Introduction
- [ ] ~~5.6 UEFI Secure Boot Problems~~ (skipped)
- [ ] ~~5.7 Chainloading Other Operating Systems~~ (skipped)
- [ ] 5.8 Boot Loader Details (skim)

## Chapter 6: How User Space Starts
Book p.137 (PDF p.163) · Priority: Core

- [ ] 6.1 Introduction to init
- [ ] 6.2 Identifying Your init
- [ ] 6.3 systemd
- [ ] ~~6.4 System V Runlevels~~ (skipped)
- [ ] ~~6.5 System V init~~ (skipped)
- [ ] 6.6 Shutting Down Your System
- [ ] 6.7 The Initial RAM Filesystem (skim)
- [ ] 6.8 Emergency Booting and Single-User Mode
- [ ] 6.9 Looking Forward

## Chapter 7: System Configuration: Logging, System Time, Batch Jobs, and Users
Book p.167 (PDF p.193) · Priority: Core

- [ ] 7.1 System Logging
- [ ] 7.2 The Structure of /etc
- [ ] 7.3 User Management Files
- [ ] 7.4 getty and login
- [ ] 7.5 Setting the Time
- [ ] 7.6 Scheduling Recurring Tasks with cron and Timer Units
- [ ] 7.7 Scheduling One-Time Tasks with at
- [ ] 7.8 Timer Units Running as Regular Users
- [ ] 7.9 User Access Topics
- [ ] 7.10 Pluggable Authentication Modules
- [ ] 7.11 Looking Forward

## Chapter 8: A Closer Look at Processes and Resource Utilization
Book p.199 (PDF p.225) · Priority: Core

- [ ] 8.1 Tracking Processes
- [ ] 8.2 Finding Open Files with lsof
- [ ] 8.3 Tracing Program Execution and System Calls
- [ ] 8.4 Threads
- [ ] 8.5 Introduction to Resource Monitoring
- [ ] 8.6 Control Groups (cgroups)
- [ ] 8.7 Further Topics

## Chapter 9: Understanding Your Network and Its Configuration
Book p.223 (PDF p.249) · Priority: Core

- [ ] 9.1 Network Basics
- [ ] 9.2 Packets
- [ ] 9.3 Network Layers
- [ ] 9.4 The Internet Layer
- [ ] 9.5 Routes and the Kernel Routing Table
- [ ] 9.6 The Default Gateway
- [ ] 9.7 IPv6 Addresses and Networks
- [ ] 9.8 Basic ICMP and DNS Tools
- [ ] 9.9 The Physical Layer and Ethernet
- [ ] 9.10 Understanding Kernel Network Interfaces
- [ ] 9.11 Introduction to Network Interface Configuration
- [ ] 9.12 Boot-Activated Network Configuration
- [ ] 9.13 Problems with Manual and Boot-Activated Network Configuration
- [ ] 9.14 Network Configuration Managers
- [ ] 9.15 Resolving Hostnames
- [ ] 9.16 Localhost
- [ ] 9.17 The Transport Layer: TCP, UDP, and Services
- [ ] 9.18 Revisiting a Simple Local Network
- [ ] 9.19 Understanding DHCP
- [ ] 9.20 Automatic IPv6 Network Configuration (skim)
- [ ] 9.21 Configuring Linux as a Router
- [ ] 9.22 Private Networks (IPv4)
- [ ] 9.23 Network Address Translation (IP Masquerading)
- [ ] 9.24 Routers and Linux
- [ ] 9.25 Firewalls
- [ ] 9.26 Ethernet, IP, ARP, and NDP (skim)
- [ ] ~~9.27 Wireless Ethernet~~ (skipped)
- [ ] 9.28 Summary

## Chapter 10: Network Applications and Services
Book p.269 (PDF p.295) · Priority: Core

- [ ] 10.1 The Basics of Services
- [ ] 10.2 A Closer Look
- [ ] 10.3 Network Servers
- [ ] ~~10.4 Pre-systemd Network Connection Servers: inetd/xinetd~~ (skipped)
- [ ] 10.5 Diagnostic Tools
- [ ] ~~10.6 Remote Procedure Calls~~ (skipped)
- [ ] 10.7 Network Security
- [ ] 10.8 Looking Forward
- [ ] 10.9 Network Sockets
- [ ] 10.10 Unix Domain Sockets (skim)

## Chapter 11: Introduction to Shell Scripts
Book p.291 (PDF p.317) · Priority: Core

- [ ] 11.1 Shell Script Basics
- [ ] 11.2 Quoting and Literals
- [ ] 11.3 Special Variables
- [ ] 11.4 Exit Codes
- [ ] 11.5 Conditionals
- [ ] 11.6 Loops
- [ ] 11.7 Command Substitution
- [ ] 11.8 Temporary File Management
- [ ] 11.9 Here Documents
- [ ] 11.10 Important Shell Script Utilities
- [ ] 11.11 Subshells
- [ ] 11.12 Including Other Files in Scripts
- [ ] 11.13 Reading User Input
- [ ] 11.14 When (Not) to Use Shell Scripts

## Chapter 12: Network File Transfer and Sharing
Book p.315 (PDF p.341) · Priority: Core

- [ ] 12.1 Quick Copy
- [ ] 12.2 rsync
- [ ] ~~12.3 Introduction to File Sharing~~ (skipped)
- [ ] ~~12.4 Sharing Files with Samba~~ (skipped)
- [ ] 12.5 SSHFS (skim)
- [ ] ~~12.6 NFS~~ (skipped)
- [ ] ~~12.7 Cloud Storage~~ (skipped)
- [ ] ~~12.8 The State of Network File Sharing~~ (skipped)

## Chapter 13: User Environments
Book p.335 (PDF p.361) · Priority: Skim (one short session)

- [ ] 13.1 Guidelines for Creating Startup Files
- [ ] 13.2 When to Alter Startup Files
- [ ] 13.3 Shell Startup File Elements
- [ ] 13.4 Startup File Order and Examples
- [ ] 13.5 Default User Settings
- [ ] 13.6 Startup File Pitfalls
- [ ] 13.7 Further Startup Topics

## Chapter 15: Development Tools
Book p.363 (PDF p.389) · Priority: Skim (gcc, make, shared libraries only)

- [ ] 15.1 The C Compiler
- [ ] 15.2 make
- [ ] ~~15.3 Lex and Yacc~~ (skipped)
- [ ] 15.4 Scripting Languages
- [ ] ~~15.5 Java~~ (skipped)
- [ ] ~~15.6 Looking Forward: Compiling Packages~~ (skipped)

## Chapter 17: Virtualization
Book p.401 (PDF p.427) · Priority: Core, followed by Docker and Kubernetes

- [ ] 17.1 Virtual Machines
- [ ] 17.2 Containers
- [ ] 17.3 Runtime-Based Virtualization

## Beyond the book: job skills to add

The book explains how Linux works but skips some day-to-day job skills. We'll cover these alongside the chapters:

- [ ] Package management in depth: `apt`/`dpkg` (Ubuntu) and `dnf`/`rpm` (Red Hat family)
- [ ] Red Hat family systems (RHEL, Rocky, Alma), which are common in enterprise jobs and used by the RHCSA exam
- [ ] Security hardening: SSH hardening, `ufw`/`firewalld`/`nftables`, AppArmor/SELinux, fail2ban
- [ ] Git and version control
- [ ] Containers in practice: Docker/Podman, plus Kubernetes basics
- [ ] Automation: Ansible
- [ ] Web servers and reverse proxies: nginx
- [ ] Monitoring and logs at scale: Prometheus/Grafana, log rotation
- [ ] Backups: rsync, snapshots, restore testing
- [ ] Cloud basics (AWS / Oracle Cloud, where your VM likely lives)
- [ ] A troubleshooting method: "the server is slow", "the site is down", "the disk is full" walkthroughs
- [ ] Interview practice: mock questions per chapter, plus a homelab write-up for your CV

## Session log

| Date | What we covered | Notes |
|---|---|---|
| 2026-11-07 | Set up tmux dual terminal, SSH key + config for the VM, added the book | Topics touched: apt, ssh-keygen, ~/.ssh/config, known_hosts fingerprints, tmux, df -h |
| 2026-11-08 | Ch1 Lesson 1: abstraction, 3 layers, kernel vs user mode, kernel threads, main memory/state/image. Quiz passed | Notes: notes/ch01-big-picture.md. Learned: top/q/Ctrl-c, ps columns, paths (./ vs ~ vs /) |
| 2026-11-08 | Ch1 Lesson 2: kernel jobs, context switch, virtual memory/MMU/page table, drivers, syscalls fork+exec (watched with strace), pseudodevices. Quiz passed | Fixed: Q4 (fork then exec, not what ls does); Q3 re-explained with the hotel |
| 2026-11-09 | Ch1 Lesson 3: user space layers (Figure 1-3 on Pi vs VM), users/UIDs, root (UID 0, still user mode), groups, least privilege; system calls re-explained with cat traces. Quiz passed | Fixed: Q3 least privilege limits damage (not about user mode); Q4 groups = shared file access. Learned: always read the prompt (rebooted VM dropped SSH) |
| 2026-11-10 | Ch1 summary + MMU/page tables deep dive. Ch2 Lesson 1: shell (bash; /bin/sh -> dash on Ubuntu), $ vs #, stdin/stdout, Ctrl-D vs Ctrl-C, ls/cp/mv/touch/rm/echo, rm vs rmdir vs rm -r, time zones (Pi AEDT vs VM UTC). Quiz passed | Fixed: rename = mv, not cp. Tip: Tab completion avoids typos. Project repo trading-infra-lab created |
| 2026-11-10 | Ch2 Lesson 2: absolute/relative paths, . .. ~, cd is a built-in (fork), mkdir/rmdir/rm -r, globbing (shell expands first), grep -i -v -c -w, less, pwd -P, diff -u, file, find/locate, head/tail -f, sort. Found 847 SSH attacks on the VM (blocked: keys only). First own Git commit! grep re-explained in Nepali. Quiz passed | Fixed: shell (not ls) expands *; grep -v nologin /etc/passwd (typos); cd .. needs a space |
| 2026-11-10 | Ch2 Lesson 3 (in progress): passwd/chsh, dot files, shell vs env vars (export), PATH, special chars, Ctrl shortcuts, vi survival kit (first file saved), man sections. Also: GID explained | Quiz: Q1 & Q4 ok; **retry Q2 (export), Q3 (PATH), Q5 (man 5 passwd) next session** before ticking 2.6–2.13 |
| 2026-11-11 | Ch2 Lesson 3 retry passed (export, PATH, man 5 passwd). Lesson 4: > >> \| 2> 2>&1 < /dev/null, set -C, error anatomy, fix the first error first, 7 common errors (reproduced on both), ENOENT via strace, segfault = exit 139. Quiz passed. Also: why tmux closed (exit in both panes), where /etc/passwd lives | Fixed: Permission denied covers read, write AND execute, not only making changes |
| 2026-11-11 | Ch2 Lesson 5: ps (x/ax/u/w, STAT S/R/T/D/Z/I), signals TERM/INT/KILL/STOP/CONT/HUP, kill -l, exit = 128+signal (130/137/143), job control Ctrl-Z/jobs/fg/bg, &, $$ vs $!. Own job-control run; kill errors on VM (No such process vs Operation not permitted). 13 real-world trading scenarios written; drills run on the Pi | Quiz 4.5/5 after re-explain. Fixed: $? = exit status, $! = last background PID; give the "why" for TERM before -9. **To do: run the scenario drills on the VM (bottom pane, ubuntu@bot-vnic)** |
| 2026-11-12 to 11-14 | Ch2 Lesson 6: file modes (type + user/group/other), r/w/x on files vs directories, chmod symbolic + octal (644/600/755/700/711), setuid (passwd), sticky bit (/tmp), umask 002 vs 022/077, symbolic links (ln -s, broken links). Lab done on the VM by me. Quiz passed 5/5 with hints | Fixed: mode is exactly 10 characters; x on a directory = enter/access, not "execute"; quotes must match (" vs '). Finding: /home/ubuntu on the VM is 755 (world-readable). Learned: exit closes a pane, Ctrl-b d detaches; `l`/`ll` are aliases |
| 2026-11-14 | Ch2 Lesson 7 taught (2.18–2.21): tar/gzip (c x t z v f, list before extract), directory hierarchy (/etc, /var/log, /usr, /opt, /proc...), sudo, /etc/sudoers, visudo, sudo logs; read-only sudo audit of both boxes. **First trading-infra-lab task done on both boxes**: feed user + feedgrp, traders group, trader1, /opt/trading layout, role tests, /home/ubuntu 750. New commands used: useradd, groupadd, groupmod, userdel, chown, sudo -u, mkdir -p | **Lesson 7 quiz still to do** (then tick 2.18–2.21). Fixed: ran VM commands on the Pi → reverted with userdel (read the prompt!); feed is a user/group, not a folder (ls -l: 3rd column user, 4th group). Finding: both boxes run an older kernel than the one installed (reboot pending). Planned: trader2/trader3 with real logins |
| 2026-11-16/17 | Ch2 Lesson 7 lab on both machines: tar cvf / czvf / tzvf / xzvf into restore/, sizes (3 logs 506,682 → .tar 512,000 → .tar.gz ~200,600), tar keeps mode/owner/date, sudo -l (two rules, NOPASSWD wins), kernel running vs installed. Quiz: Q1 tar vs gzip ✅, Q2 c/x/t/z/f ✅, Q4 why sudo ✅; Q3 (/etc/ssh/sshd_config, /var/log) and Q5 (visudo) taught | **Retry Q3, Q5 + bonus (setgid s on logs) next session**, then tick 2.18–2.21. Fixed: skipped tar czvf on the Pi → extract had nothing to unpack (read errors before moving on). Learned: gzip compresses one file; only one mode c/x/t; f is followed by the name; /etc = how it's set up, /var/log = what happened |
| 2026-11-18 | Lesson 7 retry passed: Q3 (/etc/ssh/sshd_config, /var/log) and Q5 (sudo visudo: syntax check; locked root + broken sudoers = no way back to root). **Chapter 2 complete** | Bonus (setgid s on logs) asked again |

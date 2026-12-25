# Chapter 3: Devices

Book p.47–68 (PDF p.73–94) · 6 sections · split into 4 lessons

| Lesson | Sections | PDF pages |
|---|---|---|
| 1 | intro, 3.1 Device files, 3.2 sysfs, 3.3 dd | 73–77 |
| 2 | 3.4 Device name summary (disks, terminals, serial, audio...) | 77–82 |
| 3 | 3.5 udev | 82–88 |
| 4 | 3.6 In-depth: SCSI and the Linux kernel (skipped: summary only) | 88–94 |

---

## Lesson 1: Device files, sysfs, dd (intro, 3.1–3.3, PDF p.73–77)

### Learn

#### The big idea
The kernel drives the hardware (Ch1). To let user programs talk to a device, it shows the device **as a file**. A program writes to that file with normal file operations, and the kernel hands the data to the **device driver** instead of a disk.

```
echo blah blah > /dev/null      # looks like writing a file; the kernel's null driver throws it away
```

Device files are also called **device nodes**. They live in **`/dev`**.

Not every device has one: **network interfaces (eth0, wlan0) have no device file**; the kernel uses other interfaces for them (Ch9).

#### 3.1 Device file types: the first letter of `ls -l`
| Letter | Type | How data moves | Example |
|---|---|---|---|
| `b` | **block** device | fixed-size chunks; has a size; jump to any block (random access) | disks: `/dev/sda`, `/dev/sda1` |
| `c` | **character** device | a stream of bytes; no size; can't go back | `/dev/null`, `/dev/zero`, terminals, printers |
| `p` | named **pipe** | like a character device, but another *process* is on the other end | `mkfifo` |
| `s` | **socket** | process-to-process communication (Ch10); often outside `/dev` | `/run/systemd/journal/socket` |

(The rest of Ch2's types still apply: `-` file, `d` directory, `l` symlink.)

**Major and minor numbers**: where a normal file shows its size, a device shows two numbers:
```
brw-rw---- 1 root disk 8, 1 ... /dev/sda1
                       │  └─ minor: which one (partition 1)
                       └──── major: which driver (8 = SCSI disk)
```
Similar devices share a major number: `sda`, `sda1`, `sdb` are all major 8.

#### 3.2 sysfs: `/sys/devices`
`/dev/sda` is short and handy, but tells you almost nothing, and **names are given in the order devices are found**, so `sda` can become `sdb` after a reboot or a hardware change.

The kernel also shows every device **by its real hardware location** in `/sys/devices` (sysfs, a virtual filesystem like `/proc`):

| | `/dev/sda` | `/sys/devices/.../block/sda` |
|---|---|---|
| Purpose | **use** the device (read/write data) | **look at / manage** the device (info) |
| Type | one device file | a directory of small info files |

Useful files in a disk's sysfs directory: `dev` (major:minor), `size` (in 512-byte sectors), `removable`, `ro` (read-only), `device/model`.

Shortcut: **`/sys/block`** has symlinks to every block device's real sysfs path.

Find the sysfs path and details of a `/dev` name:
```bash
udevadm info --query=all --name=/dev/sda
```

#### 3.3 dd
`dd` copies data in fixed-size **blocks** from an input to an output. It can copy a piece from the **middle** of a file or device.

Odd option style (from old IBM JCL): `name=value`, no dashes.

| Option | Meaning |
|---|---|
| `if=file` | **i**nput **f**ile (default: stdin) |
| `of=file` | **o**utput **f**ile (default: stdout) |
| `bs=size` | block size: bytes per read/write (`1k` = 1024, `1M`) |
| `count=n` | copy only n blocks (**always use it with endless inputs** like `/dev/zero`) |
| `skip=n` | skip the first n blocks of the **input** |
| `ibs=`/`obs=` | separate input/output block sizes |

```bash
dd if=/dev/zero of=new_file bs=1024 count=1   # one 1,024-byte block of zeros
```

⚠️ **dd is called "disk destroyer"** for a reason. `of=/dev/sda` overwrites the disk with no "are you sure?". Rules:
- Read the `of=` part **twice** before pressing Enter.
- When learning, write only to a **new file** in your own folder.
- Check device names with `lsblk` first (names can change, see 3.2).

Real uses: create a test file of exact size, wipe a disk, copy a disk image to a USB stick, back up the first sector (MBR) of a disk.

### Real output (read-only, 2026-11-18)

#### Special character devices: same on both machines
```
crw-rw-rw- 1 root root 1, 3  /dev/null      # the bin: throws away writes, reads give "end of file"
crw-rw-rw- 1 root root 1, 5  /dev/zero      # endless zero bytes
crw-rw-rw- 1 root root 1, 8  /dev/random    # random bytes
crw-rw-rw- 1 root root 1, 9  /dev/urandom   # random bytes
crw-rw-rw- 1 root tty  5, 0  /dev/tty       # "my terminal", whichever it is
```
All major **1** ("mem" driver), different minors. Mode `rw-rw-rw-`: everyone may use them.

#### Disks: the two machines are different
```
Pi:
brw-rw---- 1 root disk   8, 0  /dev/sda          # whole USB stick
brw-rw---- 1 root disk   8, 1  /dev/sda1         # partition 1
brw-rw---- 1 root disk   8, 2  /dev/sda2         # partition 2
brw-rw---- 1 root disk 179, 0  /dev/mmcblk0      # SD card slot (different driver: major 179)

VM:
brw-rw---- 1 root disk 8,  0   /dev/sda
brw-rw---- 1 root disk 8,  1   /dev/sda1
brw-rw---- 1 root disk 8, 14   /dev/sda14
brw-rw---- 1 root disk 8, 15   /dev/sda15
```
Disks are `brw-rw----` **root:disk**: normal users can't read a raw disk (that would bypass all file permissions), only root and the `disk` group.

```
$ lsblk -o NAME,MAJ:MIN,TYPE,SIZE,MOUNTPOINTS        (loop devices left out)
Pi:                                         VM:
sda       8:0   disk  28.7G                 sda      8:0   disk    50G
├─sda1    8:1   part   512M /boot/firmware  ├─sda1   8:1   part  49.9G /
└─sda2    8:2   part  28.2G /               ├─sda14  8:14  part     4M
mmcblk0 179:0   disk  30.6M                 └─sda15  8:15  part   106M /boot/efi
```
- **Pi**: the whole system runs from a 28.7 GB **USB stick**. Partition 1 holds the boot firmware, partition 2 is `/`.
- **VM**: a 50 GB cloud disk. `sda15` is the EFI boot partition, `sda14` a tiny BIOS-boot partition (Ch5).
- **loop** devices (`loop0`...) are files used as disks: every **snap** package is mounted that way (Ch4).

Device types in `/dev` (count of the first letter):
| | b (block) | c (char) | d (dir) | l (link) |
|---|---|---|---|---|
| Pi | 24 | 154 | 17 | 6 |
| VM | 16 | 161 | 17 | 8 |

A real socket (not in `/dev`!), the system log's: `srw-rw-rw- root root /run/systemd/journal/socket`. `/dev/log` is a symlink into `/run/systemd/journal/`.

#### sysfs: where the disk really is
```
Pi:  /sys/block/sda -> ../devices/platform/scb-bus@fc000000/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.4/1-1.4:1.0/host0/target0:0:0/0:0:0:0/block/sda
VM:  /sys/block/sda -> ../devices/pci0000:00/0000:00:04.0/virtio1/host0/target0:0:0/0:0:0:1/block/sda
```
Read the path like an address, left to right:
- **Pi**: system bus → PCIe → USB controller → **USB port 1-1.4** → SCSI host → disk. So the root disk is a USB device. That's why `sd` (SCSI disk) is used for a USB stick: USB storage talks the SCSI protocol.
- **VM**: PCI → **virtio** (the hypervisor's virtual hardware) → SCSI → disk. There is no physical disk: the cloud presents one.

```
                   dev    size (sectors)  removable  ro  model
Pi  /sys/block/sda 8:0    60,125,184      1          0   Cruzer Blade     (a SanDisk USB stick)
Pi  mmcblk0        179:0  62,688          0          0
VM  /sys/block/sda 8:0    104,857,600     0          0   BlockVolume      (cloud block storage)
```
Size check: 104,857,600 × 512 bytes = 53,687,091,200 bytes = **50 GiB** ✅ (matches lsblk).

**Pi finding:** the root disk is a **removable USB stick** (`removable=1`). Cheap USB sticks are slow and wear out under constant writes (logs!). Together with the power losses, it is one of the suspects for the Pi's freezes (see INC-002). A real server would use an SSD; a trading box would never run `/` on a USB stick.

### My own lab run on the Pi (2026-11-18)

```
$ tty
/dev/pts/1
$ ls -l $(tty)
crw------- 1 rabindrakunwar tty 136, 1 Nov 17 21:55 /dev/pts/1
```
- My terminal window is a **pseudoterminal** (`pts`): software pretending to be a terminal (tmux/SSH). Major 136 = pts driver, minor 1 = the second one (pts/0 is the first).
- Unlike `/dev/tty` (`rw-rw-rw-`), my own pts is `rw-------` and **owned by me**: other users can't read my screen or type into it.
- `echo "hello..." > $(tty)` printed the text on my own screen: writing to the terminal device = showing it.

```
$ head -c 16 /dev/urandom | od -x
0000000 799b b7fa 22df a923 0c43 4ef3 952c 1b7f
0000020
```
16 random bytes shown in hex (`od` = octal dump; `-x` = hex). The last line `0000020` is the end offset **in octal**: 20 octal = 16 decimal bytes. Run it again: different every time.

```
$ dd if=/dev/zero of=test.img bs=1M count=10
10+0 records in
10+0 records out
10485760 bytes (10 MB, 10 MiB) copied, 0.0186938 s, 583 MB/s
```
- `10+0 records`: 10 full blocks, 0 partial blocks. 10 × 1,048,576 = 10,485,760 bytes.
- **583 MB/s is not the USB stick's speed.** A USB 2/3 stick writes maybe 10–100 MB/s. dd finished as soon as the data was in the kernel's **page cache (RAM)**; the kernel writes it to the stick later. To measure the real disk, force the write to finish: `dd if=/dev/zero of=test.img bs=1M count=100 conv=fdatasync`.

```
$ seq 1 1000 > numbers.txt
$ dd if=numbers.txt bs=10 skip=5 count=2
(blank line)
21
...
26
22+0 records in        <- really "2" (the last byte copied, no newline) + "2+0 records in"
2+0 records out
20 bytes copied
```
dd counts **bytes, not lines**. `skip=5` × `bs=10` = skip the first **50 bytes**. Lines 1–9 are 2 bytes each (`1\n`), lines 10+ are 3 bytes (`10\n`): 18 + 3×10 = 48 bytes covers 1–20, so byte 50 is the newline after `20`. The 20 bytes copied (checked with `od -c`):
```
\n 2 1 \n 2 2 \n 2 3 \n 2 4 \n 2 5 \n 2 6 \n 2
```
The final `2` (start of `27`) has no newline, so dd's own report got glued to it: "22+0 records in". (My hint before the lab, "starts at 12", was wrong.)

```
$ lsblk                     (loops left out)
NAME    MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda       8:0    1  28.7G  0 disk
├─sda1    8:1    1   512M  0 part /boot/firmware
└─sda2    8:2    1  28.2G  0 part /
$ cat /sys/block/sda/size /sys/block/sda/removable /sys/block/sda/device/model
60125184
1
Cruzer Blade
```
- `RM 1` = removable, `RO 0` = writable. The snap `loop` devices are `RO 1` (read-only images).
- `lsblk` gets its RM column from the same `/sys/block/sda/removable` file I read with `cat`: tools read sysfs.
- 60,125,184 sectors × 512 = 30,784,094,208 bytes ≈ 28.7 GiB.

### VM run (2026-11-18)
- `tty` → `/dev/pts/0` (the only terminal on the VM: my SSH session), while the Pi gave `pts/1` (pts/0 was taken). Each new terminal gets the next free number.
- `dd if=numbers.txt ...` in `~` first failed: `No such file or directory` (ENOENT). `numbers.txt` existed only on the Pi: two machines, two filesystems. Worked after creating it in `~/lab/devlab`.
- model = `BlockVolume`, removable = 0.
- **Real write speed** (data forced to the disk with `conv=fdatasync`):
  ```
  $ dd if=/dev/zero of=test.img bs=1M count=100 conv=fdatasync
  104857600 bytes (105 MB, 100 MiB) copied, 2.50207 s, 41.9 MB/s
  ```
  **41.9 MB/s**: a network-attached cloud volume on a small free-tier VM, throttled by the provider. Compare with the 583 MB/s "speed" on the Pi without `fdatasync`, which was only RAM.

Mistakes: the first `dd` ran in my home directory before `cd ~/lab/devlab`, leaving a 10 MB `~/test.img`; I also pasted the comment line (`# input output ...`), which bash ignores. Check the prompt (the folder) before writing files.

### Interview angle
- **"Everything is a file. What does that mean?"** Devices appear as files in `/dev`; programs use normal read/write, and the kernel passes the data to the driver.
- **"Block vs character device?"** Block: fixed-size chunks, random access, has a size (disks). Character: byte stream, no size (terminals, `/dev/null`).
- **"What are major/minor numbers?"** Major = which driver, minor = which device for that driver.
- **"What's the difference between /dev and /sys?"** `/dev` is for using a device; `/sys` is for information and settings, organised by real hardware path.
- **"Why might /dev/sdb become /dev/sda?"** Names are given in detection order. Use UUIDs or labels in `/etc/fstab` (Ch4).
- **"How do you create a 100 MB test file?"** `dd if=/dev/zero of=test.img bs=1M count=100`.
- **"What's the danger of dd?"** It writes exactly where `of=` says, without asking. Check with `lsblk`, double-check `of=`.

---

## Lesson 2: Device names, udev, and the rest of Ch3 (3.4–3.6, PDF p.77–94)

Trading-focused: the useful device names, then **udev** (stable names for disks and network cards). 3.6 (SCSI internals) is a summary only.

### Learn

#### 3.4 Device name summary: the ones that matter on a server
| Name | What | Where you'll meet it |
|---|---|---|
| `/dev/sd*` | disks via the SCSI layer: SATA, SAS, **USB sticks**, many cloud disks | Pi USB stick, VM cloud disk |
| `/dev/nvme*` | NVMe SSDs (`nvme0n1`, partition `nvme0n1p1`) | **fast trading servers**, modern cloud |
| `/dev/vd*`, `/dev/xvd*` | virtual disks (virtio, Xen/AWS) | other clouds and VMs |
| `/dev/dm-*`, `/dev/mapper/*` | LVM / encrypted volumes (Ch4) | enterprise servers |
| `/dev/sr*` | CD/DVD | ~~rarely~~ |
| `/dev/tty1...` | virtual consoles (the screen attached to the machine; Ctrl-Alt-F1) | data-centre "crash cart" |
| `/dev/pts/*` | pseudoterminals: SSH, tmux | every login |
| `/dev/tty` | "my controlling terminal" | |
| `/dev/ttyS*` | serial ports (`ttyS0` = COM1) | **cloud serial console**: the way in when SSH is broken |
| `/dev/ttyUSB*`, `/dev/ttyACM*` | USB serial adapters | network switch consoles |
| `/dev/lp*`, `/dev/snd/*` | printers, audio | ~~not on servers~~ |

Ways to find a device's name: `lsblk`, `udevadm info`, `/sys`, `journalctl -k` (kernel messages), `mount`, `cat /proc/devices` (major numbers per driver).

**Names change.** The kernel names devices in the order it finds them: remove `sdb` and the old `sdc` becomes `sdb`. Config files must use **stable names** (UUID or by-id), never `sdX`.

You don't create device files any more: `mknod /dev/sda1 b 8 1` exists but devtmpfs + udev do it for you. The only ones you might make: a named pipe (`mkfifo`) or a socket.

#### 3.5 udev
```
new device ──► kernel creates /dev/sda (devtmpfs) ──► sends a "uevent" ──► systemd-udevd
                                                                              │
                                    reads rules, sets permissions, runs helpers, creates
                                    stable symlinks: /dev/disk/by-id, by-uuid, by-path,
                                    renames network cards (eth0 → ens3)
```
- **devtmpfs**: a RAM filesystem on `/dev`; the kernel creates the device files itself, early in boot.
- **systemd-udevd** (user space, runs as root) then does the rest: permissions, symlinks, names, notifying other programs.
- **Rules**: `/lib/udev/rules.d` = defaults from packages; `/etc/udev/rules.d` = **admin overrides** (same idea as `/lib/systemd` vs `/etc/systemd`).
- Rule syntax: `==` / `!=` are **conditions**; `=`, `+=`, `:=` are **actions**. Example:
  ```
  KERNEL=="sd*", ENV{DEVTYPE}=="disk", SYMLINK+="disk/by-id/$env{ID_BUS}-$env{ID_SERIAL}"
  └── if the name starts with sd and it's a whole disk ──┘ └── then add this symlink ──┘
  ```
- **udevadm**: the admin tool.
  - `udevadm info --query=all --name=/dev/sda`: everything udev knows. Prefixes: `P:` sysfs path, `N:` node name, `S:` symlinks, `E:` properties.
  - `udevadm monitor` (add `--property`, `--kernel`, `--udev`, `--subsystem-match=block`): watch events live while you plug something in. Each event appears twice: KERNEL (raw) then UDEV (after rules).

#### Stable names: why a trading firm cares
| Problem | Stable fix |
|---|---|
| Data disk becomes `sdb` → `sdc` after adding a disk; `/etc/fstab` mounts the wrong disk or boot fails | mount by **UUID** (`/dev/disk/by-uuid/...`), Ch4 |
| Need to know **which physical disk** to pull out of a server | `/dev/disk/by-id/...` contains model + **serial number** |
| Market-data NIC must keep its name, because firewall rules, IRQ pinning and the feed config all name it | **predictable network names** (`ens3`, `enp0s3`) from udev, or a custom `.link`/udev rule |

#### 3.6 In-depth: SCSI (summary only)
- SCSI was a hardware bus; today the **SCSI command set** is used by USB storage, SATA (through `libata`), SAS and many cloud disks. That's why they are all `sd*`.
- Kernel layers: upper (disk/CD driver: `sd`, `sr`) → middle (SCSI core) → lower (host adapter driver: USB storage, libata, virtio-scsi).
- `/dev/sg*` = "generic" SCSI devices for sending raw commands (CD writers, tape).
- `lsscsi` lists them as `[host:channel:target:lun]`. That's the `0:0:0:0` in the sysfs paths from Lesson 1.

### Real output (read-only, 2026-11-18)

#### Stable disk names
```
Pi /dev/disk/by-id:
usb-SanDisk_Cruzer_Blade_00017018092524134439-0:0        -> ../../sda
usb-SanDisk_Cruzer_Blade_00017018092524134439-0:0-part1  -> ../../sda1
usb-SanDisk_Cruzer_Blade_00017018092524134439-0:0-part2  -> ../../sda2
mmc-SD032_0xffffffff                                      -> ../../mmcblk0
Pi /dev/disk/by-uuid:
75A7-9F0D                             -> ../../sda1     (short = FAT boot partition)
e0052186-ed2e-4135-bffe-dd6277a39d8b  -> ../../sda2     (long = ext4 root)

VM /dev/disk/by-id:
scsi-360c142d6f77a43098a443cd741e51481  -> ../../sda   (+ -part1/-part14/-part15)
wwn-0x60c142d6f77a43098a443cd741e51481  -> ../../sda   (World Wide Name: a global disk ID)
VM /dev/disk/by-uuid:
b0635bbf-e801-4b65-8b62-525cb76314c2  -> ../../sda1    (root)
C8EE-A43F                             -> ../../sda15   (EFI)
```
All of these are **symlinks made by udev** pointing at the real device files. The by-id name holds vendor, model and **serial number**, so it never changes, whatever port or order.

#### udevadm info on the disks
```
Pi:  P: /devices/platform/.../usb1/1-1/1-1.4/.../block/sda
     N: sda
     S: disk/by-id/usb-SanDisk_Cruzer_Blade_00017018092524134439-0:0
     S: disk/by-path/platform-fd500000.pcie-pci-0000:01:00.0-usb-0:1.4:1.0-scsi-0:0:0:0
     E: ID_BUS=usb  ID_VENDOR=SanDisk  ID_MODEL=Cruzer_Blade

VM:  P: /devices/pci0000:00/0000:00:04.0/virtio1/.../block/sda
     N: sda
     S: oracleoci/oraclevda                         <- from Oracle's own udev rule
     S: disk/by-id/wwn-0x60c142d6f77a43098a443cd741e51481
     E: ID_BUS=scsi  ID_VENDOR=ORACLE  ID_MODEL=BlockVolume
```

#### A real custom udev rule (VM)
Oracle Cloud ships its own rule in the **admin** directory:
```
$ ls /etc/udev/rules.d
70-snap.snapd.rules  99-systemoci-persistent-names.rules

KERNEL=="sd*", SUBSYSTEM=="block", ENV{DEVTYPE}=="disk",
    PROGRAM="/usr/local/sbin/oci_udev_persistent_naming %k", SYMLINK+="%c"

$ ls -l /dev/oracleoci/
oraclevda   -> ../sda
oraclevda1  -> ../sda1
...
```
Read it: **if** a kernel name starts with `sd` and it's a block disk, **then** run Oracle's helper with the kernel name (`%k` = `sda`) and add a symlink named by the helper's output (`%c` = `oracleoci/oraclevda`). Cloud admins attach extra volumes by these fixed names.

Rule counts: `/lib/udev/rules.d` has 128 rules on the Pi, 77 on the VM. The Pi's `/etc/udev/rules.d` has only snap rules (snaps get device permissions this way).

#### Network card names: udev at work
```
Pi:  eth0   UP  88:a2:9e:...   driver bcmgenet (on-board Ethernet)
     wlan0  UP                 Wi-Fi
     udev offers: ID_NET_NAME_ONBOARD=end0, ID_NET_NAME_MAC=enx88a29e4a9f05 → but kept: eth0

VM:  ens3        UP  driver virtio_net
     tailscale0      (a VPN tunnel interface, not hardware)
     udev offers: ID_NET_NAME_SLOT=ens3, ID_NET_NAME_PATH=enp0s3, ID_NET_NAME_MAC=enx0200170351c0 → chosen: ens3
```
- The VM uses a **predictable name**: `en` = Ethernet, `s3` = PCI slot 3. Same slot = same name on every boot.
- The Pi keeps the old style `eth0` (Raspberry Pi images keep it on purpose), though udev computed `end0` ("on-board device 0").
- MAC-based name `enx...` exists as an option on both: stable even if the card moves slot.
- Network cards have **no `/dev` file** (Lesson 1); udev still manages them.

#### Other checks
| | Pi | VM |
|---|---|---|
| `/dev` filesystem | devtmpfs | devtmpfs (source named `udev`) |
| systemd-udevd | active, root, PID 462 | active, root |
| virtual consoles `/dev/tty0..63` | 64 | 64 |
| serial ports | none listed as ttyS | `ttyS0`–`ttyS31`: `ttyS0` is the **Oracle Cloud serial console** |

The VM's `ttyS0` matters: if SSH or sudo breaks (Ch2 Lesson 7, visudo), the cloud's **serial console** is the way back in.

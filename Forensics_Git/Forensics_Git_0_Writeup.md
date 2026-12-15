# Forensics Git 0 — Complete Writeup

## Challenge Overview
**Flag:** `academy{g17_1n_7h3_d15k_041217d8}`

Given a disk image `disk.img`, locate a Git repository inside a Linux filesystem, inspect its history, and extract the flag from a commit message.

---

## 1. Initial Analysis: Identify the Disk Image

```bash
file disk.img
```

**Output:**
```
disk.img: DOS/MBR boot sector; partition 1 : ID=0x83, active, start-CHS (0x0,0x2,0x0), end-CHS (0x3ff,0xff,0xff), startsector 2048, 614400 sectors; partition 2 : ID=0x82, start-CHS (0x3ff,0xff,0xff), end-CHS (0x3ff,0xff,0xff), startsector 616448, 524288 sectors; partition 3 : ID=0x83, start-CHS (0x3ff,0xff,0xff), end-CHS (0x3ff,0xff,0xff), startsector 1140736, 956416 sectors
```

**Why this command?**
- `file` examines the actual bytes of a file to determine its type
- A disk image is not a filesystem itself — it's a raw disk with a partition table
- We cannot mount `disk.img` directly; we must first identify partitions

**Key insight:** The image uses DOS/MBR partitioning with three partitions.

---

## 2. Partition Layout Analysis

```bash
mmls disk.img
```

**Output:**
```
DOS Partition Table
Offset Sector: 0
Units are in 512-byte sectors

      Slot    Start        End          Length       Description
000:  Meta    0            0            1            Primary Table (#0)
001:  -----   0            2047         2048         Unallocated
002:  000:000 2048         616447       614400       Linux (0x83)
003:  000:001 616448       1140735      524288       Linux Swap (0x82)
004:  000:002 1140736      2097151      956416       Linux (0x83)
```

**Why `mmls`?**
- Part of The Sleuth Kit (TSK) — standard forensic toolkit
- Shows partition table with precise sector offsets
- Sector size = 512 bytes (standard)

**Partition summary:**

| Partition | Start Sector | End Sector | Sectors | Size | Type |
|-----------|-------------|------------|---------|------|------|
| p1        | 2048        | 616447     | 614,400 | 300 MB | Linux (ext4) |
| p2        | 616448      | 1140735    | 524,288 | 256 MB | Linux Swap |
| p3        | 1140736     | 2097151    | 956,416 | 467 MB | Linux (ext4) |

**Why this matters:**
- p1 = `/boot` partition (kernel, initramfs, bootloader)
- p2 = Swap (not a filesystem we can browse)
- p3 = Root filesystem (`/`) — contains `/home`, `/etc`, `/var`, etc.

---

## 3. Attach Disk Image as Block Device

```bash
sudo losetup --find --show --read-only --partscan disk.img
```

**Output:**
```
/dev/loop0
```

**Option breakdown:**

| Option | Purpose |
|--------|---------|
| `--find` | Find first available loop device |
| `--show` | Print the assigned device path |
| `--read-only` | **Critical for forensics** — prevents any writes to evidence |
| `--partscan` | Instruct kernel to scan for partitions inside the image |

**Resulting device hierarchy:**
```
/dev/loop0
├── /dev/loop0p1  (p1)
├── /dev/loop0p2  (p2 - swap)
└── /dev/loop0p3  (p3)
```

---

## 4. Verify Filesystems on Partitions

```bash
lsblk -f
```

**Output:**
```
NAME        FSTYPE  LABEL  UUID                                 MOUNTPOINTS
loop0
├─loop0p1   ext4           <uuid> 
├─loop0p2   swap           <uuid> 
└─loop0p3   ext4           <uuid> 
sda
└─sda1      ext4           <uuid>  /
```

**Why `lsblk -f`?**
- Shows filesystem type (ext4, swap, etc.) for each block device
- Confirms p1 and p3 are ext4 (mountable), p2 is swap (not browsable)

---

## 5. Mount Partitions Read-Only

```bash
sudo mkdir -p /mnt/forensic_p1
sudo mkdir -p /mnt/forensic_p3

sudo mount -o ro,noload /dev/loop0p1 /mnt/forensic_p1
sudo mount -o ro,noload /dev/loop0p3 /mnt/forensic_p3
```

**Mount options explained:**

| Option | Meaning | Forensic Reason |
|--------|---------|-----------------|
| `ro` | Read-only | Never modify evidence |
| `noload` | Don't replay ext4 journal | Prevents metadata changes from journal recovery |

---

## 6. Identify the Root Filesystem

```bash
ls /mnt/forensic_p1
ls /mnt/forensic_p3
```

**p1 (boot partition):**
```
boot  extlinux.conf  initramfs-lts  ldlinux.sys  vmlinuz-lts  System.map
```

**p3 (root filesystem):**
```
bin  boot  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
```

**How to identify root filesystem:**
- Contains standard Linux directory hierarchy (`/home`, `/etc`, `/usr`, `/var`)
- `/home` is where user directories live — our target location

---

## 7. Locate the Git Repository

```bash
ls -la /mnt/forensic_p3/home/ctf-player/Code/secrets/
```

**Output:**
```
total 12
drwxr-xr-x 3 root root 4096 ...
drwxr-xr-x 3 root root 4096 ...
drwxr-xr-x 8 root root 4096 ... .git
-rw-r--r-- 1 root root   15 ... note.txt
```

**Why `ls -la`?**
- `-l` = long format (permissions, owner, size, timestamp)
- `-a` = show hidden files (`.` prefix)
- `.git` directory is hidden — contains all repository history

---

## 8. Inspect Git History

```bash
git -C /mnt/forensic_p3/home/ctf-player/Code/secrets log --all --oneline --decorate
```

**Output:**
```
3ced9d4 (HEAD -> master) Wrap this phrase in the flag format:
g17_1n_7h3_d15k_041217d8
```

**Why these flags?**
- `--all` = show all branches/refs
- `--oneline` = compact one-line-per-commit
- `--decorate` = show branch/tag names (HEAD, master)

**Also check the note:**
```bash
cat /mnt/forensic_p3/home/ctf-player/Code/secrets/note.txt
```
**Output:** `academy{}`

---

## 9. Flag Construction

Commit message contains: `g17_1n_7h3_d15k_041217d8`
Note.txt indicates format: `academy{}`

**Flag:** `academy{g17_1n_7h3_d15k_041217d8}`

---

## 10. Cleanup

```bash
sudo umount /mnt/forensic_p1
sudo umount /mnt/forensic_p3
sudo losetup -d /dev/loop0
```

---

## Lessons Learned

| Concept | Takeaway |
|---------|----------|
| Disk image ≠ filesystem | Always check partition table first (`file`, `mmls`, `fdisk -l`) |
| Loop devices | Bridge between file and block device — enables partition access |
| Read-only mounts | `ro,noload` preserves evidence integrity |
| Root filesystem identification | Look for `/home`, `/etc`, `/var`, `/usr` hierarchy |
| Git history | `.git` directory survives even if working tree is clean |
| Commit messages | Can contain flags directly — always `git log --all` |

---

## Command Reference

```bash
# Disk analysis
file disk.img
mmls disk.img
fdisk -l disk.img

# Attach & mount
sudo losetup --find --show --read-only --partscan disk.img
lsblk -f
sudo mount -o ro,noload /dev/loop0pX /mnt/point

# Investigation
ls -la /mnt/point/home/user/path/
git -C /mnt/point/home/user/path log --all --oneline --decorate

# Cleanup
sudo umount /mnt/point
sudo losetup -d /dev/loop0
```
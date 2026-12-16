# Forensic Git 0

| Field | Details |
|---|---|
| **Platform** | cylabs |
| **Category** | Forensics |
| **Difficulty** | Medium |
| **Tools** | file, mmls, fdisk, losetup, mount, git |
| **Flag** | `academy{g17_1n_7h3_d15k_041217d8}` |

---

## Challenge Description

> A disk image `disk.img` contains a Linux filesystem with a Git repository. The flag is located in the Git commit history.

**Artifact:** `disk.img` — a raw disk image with MBR partition table.

---

## Approach

The challenge provides a full disk image, not a single filesystem. We must first identify the partition layout, locate the root filesystem partition, mount it read-only to preserve forensic integrity, then navigate to the user's home directory to find the Git repository. The flag is embedded in a commit message, so `git log --all` reveals it directly.

---

## Step-by-Step Solution

### Step 1 — Identify the Disk Image Format

```bash
$ file disk.img
```

```
disk.img: DOS/MBR boot sector; partition 1 : ID=0x83, active, start-CHS (0x0,0x2,0x0), end-CHS (0x3ff,0xff,0xff), startsector 2048, 614400 sectors; partition 2 : ID=0x82, start-CHS (0x3ff,0xff,0xff), end-CHS (0x3ff,0xff,0xff), startsector 616448, 524288 sectors; partition 3 : ID=0x83, start-CHS (0x3ff,0xff,0xff), end-CHS (0x3ff,0xff,0xff), startsector 1140736, 956416 sectors
```

**Finding:** The image uses DOS/MBR partitioning with three partitions: two Linux (0x83) and one Linux swap (0x82). Cannot mount the raw image directly — must access individual partitions.

---

### Step 2 — Examine Partition Layout

```bash
$ mmls disk.img
```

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

**Finding:** Partition 1 (p1) = 300 MB, likely `/boot`. Partition 2 = swap. Partition 3 (p3) = 467 MB, likely root filesystem (`/`). Sector size = 512 bytes.

---

### Step 3 — Attach Disk Image as Loop Device

```bash
$ sudo losetup --find --show --read-only --partscan disk.img
```

```
/dev/loop0
```

**Finding:** The image is now accessible as `/dev/loop0` with partition devices `/dev/loop0p1`, `/dev/loop0p2`, `/dev/loop0p3`. `--read-only` and `--partscan` ensure forensic preservation and partition detection.

---

### Step 4 — Verify Filesystems on Partitions

```bash
$ lsblk -f
```

```
NAME        FSTYPE  LABEL  UUID                                 MOUNTPOINTS
loop0
├─loop0p1   ext4           <uuid> 
├─loop0p2   swap           <uuid> 
└─loop0p3   ext4           <uuid> 
sda
└─sda1      ext4           <uuid>  /
```

**Finding:** Both p1 and p3 are ext4 filesystems. p2 is swap (not browsable).

---

### Step 5 — Mount Partitions Read-Only

```bash
$ sudo mkdir -p /mnt/forensic_p1 /mnt/forensic_p3
$ sudo mount -o ro,noload /dev/loop0p1 /mnt/forensic_p1
$ sudo mount -o ro,noload /dev/loop0p3 /mnt/forensic_p3
```

**Finding:** Mounted with `ro` (read-only) and `noload` (no journal replay) to preserve original evidence state.

---

### Step 6 — Identify the Root Filesystem

```bash
$ ls /mnt/forensic_p1
$ ls /mnt/forensic_p3
```

**p1 output:**
```
boot  extlinux.conf  initramfs-lts  ldlinux.sys  vmlinuz-lts  System.map
```

**p3 output:**
```
bin  boot  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
```

**Finding:** p3 contains the standard Linux root directory hierarchy (`/home`, `/etc`, `/usr`, `/var`), confirming it as the root filesystem. p1 is the boot partition.

---

### Step 7 — Locate the Git Repository

```bash
$ ls -la /mnt/forensic_p3/home/ctf-player/Code/secrets/
```

```
total 12
drwxr-xr-x 3 root root 4096 ...
drwxr-xr-x 3 root root 4096 ...
drwxr-xr-x 8 root root 4096 ... .git
-rw-r--r-- 1 root root   15 ... note.txt
```

**Finding:** The `.git` directory exists at `/home/ctf-player/Code/secrets/`, along with a `note.txt` hint.

---

### Step 8 — Inspect Git History

```bash
$ git -C /mnt/forensic_p3/home/ctf-player/Code/secrets log --all --oneline --decorate
```

```
3ced9d4 (HEAD -> master) Wrap this phrase in the flag format:
g17_1n_7h3_d15k_041217d8
```

**Finding:** The commit message directly contains the flag phrase. The `note.txt` confirms the format is `academy{}`.

---

### Step 9 — Read the Hint File

```bash
$ cat /mnt/forensic_p3/home/ctf-player/Code/secrets/note.txt
```

```
academy{}
```

**Finding:** Confirms the flag wrapper format.

---

### Step 10 — Construct the Flag

Commit message phrase: `g17_1n_7h3_d15k_041217d8`
Wrapper from note: `academy{}`

**Flag:** `academy{g17_1n_7h3_d15k_041217d8}`

---

## Complete Command Summary

```bash
# 1. Identify image and partitions
file disk.img
mmls disk.img

# 2. Attach as loop device (read-only, with partition scanning)
sudo losetup --find --show --read-only --partscan disk.img

# 3. Verify filesystems
lsblk -f

# 4. Mount partitions read-only
sudo mkdir -p /mnt/forensic_p1 /mnt/forensic_p3
sudo mount -o ro,noload /dev/loop0p1 /mnt/forensic_p1
sudo mount -o ro,noload /dev/loop0p3 /mnt/forensic_p3

# 5. Identify root filesystem and locate repo
ls /mnt/forensic_p3/home/ctf-player/Code/secrets/

# 6. Inspect Git history
git -C /mnt/forensic_p3/home/ctf-player/Code/secrets log --all --oneline --decorate

# 7. Cleanup
sudo umount /mnt/forensic_p1 /mnt/forensic_p3
sudo losetup -d /dev/loop0
```

---

## What I Learned

- **Disk images are not filesystems** — Always examine partition tables first (`file`, `mmls`, `fdisk -l`) before attempting to mount
- **Loop devices bridge files and block devices** — `losetup --partscan` makes partitions accessible as `/dev/loopXpY`
- **Forensic mounts require `ro,noload`** — Read-only prevents writes; `noload` prevents ext4 journal replay that would alter metadata
- **Root filesystem identification** — Look for standard Linux hierarchy (`/home`, `/etc`, `/var`, `/usr`) to distinguish from `/boot` or other partitions
- **Git history preserves all commits** — `.git` directory contains full history; `git log --all` reveals flags in commit messages even if working tree is clean
- **Hidden directories matter** — `ls -la` is essential to find `.git` directories

---

## Flag

```
academy{g17_1n_7h3_d15k_041217d8}
```
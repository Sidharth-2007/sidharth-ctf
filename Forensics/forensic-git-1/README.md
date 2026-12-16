# Forensic Git 1

| Field | Details |
|---|---|
| **Platform** | cylabs |
| **Category** | Forensics |
| **Difficulty** | Medium |
| **Tools** | fdisk, losetup, mount, git |
| **Flag** | `academy{g17_r3m3mb3r5_d4ddf904}` |

---

## Challenge Description

> The same disk image contains a Git repository where a file with the flag was added in an earlier commit and removed in the latest commit. Recover the flag from Git history.

**Artifact:** `disk.img` — same raw disk image with MBR partition table as Forensic Git 0.

---

## Approach

This challenge uses the same disk image structure but the Git repository has a different history: a file was added in an early commit and deleted in the latest commit (HEAD). The working tree contains only the `.git` directory — no project files. We must use `git show` to inspect the historical commit where the file existed, as `git checkout` fails on a read-only forensic mount.

---

## Step-by-Step Solution

### Step 1 — Examine Partition Table (Alternative Tool)

```bash
$ sudo fdisk -l ./disk.img
```

```
Disk ./disk.img: 1 GiB, 1073741824 bytes, 2097152 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x12345678

Device       Boot   Start     End Sectors  Size Id Type
./disk.img1  *       2048  616447  614400  300M 83 Linux
./disk.img2       616448 1140735  524288  256M 82 Linux swap
./disk.img3      1140736 2097151  956416  467M 83 Linux
```

**Finding:** Same partition layout as Forensic Git 0. `fdisk -l` works directly on the image file without requiring a loop device for partition table inspection.

---

### Step 2 — Attach Image and Verify Partitions

```bash
$ sudo losetup --find --show --read-only --partscan disk.img
/dev/loop0

$ lsblk -f
```

```
NAME        FSTYPE  LABEL  UUID  MOUNTPOINTS
loop0
├─loop0p1   ext4           ...
├─loop0p2   swap           ...
└─loop0p3   ext4           ...
sda
└─sda1      ext4           ...   /
```

**Finding:** Partitions detected. Note: `lsblk` only shows block devices recognized by the kernel — the image must be attached via `losetup` first.

---

### Step 3 — Mount Partitions Read-Only

```bash
$ sudo mkdir -p /mnt/forensic_p1 /mnt/forensic_p3
$ sudo mount -o ro,noload /dev/loop0p1 /mnt/forensic_p1
$ sudo mount -o ro,noload /dev/loop0p3 /mnt/forensic_p3
```

**Finding:** Standard forensic mount with `ro,noload` preserves evidence integrity.

---

### Step 4 — Identify Root Filesystem

```bash
$ ls /mnt/forensic_p3
```

```
bin  boot  dev  etc  home  lib  lost+found  media  mnt  opt  proc  root  run  sbin  srv  swap  sys  tmp  usr  var
```

**Finding:** p3 is the root filesystem containing `/home`.

---

### Step 5 — Locate Repository — Key Difference

```bash
$ ls -la /mnt/forensic_p3/home/ctf-player/Code/secrets/
```

```
total 12
drwxr-xr-x 3 root root 4096 ...
drwxr-xr-x 3 root root 4096 ...
drwxr-xr-x 8 root root 4096 ... .git
```

**Finding:** Unlike Forensic Git 0, **no working tree files exist** — only the `.git` directory. The project files were removed in the latest commit.

---

### Step 6 — Inspect Git History — The Pivot Point

```bash
$ git -C /mnt/forensic_p3/home/ctf-player/Code/secrets log --all --oneline --decorate --graph
```

```
* 852b30c (HEAD -> master) Remove flag
* 2a25cc4 Add flag
```

**Finding:** Two commits exist:
- `2a25cc4` (earlier): "Add flag" — file with flag was added
- `852b30c` (HEAD, latest): "Remove flag" — file was deleted

Current HEAD points to the commit where the flag file was removed.

---

### Step 7 — Failed Attempt: `git checkout` (Read-Only Mount Block)

```bash
$ git -C /mnt/forensic_p3/home/ctf-player/Code/secrets checkout 2a25cc4
```

```
fatal: Unable to create '/mnt/forensic_p3/home/ctf-player/Code/secrets/.git/index.lock': Read-only file system
```

**Finding:** `git checkout` modifies the working tree and Git index (`.git/index`), requiring write access. The read-only mount blocks the lock file creation. This is expected behavior on forensic mounts.

---

### Step 8 — Correct Approach: `git show` (Read-Only Inspection)

```bash
$ git -C /mnt/forensic_p3/home/ctf-player/Code/secrets show 2a25cc4
```

```
commit 2a25cc4...
Author: ...
Date:   ...

    Add flag

diff --git a/flag.txt b/flag.txt
new file mode 100644
index 0000000..<hash>
--- /dev/null
+++ b/flag.txt
@@ -0,0 +1 @@
+academy{g17_r3m3mb3r5_d4ddf904}
```

**Finding:** `git show` reads the commit object and displays the diff without modifying the working tree, index, or HEAD. It works perfectly on read-only mounts. The flag was in `flag.txt` added in commit `2a25cc4`.

---

### Step 9 — Alternative: Show Specific File at Commit

```bash
$ git -C /mnt/forensic_p3/home/ctf-player/Code/secrets show 2a25cc4:flag.txt
```

```
academy{g17_r3m3mb3r5_d4ddf904}
```

**Finding:** Directly outputs the file content from the historical commit without checkout.

---

## Complete Command Summary

```bash
# 1. Examine partition table
sudo fdisk -l disk.img

# 2. Attach as loop device (read-only, with partition scanning)
sudo losetup --find --show --read-only --partscan disk.img

# 3. Verify filesystems
lsblk -f

# 4. Mount partitions read-only
sudo mkdir -p /mnt/forensic_p1 /mnt/forensic_p3
sudo mount -o ro,noload /dev/loop0p1 /mnt/forensic_p1
sudo mount -o ro,noload /dev/loop0p3 /mnt/forensic_p3

# 5. Locate repository
ls -la /mnt/forensic_p3/home/ctf-player/Code/secrets/

# 6. Inspect Git history
git -C /mnt/forensic_p3/home/ctf-player/Code/secrets log --all --oneline --decorate --graph

# 7. Recover deleted file from historical commit (READ-ONLY)
git -C /mnt/forensic_p3/home/ctf-player/Code/secrets show 2a25cc4
# or
git -C /mnt/forensic_p3/home/ctf-player/Code/secrets show 2a25cc4:flag.txt

# 8. Cleanup
sudo umount /mnt/forensic_p1 /mnt/forensic_p3
sudo losetup -d /dev/loop0
```

---

## What I Learned

- **Git deletion is not data loss** — Commits are immutable snapshots; `git show <commit>` or `git show <commit>:<file>` recovers any historical content without modifying the repository
- **HEAD is just a pointer** — `HEAD -> master` at "Remove flag" doesn't mean earlier commits are inaccessible; they remain in the object database
- **`git show` > `git checkout` for forensics** — Read-only, no working tree changes, no index lock needed, works on mounted evidence
- **Read-only mounts block `git checkout`** — Lock file (`.git/index.lock`) creation fails; plan for read-only inspection using `git show`, `git cat-file`, `git log -p`
- **`fdisk -l` works on image files directly** — Unlike `lsblk` which requires kernel block devices, `fdisk` reads partition tables from raw files
- **Working tree absence is a clue** — Only `.git` directory present signals files were removed in recent history; check `git log` for deletion commits
- **Forensic copies for write operations** — If checkout is truly needed, create a forensic copy first: `dd if=/dev/loop0p3 of=copy.img` then mount the copy read-write

---

## Flag

```
academy{g17_r3m3mb3r5_d4ddf904}
```
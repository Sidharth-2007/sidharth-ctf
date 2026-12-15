# Forensics Git 1 — Complete Writeup

## Challenge Overview
**Flag:** `academy{g17_r3m3mb3r5_d4ddf904}`

Same disk image structure as Forensics Git 0, but the Git repository has a different history: a file was added in an early commit and **removed in the latest commit**. The flag exists only in the deleted file's content from the earlier commit.

---

## 1. Partition Table Analysis (Alternative Tool)

```bash
sudo fdisk -l ./disk.img
```

**Output:**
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

**Why `fdisk -l` this time?**
- Works directly on image file (no loop device needed for partition table)
- Shows bootable flag (`*`) on p1
- Same partition layout as Git 0 — confirms identical disk structure

---

## 2. First Mistake: `lsblk` Before Loop Device

```bash
lsblk -f
```

**Output (before losetup):**
```
NAME  FSTYPE  LABEL  UUID  MOUNTPOINTS
sda
└─sda1 ext4          ...   /
```

**Why it failed:**
- `lsblk` only shows **kernel-recognized block devices**
- `disk.img` is just a file until attached via `losetup`
- `fdisk` reads partition table from file directly; `lsblk` needs a block device

**Lesson:** Always attach with `losetup` before using `lsblk`.

---

## 3. Attach Image & Verify Partitions

```bash
sudo losetup --find --show --read-only --partscan disk.img
# Output: /dev/loop0

lsblk -f
```

**Output (after losetup):**
```
NAME        FSTYPE  LABEL  UUID  MOUNTPOINTS
loop0
├─loop0p1   ext4           ...
├─loop0p2   swap           ...
└─loop0p3   ext4           ...
sda
└─sda1      ext4           ...   /
```

Now all three partitions are visible to the kernel.

---

## 4. Mount Partitions (Same as Git 0)

```bash
sudo mkdir -p /mnt/forensic_p1 /mnt/forensic_p3

sudo mount -o ro,noload /dev/loop0p1 /mnt/forensic_p1
sudo mount -o ro,noload /dev/loop0p3 /mnt/forensic_p3
```

---

## 5. Identify Root Filesystem

```bash
ls /mnt/forensic_p1
ls /mnt/forensic_p3
```

**p1 (boot):**
```
boot  config-6.6.116-0-lts  extlinux.conf  initramfs-lts  ldlinux.sys  vmlinuz-lts  System.map-6.6.116-0-lts
```

**p3 (root):**
```
bin  boot  dev  etc  home  lib  lost+found  media  mnt  opt  proc  root  run  sbin  srv  swap  sys  tmp  usr  var
```

p3 is the root filesystem (contains `/home`).

---

## 6. Locate Repository — Critical Difference

```bash
ls -la /mnt/forensic_p3/home/ctf-player/Code/secrets/
```

**Output:**
```
total 12
drwxr-xr-x 3 root root 4096 ...
drwxr-xr-x 3 root root 4096 ...
drwxr-xr-x 8 root root 4096 ... .git
```

**Key observation:** **No working tree files** — only `.git` directory exists.

This is intentional: the challenge removed all project files in the latest commit, leaving only Git history.

---

## 7. Inspect Git History — The Pivot Point

```bash
git -C /mnt/forensic_p3/home/ctf-player/Code/secrets log --all --oneline --decorate --graph
```

**Output:**
```
* 852b30c (HEAD -> master) Remove flag
* 2a25cc4 Add flag
```

**Commit analysis:**

| Commit | Message | Significance |
|--------|---------|--------------|
| `2a25cc4` | Add flag | **Earlier commit** — file with flag was added |
| `852b30c` | Remove flag | **Latest commit (HEAD)** — file was deleted |

**HEAD explained:**
- `HEAD` = pointer to current commit (where working tree reflects)
- `(HEAD -> master)` means `master` branch points to `852b30c`
- Current working tree = state **after** "Remove flag" commit

---

## 8. Failed Attempt: `git checkout`

```bash
git -C /mnt/forensic_p3/home/ctf-player/Code/secrets checkout 2a25cc4
```

**Error:**
```
fatal: Unable to create '/mnt/forensic_p3/home/ctf-player/Code/secrets/.git/index.lock': Read-only file system
```

**Why it failed:**
- We mounted with `-o ro,noload` (read-only)
- `git checkout` modifies:
  1. Working tree files (creates/deletes files)
  2. Git index (`.git/index`)
  3. Creates lock file (`.git/index.lock`) to prevent concurrent index modifications
- Read-only filesystem rejects **all** writes

**What is `.git/index.lock`?**
- Temporary lock file created before modifying Git's staging area
- Prevents two Git processes from corrupting the index simultaneously
- Normally deleted after operation completes
- Here, creation failed before file could exist

---

## 9. Mistake: Treating File Path as Command

```bash
.git/index.lock
# zsh: no such file or directory: .git/index.lock
```

**Why this happened:**
- Entered a file path as if it were an executable command
- Shell tried to execute `.git/index.lock` as a program
- Correct way to inspect a file: `ls -l .git/index.lock` or `cat .git/index.lock`

```bash
ls -l .git/index.lock
# ls: cannot access '.git/index.lock': No such file or directory
```

Confirmed: lock file never created because write failed immediately.

---

## 10. Correct Approach: `git show` (Non-Destructive)

```bash
git -C /mnt/forensic_p3/home/ctf-player/Code/secrets show 2a25cc4
```

**Output:**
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

**Why `git show` works on read-only mount:**
- **Does not modify** working tree, index, or HEAD
- Only **reads** commit object and displays diff
- No lock file needed — pure read operation

**Alternative commands that also work:**
```bash
# Show specific file at that commit
git -C /mnt/... show 2a25cc4:flag.txt

# Show commit with full diff
git -C /mnt/... show 2a25cc4 --stat
```

---

## 11. Flag Retrieved

**Flag:** `academy{g17_r3m3mb3r5_d4ddf904}`

Found in the diff of commit `2a25cc4` ("Add flag") — the file `flag.txt` was added there and removed in `852b30c` ("Remove flag").

---

## 12. Why Not Mount Read-Write?

**Question:** Could we have used `mount -o rw` and then `git checkout`?

**Answer:** Technically yes, but **violates forensic principles**:

| Risk of Read-Write Mount | Impact |
|-------------------------|--------|
| Access timestamps updated (`atime`) | Alters evidence metadata |
| ext4 journal replay | Can modify filesystem state |
| Git index modification | Changes repository metadata |
| Accidental file changes | Irreversible evidence alteration |

**Forensic best practice:**
1. Always mount `ro,noload` initially
2. If modification needed → **create a forensic copy** first:
   ```bash
   dd if=/dev/loop0p3 of=/tmp/forensic_copy.img bs=4M
   # Then mount the copy read-write for experiments
   ```
3. Original evidence remains pristine

---

## 13. Cleanup

```bash
sudo umount /mnt/forensic_p1
sudo umount /mnt/forensic_p3
sudo losetup -d /dev/loop0
```

---

## Key Lessons Learned

| Lesson | Explanation |
|--------|-------------|
| **Git deletion ≠ data loss** | Commits are immutable snapshots; `git show <commit>` recovers any historical file |
| **HEAD is just a pointer** | `HEAD -> master` at "Remove flag" doesn't mean earlier commits are gone |
| **`git show` > `git checkout` for forensics** | Read-only, no working tree changes, works on mounted evidence |
| **Read-only mounts block `git checkout`** | Lock file creation fails — plan for read-only inspection |
| **`fdisk -l` works on files; `lsblk` needs block devices** | Different tools for different stages of investigation |

---

## Command Reference — Forensics Git 1 Specific

```bash
# Partition analysis (alternative to mmls)
sudo fdisk -l disk.img

# Git history with graph
git -C /path/to/repo log --all --oneline --decorate --graph

# INSPECT historical commit (READ-ONLY, works on ro mount)
git -C /path/to/repo show <commit-hash>
git -C /path/to/repo show <commit-hash>:<filename>

# Find deleted files in history
git -C /path/to/repo log --diff-filter=D --summary

# What NOT to do on read-only mount:
# git checkout <commit>  # FAILS - needs write access
# git reset --hard       # FAILS - needs write access
```

---

## Comparison: Git 0 vs Git 1

| Aspect | Forensics Git 0 | Forensics Git 1 |
|--------|-----------------|-----------------|
| Flag location | Commit message | Deleted file content in earlier commit |
| Working tree | Had files + `.git` | Only `.git` (files removed) |
| Key command | `git log` | `git show <old-commit>` |
| `git checkout` needed? | No | Tempting but fails on ro mount |
| Core lesson | Check all commits | Deleted ≠ gone in Git history |

---

## Complete Forensic Workflow (Both Challenges)

```
1. file disk.img              → Identify image type
2. fdisk -l / mmls disk.img   → Partition layout
3. losetup --partscan disk.img → Attach as block device
4. lsblk -f                   → Verify filesystems
5. mount -o ro,noload ...     → Mount evidence read-only
6. ls /mnt/.../home/...       → Locate target repository
7. git log --all --oneline    → Survey history
8. git show <commit>          → Inspect historical state (read-only)
9. umount + losetup -d        → Clean up
```
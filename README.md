# LFS 13.1 (x86_64) Build Guide: from the pipeline to a running system, and on to BLFS

This guide covers running the GitHub Actions pipeline that builds **Linux From Scratch 13.1-systemd for
x86_64**, getting the result running on **your own machine**, and then continuing with **BLFS**
(Beyond Linux From Scratch) to turn the minimal system into something usable.

> [!NOTE]
> Anything marked **(untested)** is a reasonable, standard command that has **not** been run against this
> project's image yet. Everything else is what the scripts in this repository actually do.

**On this page**

- [Part 1: Running the pipeline](#part-1-running-the-pipeline)
- [Part 2: The ownership bug and how it is handled](#part-2-the-ownership-bug-and-how-it-is-handled)
- [Part 3: Making it work on your system](#part-3-making-it-work-on-your-system)
- [Part 4: First boot checklist](#part-4-first-boot-checklist)
- [Part 5: Proceeding with BLFS](#part-5-proceeding-with-blfs)
- [Part 6: Troubleshooting](#part-6-troubleshooting)

---

## Part 1: Running the pipeline

The build is split into **7 stage workflows plus a `boot` workflow**, so no single job hits the 6-hour
runner limit.

### One-time setup

1. **Fork** the repository and keep it **public** (public repositories get free runner minutes).
2. **Settings → Actions → General → Workflow permissions →** *Read and write permissions*. The
   workflows publish releases, so they need this.
3. Make sure `.github/workflows/boot.yml` exists on your **default branch** as well as on `LFS-13.1`.
   GitHub only lists a `workflow_dispatch` workflow in the Actions sidebar if its file is on the default branch.

### Run order

| # | Workflow | Reads | Publishes |
|:-:|---|---|---|
| 1 | `stage1` | (nothing) | `v131-stage1` |
| 2 | `stage2` | `v131-stage1` | `v131-stage2` |
| 3 | `stage3` | `v131-stage2` | `v131-stage3` |
| 4 | `stage4` | `v131-stage3` | `v131-stage4` |
| 5 | `stage5` | `v131-stage4` | `v131-stage5` |
| 6 | `stage6` | `v131-stage5` | `v131-stage6` |
| 7 | `stage7` | `v131-stage6` | `v131-stage7` |
| ★ | `boot` | `v131-stage7` | `v131-boot` (disk image + kernel) |

> [!IMPORTANT]
> For **every** run, open **Actions → (workflow) → Run workflow** and set **Use workflow from** to
> `LFS-13.1`. That dropdown decides which branch's workflow file *and* scripts are used. It defaults to
> `main`.

### How the restore and pack loop works

1. Each job starts by downloading the `.tar.zst` published by the previous stage.
2. It extracts it into `/mnt/lfs`, builds its slice of the LFS book, and packs `/mnt/lfs` again.
3. The result is published as a release. If a stage fails, fix one script and **rerun only that stage**.

> [!TIP]
> Release tags are namespaced `v131-*` on purpose. Releases belong to the whole repository, not to a
> branch, so reusing plain `stageN` tags would overwrite the builds of other branches.

---

## Part 2: The ownership bug and how it is handled

**The problem.** The restore step of the stage workflows runs:

```bash
sudo chown -R $(id -u):$(id -g) $LFS
```

On Linux, `chown` clears the `setuid`/`setgid` bits of executables, and this recursive version also gives
the **whole tree to the runner user** instead of `root`. The damage accumulates stage after stage, so
`su`, `passwd` and friends lose their setuid bit, and many files end up owned by a user that does not exist
in the finished system.

**The fix for the workflows.** In every `stageN.yml` restore step (stages 2 to 7), change:

```yaml
sudo chown -R $(id -u):$(id -g) $LFS
```

to:

```yaml
sudo chown $(id -u):$(id -g) $LFS $LFS/sources
```

Only `$LFS` and `$LFS/sources` need to be writable by the runner. The chroot scripts run as root and take
care of the rest without destroying permissions.

**What already protects you.** The `boot` workflow's image script repairs ownership itself: anything with a
uid or gid of 1000 or above goes back to `root`, and the setuid bit is restored on `su`, `passwd`, `newgrp`,
`gpasswd`, `chfn`, `chsh`, `expiry`, `chage`, `mount` and `umount`. **If you boot the disk image, you do not
need to do anything here.**

### Repairing a raw `stage7.tar.zst`

You only need this if you want to use the **stage 7 tarball directly** (chroot, nspawn, proot) instead of
the disk image:

```bash
mkdir lfsroot
sudo tar --numeric-owner --zstd -xpf stage7.tar.zst -C lfsroot
sudo bash scripts/fix-perms.sh lfsroot
```

To repack the repaired tree:

```bash
sudo tar --numeric-owner -C lfsroot -I 'zstd -T0 -12' -cpf stage7-fixed.tar.zst .
```

> [!NOTE]
> `fix-perms.sh` hardcodes the list of setuid programs from Shadow and util-linux. If you add a package that
> needs setuid later (for example `sudo`), add it to the script.

---

## Part 3: Making it work on your system

Pick **one** of the three ways below. Method A gives you a real, booted system. Methods B and C give you a
shell inside the filesystem.

| | Method | You get | Needs root on the host | Needs a kernel from this project |
|---|---|---|:-:|:-:|
| **A** | Boot the disk image in QEMU | a real boot: GRUB, kernel, systemd | no (KVM access helps) | yes (it is in the image) |
| **B** | `systemd-nspawn` into `stage7` | a container sharing your host's kernel | yes | no |
| **C** | `proot` into `stage7` | a rootless shell | no | no |

### Method A: boot the disk image in QEMU

**1. Install QEMU and zstd**

```bash
# Arch Linux
sudo pacman -S qemu-system-x86 zstd

# Debian / Ubuntu
sudo apt install qemu-system-x86 zstd

# Fedora
sudo dnf install qemu-system-x86 zstd
```

**2. Download the image** from the `v131-boot` release:

```bash
gh release download v131-boot -R <your-github-user>/Groot -p 'lfs-13.1-x86_64.img.zst'
# or download it from the Releases page in a browser
zstd -d lfs-13.1-x86_64.img.zst
```

**3. Keep a pristine copy.** Work on a throwaway overlay so you can always start over (untested):

```bash
qemu-img create -f qcow2 -b lfs-13.1-x86_64.img -F raw lfs-work.qcow2
```

**4. Boot it**

```bash
qemu-system-x86_64 -enable-kvm -m 2G -smp 2 \
  -drive file=lfs-work.qcow2,format=qcow2,if=virtio \
  -nic user,model=virtio-net-pci
```

Boot the raw image directly instead by using `file=lfs-13.1-x86_64.img,format=raw,if=virtio`.
Add `-nographic` to run in your terminal (the kernel is configured with a serial console).

| Flag | Why |
|---|---|
| `-enable-kvm` | hardware acceleration. If `/dev/kvm` is missing or not permitted, remove it (much slower) |
| `-m 2G -smp 2` | 2 GiB of RAM and 2 CPUs; raise them for compiling |
| `if=virtio` | the kernel has the virtio disk driver built in |
| `-nic user,model=virtio-net-pci` | NAT networking; the guest sees the host at `10.0.2.2` |

> [!TIP]
> If `-enable-kvm` fails with a permission error, add yourself to the `kvm` group, then log out and in:
> `sudo usermod -aG kvm $USER`.

**5. Log in** as `root` with password **`lfs`**, then run `passwd` straight away.

**Other hypervisors (untested).** Convert the image and import it:

```bash
qemu-img convert -f raw -O vdi lfs-13.1-x86_64.img lfs.vdi      # VirtualBox
qemu-img convert -f raw -O vmdk lfs-13.1-x86_64.img lfs.vmdk    # VMware
```

Choose **BIOS / legacy** firmware, not UEFI: the image has no EFI bootloader.

> [!WARNING]
> **Do not write this image to a real disk expecting it to boot.** The kernel is built for QEMU guests (virtio
> drivers), has no drivers picked for real GPUs or Wi-Fi, and the image is BIOS-only. Use a VM.

### Method B: `systemd-nspawn` (untested on this branch)

Runs the filesystem as a container on your host's kernel, so it needs no kernel of its own. Repair the
tarball first ([Part 2](#repairing-a-raw-stage7tarzst)):

```bash
sudo systemd-nspawn -D lfsroot /bin/bash --login      # a shell
sudo systemd-nspawn -bD lfsroot                       # boot systemd inside the container
```

### Method C: `proot` (untested on this branch)

A rootless shell. There is no real init system and setuid programs do not work, but it needs no root:

```bash
mkdir lfsroot
proot --link2symlink -0 tar --numeric-owner --zstd -xpf stage7.tar.zst -C lfsroot
proot -0 -r lfsroot -w /root \
  /usr/bin/env -i HOME=/root TERM=$TERM PATH=/usr/bin:/usr/sbin /bin/bash --login
```

---

## Part 4: First boot checklist

Once you can log in, run through this:

```bash
passwd                     # 1. replace the public test password
uname -r                   # 2. expect 7.1.8
ps -p 1 -o comm=           # 3. expect: systemd
ip a                       # 4. an en* interface should have an IPv4 address (DHCP)
ping -c1 10.0.2.2          # 5. reaches the host, if you used -nic user
```

Then the basics:

```bash
# a normal user (LFS ships no sudo)
useradd -m -s /bin/bash me && passwd me

# hostname and timezone
echo mybox > /etc/hostname
ln -sfv /usr/share/zoneinfo/<Region>/<City> /etc/localtime
```

> [!NOTE]
> With no network, boot may pause on `systemd-networkd-wait-online`. Silence it with
> `systemctl disable systemd-networkd-wait-online`.

---

## Part 5: Proceeding with BLFS

**BLFS** is the companion book that adds everything LFS leaves out. A few honest facts first:

| Fact | Consequence |
|---|---|
| LFS ships **no `wget`, `curl`, `git`, `ssh` or `sudo`** | you have to get your first sources in another way |
| There are **no CA certificates** yet | HTTPS downloads fail until you install some |
| There is **no package manager** | consider the book's package-management section *before* you install lots of software |
| **OpenSSL is a new major version (4.0.1)** | some BLFS packages may not support it yet: read each page and check for notes or patches |

> [!IMPORTANT]
> Use the **BLFS book that matches LFS 13.1 (systemd edition)** from <https://www.linuxfromscratch.org/blfs/>.
> Do not mix book versions: package versions and instructions are tied to the LFS release.

### 5.1 Protect your base system

Never install BLFS straight into the only copy of your image:

```bash
# Option 1: keep the overlay (qcow2) from Part 3, and delete it to start over
rm lfs-work.qcow2

# Option 2: take named snapshots of a qcow2 file
qemu-img snapshot -c before-blfs lfs-work.qcow2
qemu-img snapshot -a before-blfs lfs-work.qcow2   # roll back (VM must be off)
```

### 5.2 Give it more disk space (untested)

The image is 8 GiB and BLFS fills that quickly. With the VM **shut down**, grow the file:

```bash
qemu-img resize lfs-work.qcow2 +8G
```

Boot, then grow the partition and the filesystem from inside the guest:

```bash
echo ", +" | sfdisk -N 1 /dev/vda     # grow partition 1 to the end of the disk
partx -u /dev/vda                     # or just reboot, so the kernel re-reads the table
resize2fs /dev/vda1                   # works while mounted
df -h /
```

### 5.3 Getting source tarballs into the VM

Pick one. Read the BLFS page for each package to see which files and checksums you need.

**Method 1: a second disk with your tarballs (offline, simplest)**

```bash
# on the host
truncate -s 4G blfs-src.img && mkfs.ext4 -L blfssrc blfs-src.img
sudo mount -o loop blfs-src.img /mnt && sudo cp *.tar.* /mnt/ && sudo umount /mnt

# add to the qemu command:  -drive file=blfs-src.img,format=raw,if=virtio
# in the guest:
mkdir -p /sources && mount /dev/vdb /sources
```

**Method 2: serve a folder from the host over HTTP**

```bash
# on the host, in the folder with your tarballs
python3 -m http.server 8000
```

```bash
# in the guest (the host is 10.0.2.2); Python is already installed
python3 -c 'import urllib.request,sys; urllib.request.urlretrieve(sys.argv[1], sys.argv[2])' \
  http://10.0.2.2:8000/package-1.2.3.tar.xz package-1.2.3.tar.xz
```

> [!NOTE]
> Plain **HTTP from the host works immediately**. Downloading from the internet over **HTTPS** only works
> after the CA certificates from section 5.5 are installed.

### 5.4 Build packages the LFS way

Every BLFS package follows the same pattern you have already seen in the LFS scripts:

```bash
cd /sources
tar -xf package-1.2.3.tar.xz && cd package-1.2.3
# ...the commands from the BLFS page: configure, make, make install...
cd .. && rm -rf package-1.2.3
```

Use the **`/usr` prefix** like LFS does, check the page's **dependencies** (required, recommended, optional)
before you start, and run the test suite when the page offers one.

### 5.5 A sensible first set of packages

A typical order. Always check each package's dependencies on its BLFS page, because they change:

| Step | Goal | Typical packages (see the BLFS book) |
|:-:|---|---|
| 1 | **HTTPS works** (CA certificates) | libtasn1, p11-kit, make-ca |
| 2 | **Download from inside the VM** | wget or curl |
| 3 | **Source control** (optional) | git |
| 4 | **Remote access / admin** | OpenSSH, sudo |
| 5 | **Whatever you actually want** | editors, a text browser, networking tools, Xorg, a desktop... |

Do **step 1 first**: with CA certificates in place, the guest can download straight from the internet and
you can drop the second-disk workflow.

### 5.6 Kernel options for BLFS

Some BLFS packages need kernel features this image does not enable. Each package page lists them, and the
book has an **Index of Kernel Settings**. To change the kernel from inside the VM:

```bash
# the image keeps the config, but not the source tree, so unpack the tarball again
tar -xf linux-7.1.8.tar.xz && cd linux-7.1.8
make mrproper
cp /boot/config-7.1.8 .config
make menuconfig
make
make modules_install
cp -iv arch/x86/boot/bzImage /boot/vmlinuz-7.1.8-lfs-13.1-systemd-2
cp -iv System.map /boot/System.map-7.1.8-2
cp -iv .config /boot/config-7.1.8-2
```

Then add a **second** entry to `/boot/grub/grub.cfg` that points at the new kernel, and keep the old entry
as a fallback. `grub-install` does not need to be run again. The file looks like this:

```text
menuentry "LFS 13.1 (systemd)" {
  set root=(hd0,msdos1)
  linux /boot/vmlinuz-7.1.8-lfs-13.1-systemd root=PARTUUID=4c465331-01 ro console=tty0 console=ttyS0,115200
}
```

> [!TIP]
> Copy the existing `menuentry`, change the title and the kernel file name, and leave `root=` as it is.

### 5.7 Doing BLFS in the cloud (optional)

You can extend the pipeline with a BLFS stage exactly like the LFS stages: restore a tarball, build packages in
the chroot, pack, publish. Add a function per package to a new chroot script and list it in the loop:

```bash
pkg_example() {
  cd "$S"; tar -xf example-*.tar.*; cd example-*/
  ./configure --prefix=/usr     # use the exact commands from the BLFS page
  make
  make install
  cd "$S"; rm -rf example-*/
}

export -f pkg_example
for p in example; do run_pkg "$p" || FAILED_PKGS="$FAILED_PKGS $p"; done
```

Give the new workflow its own release tag (for example `v131-blfs1`) and have it **download `v131-boot`'s
rootfs or `v131-stage7`**, so it never touches the earlier releases.

---

## Part 6: Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `boot` is missing from the Actions sidebar | the file is only on the `LFS-13.1` branch | add the same `boot.yml` to the default branch, run it with *Use workflow from* = `LFS-13.1` |
| A stage fails at the restore step | the previous release does not exist yet, or the tag is wrong | run stages in order and check the `v131-` tag names |
| The release step fails on the image | assets are capped at **2 GiB** | download the `boot-image` workflow artifact instead |
| QEMU: `Could not access KVM kernel module` | no KVM access | add yourself to `kvm`, or drop `-enable-kvm` |
| Black screen, nothing happens | window console not showing | add `-nographic`, the kernel prints to the serial console |
| Kernel panic: cannot mount root | the disk is not on the bus the kernel expects | use `if=virtio` exactly as above |
| `login incorrect` | wrong password | it is `lfs` for `root` on a fresh image |
| No network | DHCP not answered | `networkctl`, `systemctl status systemd-networkd`; use `-nic user,model=virtio-net-pci` |
| Long wait during boot | `systemd-networkd-wait-online` with no network | `systemctl disable systemd-networkd-wait-online` |
| `su` or `passwd` fail for normal users | setuid lost to the recursive `chown` | use the disk image, or run `scripts/fix-perms.sh` on the tarball |
| HTTPS downloads fail inside the VM | no CA certificates yet | install them first (section 5.5) or use the host HTTP server |
| A BLFS package fails to build against OpenSSL | OpenSSL 4.0 is a new major version | read the package page for notes or patches, check the BLFS errata |

---

## Where to go next

- **LFS book:** <https://www.linuxfromscratch.org/lfs/>
- **BLFS book:** <https://www.linuxfromscratch.org/blfs/>
- The `README.md` in this repository for the overview, the stage table and the roadmap.

# NixOS ZFS Root Installation (Single Disk, Repeatable on NVMe)

This document describes a reproducible way to install **NixOS with ZFS on root**.  
We install on a spare SATA SSD first (`/dev/disk/by-id/ata-...`), and the same procedure works for NVMe later (`/dev/disk/by-id/nvme-...`).  

⚠️ All data on the target disk will be **destroyed**.

---

## 0. Prepare the installer

On your workstation:

```bash
sha256sum -c ./nixos-*.sha256
dd if=nixos-*.iso of=/dev/sdX bs=1M status=progress
```

Boot the target system from this USB.

---

## 1. Live system setup

Connect to the network, then:

```bash
passwd           # set root password
systemctl restart sshd
```

From another machine:

```bash
ssh root@<ip>
```

---

## 2. Identify the target disk

List disks:

```bash
ls -l /dev/disk/by-id/
```

Pick the correct one.

- Example SATA SSD:
  ```bash
  DISK='/dev/disk/by-id/ata-SPARE_SSD_SERIAL'
  ```
- Example NVMe (later):
  ```bash
  DISK='/dev/disk/by-id/nvme-MAIN_NVME_SERIAL'
  ```

> ✅ Always use `/dev/disk/by-id/...` — names are stable across reboots.  
> Partitions will appear as `${DISK}-part1`, `${DISK}-part2`, etc.

---

## 3. Variables

```bash
MNT=$(mktemp -d)
SWAPSIZE=4     # GiB of swap
RESERVE=1      # GiB reserved at end of disk
```

---

## 4. Wipe the disk

```bash
sgdisk --zap-all "$DISK"
wipefs -a "$DISK"
blkdiscard -f "$DISK" || true   # works only on SSD/NVMe
```

---

## 5. Partition the disk

Layout:
- **512 MiB** EFI System Partition
- **ZFS root** (most of the disk)
- **Swap** partition
- **1 GiB** reserved free space at the end

```bash
swap_gib=$SWAPSIZE
reserve_gib=$RESERVE

sgdisk -Z "$DISK"
sgdisk -a1 -n1:1MiB:+512MiB  -t1:EF00 -c1:"EFI"   "$DISK"
sgdisk    -n2:0:-$((swap_gib+reserve_gib))GiB -t2:BF01 -c2:"rpool" "$DISK"
sgdisk    -n3:0:-${reserve_gib}GiB            -t3:8200 -c3:"swap"  "$DISK"
partprobe "$DISK"
udevadm settle
```

Check:

```bash
lsblk "$DISK"
```

You should see `part1` (EFI), `part2` (rpool), `part3` (swap).

---

## 6. Setup temporary encrypted swap

```bash
cryptsetup open --type plain   --cipher aes-xts-plain64 --key-size 256   --key-file /dev/urandom   "${DISK}-part3" swap0

mkswap -L swap /dev/mapper/swap0
swapon /dev/mapper/swap0
```

This gives you encrypted swap during the install (useful if RAM is small).

---

## 7. Create the ZFS pool

For **single disk** (your SATA SSD now):

```bash
zpool create   -o ashift=12   -o autotrim=on   -R "$MNT"   -O acltype=posixacl   -O canmount=off   -O dnodesize=auto   -O normalization=formD   -O relatime=on   -O xattr=sa   -O mountpoint=none   rpool   "${DISK}-part2"
```

For **mirror later** (two disks):

```bash
zpool create   -o ashift=12 -o autotrim=on -R "$MNT"   -O acltype=posixacl -O canmount=off -O dnodesize=auto   -O normalization=formD -O relatime=on -O xattr=sa -O mountpoint=none   rpool   mirror   "${DISK1}-part2" "${DISK2}-part2"
```

---

## 8. Create datasets

```bash
zfs create -o canmount=noauto -o mountpoint=legacy rpool/root
zfs create -o mountpoint=legacy rpool/home

mount -o X-mount.mkdir -t zfs rpool/root "$MNT"
mount -o X-mount.mkdir -t zfs rpool/home "$MNT/home"
```

---

## 9. Format and mount EFI

```bash
mkfs.vfat -n EFI "${DISK}-part1"

mount -t vfat -o fmask=0077,dmask=0077,iocharset=iso8859-1,X-mount.mkdir   "${DISK}-part1" "$MNT/boot"
```

---

## 10. Generate configuration

```bash
nixos-generate-config --root "$MNT"
```

Edit `$MNT/etc/nixos/configuration.nix`:

- Set a unique hostId (needed by ZFS):
  ```nix
  networking.hostId = "abcd1234"; # use first 8 chars of `head -c 8 /etc/machine-id`
  ```

- Enable swap with ephemeral encryption:
  ```nix
  swapDevices = [
    {
      device = "/dev/disk/by-partuuid/<UUID-of-part3>";
      randomEncryption.enable = true;
    }
  ];
  ```

Get the UUID with:
```bash
blkid "${DISK}-part3"
```

---

## 11. Install

```bash
nixos-install --root "$MNT"
```

Set the root password when prompted.

---

## 12. Cleanup

```bash
cd /
umount -Rl "$MNT"
zpool export -a
reboot
```

---

## 13. After reboot

- Configure networking and desktop as needed.  
- If installing again to NVMe later, repeat **steps 2–12** with your NVMe disk ID.  
- For mirrored /boot across disks, use `efibootmgr` and a sync service.  

---

## Notes

- **Always** use `/dev/disk/by-id/...` for stability.  
- ESP size = 512 MiB is sufficient.  
- Use `/dev/urandom` for swap encryption (not `/dev/random`).  
- Keep at least 1 GiB free at end of disk.  
- For multi-disk ZFS: adjust `zpool create` (mirror, raidz, etc).  

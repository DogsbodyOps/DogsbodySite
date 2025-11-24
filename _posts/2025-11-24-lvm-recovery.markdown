---
layout: post
title:  "LVM Recovery"
date:   2025-11-24 22:11:02 +0000
categories: jekyll update
---

## LVM Recovery Summary: Reinstating a Deleted PV Without Data Loss

### Issue

The physical volume (PV) on `/dev/sdg` — part of the LVM volume group `whmalcolm` — was accidentally deleted. This rendered the volume group unusable, with `vgcfgrestore` failing due to a missing PV UUID (`7fFng1-HxJQ-aLLz-LPUM-0ON1-38Kj-aJed3I`). However, the underlying data on the disk was intact.

<div id="bkmrk-">---

</div>### ⚖️ Solution Overview

We safely restored the PV header and recovered the volume group and logical volumes (LVs) **without data loss**.

<div id="bkmrk--1">---

</div>### 📋 Steps Taken

1. **Identify the Missing PV UUID:**
    
    
    - Error logs from `vgcfgrestore` pointed to the missing UUID `7fFng1-HxJQ-aLLz-LPUM-0ON1-38Kj-aJed3I`.
2. **Free the Device ``:**
    
    
    - The system reported `/dev/sdg` as "busy" or "mounted."
    - Investigation showed that `fstab` had auto-mount entries pointing to LVs on `/dev/sdg`.
    - **Action:** Temporarily commented out relevant mount entries in `/etc/fstab` and **rebooted** the system to release `/dev/sdg`.
3. **Verify Device Identity:**
    
    
    - Used `lsblk`, `blkid`, and `lsof` to confirm `/dev/sdg` matched the original PV's characteristics and was no longer in use.
4. **Safely Recreate the PV Header (without destroying data):**
    
    ```
    sudo pvcreate --uuid 7fFng1-HxJQ-aLLz-LPUM-0ON1-38Kj-aJed3I --norestorefile /dev/sdg
    ```
    
    
    - This restored the LVM header using the original UUID **without writing over data**.
5. **Restore Volume Group Metadata:**
    
    ```
    sudo vgcfgrestore whmalcolm
    ```
    
    
    - This pulled VG + LV metadata from `/etc/lvm/archive/whmalcolm_*.vg`.
6. **Reactivate the Volume Group:**
    
    ```
    sudo vgchange -ay whmalcolm
    ```
7. **Check and Mount Logical Volumes:**
    
    
    - Verified that LVs (`cpadata`, `cpalogs`, `cpamisc`) were active with `lvs`.
    - Optionally ran `xfs_repair -n` to check the XFS filesystems.
    - Reinstated mount entries in `/etc/fstab` and used `mount -a` or manual mounts as needed.

<div id="bkmrk--2">---

</div>### Outcome

- Volume group `whmalcolm` was fully restored.
- Logical volumes and XFS filesystems were recovered **without data loss**.
- All affected data volumes were mounted successfully and functioned normally.

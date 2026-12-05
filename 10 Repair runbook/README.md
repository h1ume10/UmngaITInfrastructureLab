# 10 Repair runbook: first checks for "no network", "Windows is broken" and "the disk is full"

Status: complete (5 December 2026)
Deliverable: [Umnga Windows 11 Repair Runbook](Repair%20runbook.md)
Builds on: [09 Helpdesk toolkit](../09%20Helpdesk%20toolkit), [08 Windows 11 client](../08%20Windows%2011%20client), [03 Core services](../03%20Core%20services)

## Scenario

Three tickets fill most of a helpdesk's week: "I have no network", "Windows is broken" and "my disk is full". Project 09 showed where the tools are and what a healthy PC looks like. This project goes one step further and uses the tools that change things: flushing the DNS cache, releasing and renewing an address, scanning Windows for damage, and adding, formatting and reading a disk. I used UMNGA-PC1 as the reference PC again. Nothing on it was broken on purpose, so the scans come back clean and a repair was never needed. Each command in the runbook is marked Proved (I ran it on UMNGA-PC1 and have a picture) or Listed (named, not run).

## Objectives

1. Flush the DNS cache, and show that an entry disappears and comes back.
2. Release and renew a DHCP lease, and see what the PC looks like with no lease.
3. Scan the Windows component store with DISM and the system files with SFC, without repairing anything.
4. Read the disk layout in Disk Management and in PowerShell.
5. Add a second virtual disk, initialise it and put an NTFS volume on it.
6. Format the same volume as exFAT, and compare the two file systems.
7. Read Storage Sense and the Temporary files list without deleting anything.
8. Describe ReFS and the DISM repair option, and mark them Listed.
9. Write the results up as one page the helpdesk can use.

## State at the end of the project

1. UMNGA-PC1 was restored to its snapshot Stage 9 verified, and I took the snapshot Stage 10 start at 5:29 PM. The chain is Stage 8 start, Stage 8 joined, Stage 8 verified, Stage 9 start, Stage 9 verified and Stage 10 start. The Stage 10 verified snapshot is taken after the write up.
2. I changed these things on the PC. The DNS cache was flushed and refilled. The DHCP lease was released and renewed, and the PC got the same address back. A second virtual disk, UMNGA-PC1_data.vdi (2 GB), was attached to the SATA controller, initialised as GPT, given one volume E:, formatted as NTFS (label Data_NTFS) and then formatted again as exFAT (label Data_exFAT). E: now holds one file, hello_exfat.txt (18 bytes). I did not change C:, a service, a driver, a policy or Storage Sense.
3. The PC is still on 192.168.20.101 by DHCP, with DNS 192.168.20.10, the DNS suffix umnga.local and no gateway.
4. Disk Management shows that C: is NTFS (BitLocker Encrypted). I had never checked this before. I left it alone, and it is a task for Stage 11.
5. The Windows Security warning from project 09 is still unread.
6. The scans found no damage, so no repair was run. The runbook marks the repair commands Listed.
7. The evidence folder holds 25 screenshots. Two phone photos of the format window are not in it, because a photo of a screen is not valid evidence.

![The snapshot list for UMNGA-PC1 at the start of the project](evidence/10_step01_snapshot_pc1.png)

## Design decisions

1. I restored Stage 9 verified first and took Stage 10 start. The starting point of a project is a known state, and the snapshot lets me return to it. UMNGA-DC1 and UMNGA-SVR1 were already running at Stage 9 verified.
2. I ran every command in an Administrator window as labadmin. Project 09 taught me that only the title bar ("Administrator:") and the shield show elevation, so I looked at the title bar before each command. I did not run the commands in an ordinary window, so I cannot say which of them refuse to run there.
3. For image repair I scanned and did not repair. CheckHealth, ScanHealth and SFC change nothing. DISM RestoreHealth needs a source for good files, which is Windows Update or an install image, and UmngaNet has no internet. I also did not damage a system file on purpose. RestoreHealth is Listed.
4. I released and renewed the lease at the VM console. Releasing an address over a remote session would cut the session that I was using. UMNGA-SVR1 is the DHCP server on the same network, so the renew had a server to answer it.
5. I added a new 2 GB virtual disk and did not touch the system disk. A format erases a volume, and a disk with no data cannot lose anything. C: is also BitLocker encrypted, which I only noticed in this project.
6. I used the GUI first and PowerShell second. Disk Management and the Settings app are how a helpdesk officer talks a user through a check by phone. Get-Disk, Get-Partition, Get-Volume and Format-Volume repeat the same checks. I used PowerShell for the exFAT format because neither graphical format window offered exFAT.
7. ReFS is Listed. Neither format window offered it on this PC, and I did not try to create one.
8. Storage Sense and the Temporary files list were read and not run. Pressing Remove files would delete things I could not get back.
9. I used `ipconfig /all | Select-String "DHCP Enabled|DHCP Server|Lease Obtained|Lease Expires|IPv4"` and not `ipconfig /all` in screenshots, because `ipconfig /all` prints the MAC address.
10. A phone photo of a screen is not evidence. I used host screenshots only, and I say where one is missing.

## Implementation

### 1. A clean starting point

UMNGA-DC1 and UMNGA-SVR1 were already running at Stage 9 verified. I restored UMNGA-PC1 to Stage 9 verified, signed in as `.\labadmin` and took the snapshot Stage 10 start.

Observed:

1. The snapshot list for UMNGA-PC1 is a single chain: Stage 8 start (11:22 AM), Stage 8 joined (12:50 PM), Stage 8 verified (1:26 PM), Stage 9 start (1:28 PM), Stage 9 verified (3:56 PM) and Stage 10 start (5:29 PM, taken a minute before the picture), with Current State (changed) below it.
2. The machine list shows UMNGA-DC1 and UMNGA-SVR1 as Stage 9 verified and running, UMNGA-CORE1 as Stage 7 verified and powered off, UMNGA-TMP1 powered off, UMNGA-PC1 as Stage 10 start and running, and a CentOS 9 Stream machine from another project powered off.

Evidence: 10_step01_snapshot_pc1.png (shown above)

### 2. Flush the DNS cache

In an Administrator PowerShell window I looked up the intranet name so that the cache held an entry, read the cache, flushed it, read it again, and looked the name up once more.

Observed:

1. At 17:41 `ping -n 1 intranet` resolves to UMNGA-SVR1.umnga.local [192.168.20.11] and gets a reply with TTL=128. `ipconfig /displaydns | Select-String "intranet"` then lists intranet.umnga.local with the line Record Name intranet.umnga.local. `ipconfig /flushdns` prints "Successfully flushed the DNS Resolver Cache."
2. At 17:44 the same `displaydns` command prints nothing after the flush. A second `ping -n 1 intranet` resolves again, and the next `displaydns` lists intranet.umnga.local once more.
3. The filter shows only the lines that contain the word intranet, so the pictures show the name and the record name and not the TTL.

![The DNS cache with an entry, and the flush](evidence/10_step02_flushdns_pc1.png)

![The cache empty after the flush, and refilled by a lookup](evidence/10_step02_flushdns_pc1_b.png)

Evidence: 10_step02_flushdns_pc1.png, 10_step02_flushdns_pc1_b.png

### 3. Release and renew an IP address

I read the lease, released it, read the adapter, pinged the domain controller, renewed the lease and read it again.

Observed:

1. At 17:51 the filtered `ipconfig /all` shows DHCP Enabled Yes, IPv4 Address 192.168.20.101 (Preferred), Lease Obtained Friday, 04 December 2026 11:38:16, Lease Expires Saturday, 12 December 2026 17:29:26 and DHCP Server 192.168.20.11.
2. After `ipconfig /release` the adapter lists a blank Connection specific DNS Suffix, the link local IPv6 address and an empty Default Gateway. There is no IPv4 address line.
3. A plain `ipconfig` a moment later shows an Autoconfiguration IPv4 Address of 169.254.213.143 with the subnet mask 255.255.0.0. This is the address that Windows gives itself when it has no lease.
4. `ping -n 1 192.168.20.10` prints "PING: transmit failed. General failure." and 1 sent, 0 received, 100% loss.
5. At 17:52 `ipconfig /renew` brings back IPv4 Address 192.168.20.101, mask 255.255.255.0, an empty Default Gateway and the DNS suffix umnga.local.
6. The filtered `ipconfig /all` then shows Lease Obtained Friday, 04 December 2026 17:49:31, Lease Expires Saturday, 12 December 2026 17:49:37 and DHCP Server 192.168.20.11. The lease runs for 8 days, but the expiry is 6 seconds later than 8 days after the obtained time, and I do not know why.
7. `ping -n 1 192.168.20.10` now gets a reply with TTL=128 and 0% loss.

![The lease before, the release and the self assigned address](evidence/10_step03_release_renew_pc1.png)

![The failed ping, the renew and the new lease](evidence/10_step03_release_renew_pc1_b.png)

![The new lease and the ping that works again](evidence/10_step03_release_renew_pc1_c.png)

Evidence: 10_step03_release_renew_pc1.png, 10_step03_release_renew_pc1_b.png, 10_step03_release_renew_pc1_c.png

### 4. Scan Windows before any repair

In the Administrator window I ran the quick DISM check, the full DISM scan and the system file checker. I did not run a repair.

Observed:

1. At 18:01 `DISM /Online /Cleanup-Image /CheckHealth` prints the tool version 10.0.26100.8972, the Image Version 10.0.26300.9457, "No component store corruption detected." and "The operation completed successfully."
2. At 18:07 `DISM /Online /Cleanup-Image /ScanHealth` prints the same two versions, a progress bar at 100.0% and "No component store corruption detected."
3. At 18:12 `sfc /scannow` prints "Beginning system scan. This process will take some time.", "Beginning verification phase of system scan.", "Verification 100% complete." and "Windows Resource Protection did not find any integrity violations."
4. The DISM tool version (10.0.26100.8972) is not the same as the image version (10.0.26300.9457). I do not know why, and I did not look it up.
5. I did not run `DISM /Online /Cleanup-Image /RestoreHealth`, which is the repair, because it needs a source and the lab has no internet.

![DISM CheckHealth](evidence/10_step04_dism_checkhealth_pc1.png)

![DISM ScanHealth](evidence/10_step04_dism_scanhealth_pc1.png)

![SFC scan](evidence/10_step04_sfc_scannow_pc1.png)

Evidence: 10_step04_dism_checkhealth_pc1.png, 10_step04_dism_scanhealth_pc1.png, 10_step04_sfc_scannow_pc1.png

### 5. Read the disk

I opened Disk Management and read the same disk with Get-Disk, Get-Partition and Get-Volume. I changed nothing.

Observed:

1. At 06:07 on 5 December, Disk Management shows Disk 0 as Basic, 79,98 GB, Online, with three partitions: a 200 MB EFI System Partition, C: (78,92 GB NTFS (BitLocker Encrypted), Healthy (Boot, Page File, Crash Dump, Basic Data Partition)) and a 892 MB Recovery Partition. C: has 54,18 GB free, which is 69%. CD-ROM 0 is 51 MB of CDFS, drive D:, labelled VBox_GAs_7.2.20.
2. At 06:05 `Get-Disk` prints Number 0, VBOX HARDDISK, Healthy, Online, GPT, 80 GB.
3. `Get-Partition` lists four partitions on disk 0: 1 System 0,2 GB, 2 Reserved 0,02 GB, 3 C Basic 78,92 GB and 4 Recovery 0,87 GB. Disk Management does not list the Reserved partition.
4. `Get-Volume` lists an NTFS volume of 0,9 GB with 0,1 GB free and no drive letter, C: NTFS 78,9 GB with 54,2 GB free, D: VBox_GAs_7.2.20 CDFS CD-ROM, and a FAT32 volume of 0,2 GB with 0,2 GB free and no drive letter.
5. The disc in D: is named VBox_GAs_7.2.20, which looks like the VirtualBox Guest Additions disc, version 7.2.20. This is an inference from the label. I did not open the disc or check the VirtualBox version.

![Disk Management](evidence/10_step05_disk_management_pc1.png)

![Get-Disk, Get-Partition and Get-Volume](evidence/10_step05_get_disk_pc1.png)

Evidence: 10_step05_disk_management_pc1.png, 10_step05_get_disk_pc1.png

### 6. Add a second virtual disk

In the VirtualBox settings for UMNGA-PC1, under Storage, I added a new 2 GB hard disk named UMNGA-PC1_data.vdi to the SATA controller. In Windows, Disk Management then offered to initialise it.

Observed:

1. The Storage page shows Controller: SATA with Type AHCI and Port Count 3. Its devices are UMNGA-PC1.vdi, VBoxGuestAdditions.iso and UMNGA-PC1_data.vdi.
2. At 06:27 the Initialize Disk window lists Disk 1 ticked, with GPT (GUID Partition Table) chosen by default. Disk Management lists Disk 1 as Unknown, 2,00 GB, Not Initialized.
3. I did not record whether the new virtual disk is dynamically allocated or fixed.

![The VM storage settings with the new disk](evidence/10_step06_vm_storage_pc1.png)

![The new disk before it is initialised](evidence/10_step06_new_disk_uninitialised_pc1.png)

Evidence: 10_step06_vm_storage_pc1.png, 10_step06_new_disk_uninitialised_pc1.png

### 7. Create an NTFS volume

I initialised Disk 1 as GPT, ran the New Simple Volume wizard, wrote one test file and read the volume with PowerShell and `fsutil`.

Observed:

1. At 06:47 the last page of the wizard reads Volume Type Simple Volume, Disk Selected Disk 1, Volume size 2030 MB, Assign drive letter or path E:, Format this volume with the following settings NTFS, Allocation unit size Default, Volume label Data_NTFS and Perform a quick format Yes.
2. Disk Management then shows Disk 1 as Basic, 1,98 GB, Online, with Data_NTFS (E:) 1,98 GB NTFS, Healthy (Basic Data Partition), 1,96 GB free (99%).
3. At 06:48 `Set-Content E:\hello.txt "Umnga test file"` creates a file, and `Get-ChildItem E:\` lists hello.txt with Length 17. `Get-Volume -DriveLetter E` prints Data_NTFS, NTFS, Healthy, 1,98 GB size and 1,96 GB free.
4. At 06:49 and 06:50 `fsutil fsinfo volumeinfo E:` prints Volume Name Data_NTFS, Volume Serial Number 0x4cc6893d, Max Component Length 255 and File System Name NTFS. It then lists these flags: Is ReadWrite, Not Thinly Provisioned, Supports Case sensitive filenames, Preserves Case of filenames, Supports Unicode in filenames, Preserves & Enforces ACL's, Supports file based Compression, Supports Disk Quotas, Supports Sparse files, Supports Reparse Points, Returns Handle Close Result Information, Supports POSIX style Unlink and Rename, Supports Bypass IO, Supports Case Sensitive Directories, Supports Object Identifiers, Supports Encrypted File System, Supports Named Streams, Supports Transactions, Supports Hard Links, Supports Extended Attributes, Supports Open By FileID and Supports USN Journal.

![The wizard summary](evidence/10_step07_new_volume_summary_pc1.png)

![The NTFS volume in Disk Management](evidence/10_step07_ntfs_volume_pc1.png)

![The test file, Get-Volume and the start of fsutil](evidence/10_step07_ntfs_checks_pc1.png)

![The full fsutil list for NTFS](evidence/10_step07_ntfs_checks_pc1_b.png)

Evidence: 10_step07_new_volume_summary_pc1.png, 10_step07_ntfs_volume_pc1.png, 10_step07_ntfs_checks_pc1.png, 10_step07_ntfs_checks_pc1_b.png

### 8. Format the volume as exFAT and compare

I wanted to format the same volume as exFAT. I started in Disk Management and then tried File Explorer. I deleted hello.txt by hand before the format. I then used PowerShell, wrote a test file and read the volume.

Observed:

1. At 06:59 the Format E: window in Disk Management has Volume label Data_NTFS and a File system list that offers only NTFS, FAT and FAT32. Perform a quick format is ticked and Enable file and folder compression is greyed out. I closed the window without formatting.
2. At 08:21 the Format Data_NTFS (E:) window in File Explorer shows Capacity 1,98 GB, File system NTFS (Default), Allocation unit size 4096 bytes, Volume label Data_NTFS and Quick Format ticked. I opened the File system list there and saw the same three entries, NTFS, FAT and FAT32, but my picture of the open list was a phone photo, so it is not in the evidence folder. The screenshot that I kept shows the list closed. I closed this window without formatting.
3. At 08:23 `Get-ChildItem E:\` printed nothing, because I had already deleted hello.txt. `Format-Volume -DriveLetter E -FileSystem exFAT -NewFileSystemLabel Data_exFAT` then printed a table with DriveLetter E, FriendlyName Data_exFAT, FileSystemType exFAT, DriveType Fixed, HealthStatus Healthy, OperationalStatus OK, SizeRemaining 1.98 GB and Size 1.98 GB. No confirmation question appeared, which is not what I had expected.
4. At 08:24 `Get-Volume -DriveLetter E` prints Data_exFAT, exFAT, Healthy, 1,98 GB size and 1,98 GB free, and `Get-ChildItem E:\` prints nothing.
5. `fsutil fsinfo volumeinfo E:` prints Volume Name Data_exFAT, Volume Serial Number 0xc604b3ec, Max Component Length 255 and File System Name exFAT, and only these flags: Is ReadWrite, Not Thinly Provisioned, Preserves Case of filenames, Supports Unicode in filenames, Returns Handle Close Result Information and Supports Encrypted File System.
6. Compared with the NTFS list, the exFAT list has no Preserves & Enforces ACL's, file based Compression, Disk Quotas, Sparse files, Reparse Points, Named Streams, Hard Links or USN Journal. Both lists include Supports Encrypted File System. I did not test encryption on either.
7. The volume serial number changed from 0x4cc6893d to 0xc604b3ec, which shows that a new file system was written.
8. At 08:29 `Set-Content E:\hello_exfat.txt "Umnga exFAT test"` creates a file of Length 18, and `Get-Content` prints "Umnga exFAT test".
9. `icacls E:\hello_exfat.txt` prints "E:\hello_exfat.txt  No permissions are set. All users have full control." and "Successfully processed 1 files; Failed processing 0 files". On exFAT there is no permission list on the file, so no NTFS permissions can protect it.

![The Disk Management format window with the file system list open](evidence/10_step08_filesystem_list_pc1.png)

![The File Explorer format window](evidence/10_step08_explorer_filesystem_list_pc1.png)

![Format-Volume to exFAT](evidence/10_step08_format_volume_pc1.png)

![The exFAT volume and fsutil](evidence/10_step08_exfat_checks_pc1.png)

![A test file on exFAT and icacls](evidence/10_step08_exfat_file_pc1.png)

Evidence: 10_step08_filesystem_list_pc1.png, 10_step08_explorer_filesystem_list_pc1.png, 10_step08_format_volume_pc1.png, 10_step08_exfat_checks_pc1.png, 10_step08_exfat_file_pc1.png

### 9. Storage Sense and cleanup

I opened Settings, System, Storage, the Storage Sense page and the Temporary files list. I changed no setting and removed nothing.

Observed:

1. At 08:33 the Storage page shows Local Disk (C:) 78,9 GB, with 24,7 GB used and 54,1 GB free. Installed apps use 5,23 GB of the 24,7 GB, and Temporary files use 14,3 MB. Storage Sense is On. Cleanup recommendations reads "Storage optimized, no action required".
2. At 08:34 the Storage Sense page has the box "Keep Windows running smoothly by automatically cleaning up temporary system and app files" ticked and Automatic User content cleanup On. It says "Storage Sense runs when disk space is low. We cleaned up 0 bytes of space in the past month." Run Storage Sense reads During low free disk space (default) and Delete files in my recycle bin if they have been there for over reads 30 days (default). The Downloads setting is cut off at the bottom of the picture.
3. At 08:35 the Temporary files page says "Some temporary files are needed by apps." and was last scanned at 08:33. The first three entries are Thumbnails (7,01 MB), Delivery Optimization Files (224 KB) and DirectX Shader Cache (24,0 KB). Nothing is ticked, Total selected is 0 bytes, and Remove files is greyed out. The list continues below the picture, and the page also has a Cleanup system files button, which I did not press.
4. The Storage page did not show the E: drive in the part that I captured.

![The Storage page](evidence/10_step09_storage_overview_pc1.png)

![The Storage Sense page](evidence/10_step09_storage_sense_pc1.png)

![The Temporary files list](evidence/10_step09_temporary_files_pc1.png)

Evidence: 10_step09_storage_overview_pc1.png, 10_step09_storage_sense_pc1.png, 10_step09_temporary_files_pc1.png

## Verification

1. The DNS cache behaves as the runbook says. An entry is present after a lookup, absent after the flush, and present again after the next lookup.
2. The lease comes back. After the renew the PC has the same address (192.168.20.101), the same DHCP server (192.168.20.11), the DNS suffix umnga.local and a working ping to the domain controller. With no lease it had a 169.254 address and the ping failed.
3. The three scans agree. DISM CheckHealth, DISM ScanHealth and SFC all report no damage. This is a healthy PC that I did not damage, so the scans show what a clean result looks like and not that a repair works.
4. The disk is the same in three tools. Disk Management, `Get-Disk`, `Get-Partition` and `Get-Volume` show an 80 GB disk with GPT, a C: volume of 78,9 GB and a free space of 54,2 GB (54,18 GB in Disk Management). The Settings Storage page shows 54,1 GB free. I take the differences of 0,1 GB to be rounding.
5. The new volume is the same in four tools. Disk Management, the wizard summary, `Get-Volume` and `fsutil` agree on Data_NTFS, NTFS and 1,98 GB. After the format, `Get-Volume` and `fsutil` agree on Data_exFAT and exFAT, and the serial number changed.
6. The difference between the two file systems comes from the PC itself. `fsutil` lists the permission, compression, quota, sparse file, reparse point, named stream, hard link and USN journal flags for NTFS and not for exFAT. `icacls` on exFAT says that no permissions are set.
7. Storage Sense agrees with the rest. C: shows 24,7 GB used of 78,9 GB, Temporary files are small (14,3 MB), and Storage Sense has cleaned up nothing in the past month because the disk is not low.

## Limitations

1. Nothing was broken. The scans were run on a healthy PC and came back clean, so I do not know what damage looks like in the output, and I did not run `DISM /RestoreHealth` or an SFC repair. The RestoreHealth entry in the runbook is Listed.
2. I ran every command as labadmin in an Administrator window. I did not test any command in an ordinary window or as the helpdesk account tauk.
3. I tested the release and renew with one DHCP server that was running. I did not test what happens when the DHCP server is off, or what a longer wait on the 169.254 address looks like.
4. The expiry of the new lease is 6 seconds later than 8 days after the obtained time. The version of the DISM tool is not the version of the image. I did not look into either.
5. C: is BitLocker encrypted. I did not read the BitLocker status, check the protection state or find where the recovery key is. This is a task for Stage 11, and I did not change C: for that reason.
6. Neither graphical format window offered exFAT, and neither offered ReFS. I do not know why. ReFS is described in the runbook and was never created. The screenshot of File Explorer's open file system list is missing, and I relied on a phone photo that is not in the evidence folder.
7. The disk is a virtual disk on a laptop. A real disk behaves differently (a failing disk, a USB drive, a disk from another PC). I did not use chkdsk, Optimize Drives, Disk Cleanup (cleanmgr), diskpart, shrink or extend, a drive letter change, Initialize-Disk or New-Partition.
8. `hello.txt` was deleted by hand before the format, so the format's effect on a file is not shown. The only proof that the format wrote a new file system is the changed serial number and the fsutil list.
9. I did not record whether UMNGA-PC1_data.vdi is dynamically allocated or fixed. It is still attached to the current state of the PC. I expect that restoring Stage 10 start would detach it, and I did not test that.
10. Storage Sense was only read. I did not run it, press Remove files or Cleanup system files, or change a setting. The Downloads setting and the rest of the Temporary files list are out of the pictures, so I call the three items I saw "the first three" and make no claim about the largest.
11. The Windows Security warning from project 09 is still unread, and the stray files from project 08 may still be on the laptop and on UMNGA-SVR1.

## Files

1. [Repair runbook](Repair%20runbook.md)
2. [Captions](evidence/Captions.md)
3. [Troubleshooting log](Troubleshooting%20log.md)
4. [Naming and IP standard](../docs/Naming%20and%20IP%20standard.md)

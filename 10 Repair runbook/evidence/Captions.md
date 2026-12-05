# Evidence captions: 10 Repair runbook

All 25 files are in this folder. Each was checked for passwords, licence keys, tenant names, employer data and MAC addresses. No MAC address appears, because the lease was read with `ipconfig /all` filtered by `Select-String` and the adapter details were never printed in full. Several pictures show the IPv6 link local address of the lab PC (fe80::c883:...). The fsutil pictures show volume serial numbers of the two lab volumes, and the disk pictures show a lab disk label and a drive label (VBox_GAs_7.2.20). The snapshot picture also shows the other lab VMs and a CentOS 9 Stream machine from another project. Two phone photos of the format windows are not in this folder, because a photo of a screen is not valid evidence. All names and accounts are invented lab data.

The names follow the pattern project, step, subject and machine, so the last part tells you where the picture was taken. Every picture here is from UMNGA-PC1 (pc1), apart from the snapshot picture, which is the VirtualBox Manager window on the laptop, and the storage settings picture, which is the VirtualBox settings window for UMNGA-PC1. A second picture of the same subject has a letter after pc1. The pictures for steps 2 to 4 were taken on 4 December 2026 and the pictures for steps 5 to 9 on 5 December 2026.

Step 1: a clean starting point

1. 10_step01_snapshot_pc1.png: VirtualBox Manager. UMNGA-PC1 has the chain Stage 8 start (11:22 AM), Stage 8 joined (12:50 PM), Stage 8 verified (1:26 PM), Stage 9 start (1:28 PM), Stage 9 verified (3:56 PM) and Stage 10 start (5:29 PM), and Current State (changed). UMNGA-DC1 and UMNGA-SVR1 are running at Stage 9 verified, UMNGA-CORE1 is powered off at Stage 7 verified, and UMNGA-TMP1 is powered off.

Step 2: flush the DNS cache

2. 10_step02_flushdns_pc1.png: Administrator PowerShell at 17:41. `ping -n 1 intranet` resolves to UMNGA-SVR1.umnga.local [192.168.20.11] with TTL=128. `ipconfig /displaydns | Select-String "intranet"` lists intranet.umnga.local with a Record Name line. `ipconfig /flushdns` prints "Successfully flushed the DNS Resolver Cache." The picture ends before the check after the flush.
3. 10_step02_flushdns_pc1_b.png: the same window at 17:44. After the flush `displaydns` prints nothing, `ping -n 1 intranet` resolves again, and the next `displaydns` lists intranet.umnga.local once more.

Step 3: release and renew an IP address

4. 10_step03_release_renew_pc1.png: PowerShell at 17:51. The filtered `ipconfig /all` shows DHCP Enabled Yes, 192.168.20.101 (Preferred), Lease Obtained 04 December 2026 11:38:16, Lease Expires 12 December 2026 17:29:26 and DHCP Server 192.168.20.11. After `ipconfig /release` there is no IPv4 address, and a plain `ipconfig` shows Autoconfiguration IPv4 Address 169.254.213.143.
5. 10_step03_release_renew_pc1_b.png: PowerShell at 17:52. The mask 255.255.0.0 sits at the top, then `ping -n 1 192.168.20.10` fails with "PING: transmit failed. General failure." and 100% loss. `ipconfig /renew` brings back 192.168.20.101, mask 255.255.255.0, suffix umnga.local, and the filtered `ipconfig /all` shows Lease Obtained 04 December 2026 17:49:31, Lease Expires 12 December 2026 17:49:37 and DHCP Server 192.168.20.11.
6. 10_step03_release_renew_pc1_c.png: PowerShell at 17:52. The renewed address and lease, and `ping -n 1 192.168.20.10` with a reply (TTL=128) and 0% loss.

Step 4: scan Windows before any repair

7. 10_step04_dism_checkhealth_pc1.png: Administrator PowerShell at 18:01. `DISM /Online /Cleanup-Image /CheckHealth` prints tool version 10.0.26100.8972, Image Version 10.0.26300.9457, "No component store corruption detected." and "The operation completed successfully."
8. 10_step04_dism_scanhealth_pc1.png: the same window at 18:07. `DISM /Online /Cleanup-Image /ScanHealth` shows the progress bar at 100.0% and "No component store corruption detected."
9. 10_step04_sfc_scannow_pc1.png: the same window at 18:12. `sfc /scannow` ends with "Windows Resource Protection did not find any integrity violations."

Step 5: read the disk

10. 10_step05_disk_management_pc1.png: Disk Management at 06:07. Disk 0 is Basic, 79,98 GB, Online, with a 200 MB EFI System Partition, C: 78,92 GB NTFS (BitLocker Encrypted) and a 892 MB Recovery Partition. CD-ROM 0 is VBox_GAs_7.2.20 (D:), 51 MB CDFS. C: has 54,18 GB free (69%).
11. 10_step05_get_disk_pc1.png: Administrator PowerShell at 06:05. `Get-Disk` (VBOX HARDDISK, Healthy, Online, GPT, 80 GB), `Get-Partition` (four partitions on disk 0) and `Get-Volume` (C: NTFS 78,9 GB with 54,2 GB free, D: CDFS, an NTFS volume of 0,9 GB and a FAT32 volume of 0,2 GB with no letters).

Step 6: add a second virtual disk

12. 10_step06_vm_storage_pc1.png: VirtualBox settings for UMNGA-PC1, Storage. Controller: SATA, Type AHCI, Port Count 3, with UMNGA-PC1.vdi, VBoxGuestAdditions.iso and UMNGA-PC1_data.vdi.
13. 10_step06_new_disk_uninitialised_pc1.png: Disk Management at 06:27 with the Initialize Disk window. Disk 1 is ticked and GPT (GUID Partition Table) is selected. Behind it Disk 1 reads Unknown, 2,00 GB, Not Initialized.

Step 7: create an NTFS volume

14. 10_step07_new_volume_summary_pc1.png: the last page of the New Simple Volume Wizard at 06:47. Volume type Simple Volume, Disk selected Disk 1, Volume size 2030 MB, Drive letter E:, File system NTFS, Allocation unit size Default, Volume label Data_NTFS, Quick format Yes.
15. 10_step07_ntfs_volume_pc1.png: Disk Management at 06:47. Disk 1 is Basic, 1,98 GB, Online, with Data_NTFS (E:) 1,98 GB NTFS, Healthy (Basic Data Partition), 1,96 GB free (99%).
16. 10_step07_ntfs_checks_pc1.png: PowerShell at 06:49. `Set-Content E:\hello.txt`, `Get-ChildItem E:\` (hello.txt, 17 bytes, 06:48), `Get-Volume -DriveLetter E` (Data_NTFS, NTFS, Healthy, 1,98 GB, 1,96 GB free) and the start of `fsutil fsinfo volumeinfo E:`.
17. 10_step07_ntfs_checks_pc1_b.png: PowerShell at 06:50. The full `fsutil fsinfo volumeinfo E:` for NTFS, with Volume Serial Number 0x4cc6893d and the feature list.

Step 8: format as exFAT and compare

18. 10_step08_filesystem_list_pc1.png: Disk Management at 06:59 with the Format E: window. Volume label Data_NTFS, and the File system list open with NTFS, FAT and FAT32. Perform a quick format is ticked and Enable file and folder compression is greyed out.
19. 10_step08_explorer_filesystem_list_pc1.png: File Explorer's Format Data_NTFS (E:) window at 08:21. Capacity 1,98 GB, File system NTFS (Default), Allocation unit size 4096 bytes, Quick Format ticked. The File system list is closed in this picture.
20. 10_step08_format_volume_pc1.png: Administrator PowerShell at 08:23. `Get-ChildItem E:\` prints nothing. `Format-Volume -DriveLetter E -FileSystem exFAT -NewFileSystemLabel Data_exFAT` prints Data_exFAT, exFAT, Fixed, Healthy, OK, 1.98 GB remaining of 1.98 GB. No confirmation question appears.
21. 10_step08_exfat_checks_pc1.png: PowerShell at 08:24. `Get-Volume -DriveLetter E` (Data_exFAT, exFAT, Healthy, 1,98 GB, 1,98 GB free) and `fsutil fsinfo volumeinfo E:` for exFAT, with Volume Serial Number 0xc604b3ec and a short list of flags.
22. 10_step08_exfat_file_pc1.png: PowerShell at 08:30. `Set-Content E:\hello_exfat.txt`, `Get-ChildItem E:\` (hello_exfat.txt, 18 bytes, 08:29), `Get-Content` ("Umnga exFAT test") and `icacls E:\hello_exfat.txt`, which prints "No permissions are set. All users have full control." and "Successfully processed 1 files; Failed processing 0 files".

Step 9: Storage Sense and cleanup

23. 10_step09_storage_overview_pc1.png: Settings, System, Storage at 08:33. Local Disk (C:) 78,9 GB, 24,7 GB used, 54,1 GB free. Installed apps 5,23 GB, Temporary files 14,3 MB. Storage Sense On. Cleanup recommendations: "Storage optimized, no action required".
24. 10_step09_storage_sense_pc1.png: the Storage Sense page at 08:34. The temporary file cleanup box is ticked, Automatic User content cleanup is On, "We cleaned up 0 bytes of space in the past month", Run Storage Sense During low free disk space (default), recycle bin 30 days (default). The Downloads setting is cut off.
25. 10_step09_temporary_files_pc1.png: the Temporary files page at 08:35, last scanned 08:33. Thumbnails 7,01 MB, Delivery Optimization Files 224 KB and DirectX Shader Cache 24,0 KB are the first three entries. Nothing is ticked and Total selected is 0 bytes.

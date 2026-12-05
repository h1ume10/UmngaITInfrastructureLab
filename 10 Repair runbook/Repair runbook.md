# Umnga Windows 11 Repair Runbook

Umnga Local Municipality, ICT. Tested on UMNGA-PC1 on 4 and 5 December 2026 in the lab domain umnga.local, signed in as the local administrator labadmin. Each entry is marked Proved (run or seen on UMNGA-PC1, with a picture in the [project README](README.md)) or Listed (named for completeness, not run). All names are invented.

## Before you start

1. Scan before you repair. CheckHealth, ScanHealth and SFC change nothing. A repair does. Run the scans first and read the result.
2. Know which commands change things. Flushing the DNS cache and releasing and renewing a lease change the state of the PC but are safe at the desk. A format erases the volume. A repair rewrites system files.
3. Use an administrator window. Proved: every command below was run in a window whose title bar read "Administrator:". I did not run them in an ordinary window. The title bar and the shield on the tab are what show elevation, and the folder in the prompt is not.
4. Release an address at the PC and not over a remote session. This is general knowledge and was not tested. A released PC has no address, so a remote session to it would drop.
5. Check the drive letter and label before a format, with `Get-Volume`. A format erases that volume.
6. C: on UMNGA-PC1 is NTFS (BitLocker Encrypted) in Disk Management. Proved. Do not shrink, extend or repair C: until the BitLocker status and the place of the recovery key are known. That is a Stage 11 task.

## What a healthy UMNGA-PC1 looks like

| Item | Value seen | Where it was read |
|---|---|---|
| Lease | DHCP Enabled Yes, 192.168.20.101, DHCP Server 192.168.20.11, a lease of 8 days | `ipconfig /all \| Select-String "DHCP Enabled\|DHCP Server\|Lease Obtained\|Lease Expires\|IPv4"` |
| Network | Mask 255.255.255.0, no gateway, DNS suffix umnga.local | `ipconfig` |
| No lease | A 169.254 address (169.254.213.143, mask 255.255.0.0), ping to the domain controller fails with "PING: transmit failed. General failure." | `ipconfig`, `ping -n 1 192.168.20.10` |
| DNS cache | intranet.umnga.local is listed after a lookup, and nothing is listed after a flush | `ipconfig /displaydns \| Select-String "intranet"` |
| Component store | "No component store corruption detected." | `DISM /Online /Cleanup-Image /CheckHealth` and `/ScanHealth` |
| System files | "Windows Resource Protection did not find any integrity violations." | `sfc /scannow` |
| Image version | 10.0.26300.9457. The DISM tool prints 10.0.26100.8972 | DISM header |
| System disk | Disk 0, VBOX HARDDISK, 80 GB, GPT, Healthy, Online | `Get-Disk`, Disk Management |
| Partitions | EFI System 200 MB, Reserved 0,02 GB, C: 78,92 GB, Recovery 892 MB | `Get-Partition`, Disk Management |
| C: | NTFS (BitLocker Encrypted), 78,9 GB, 54,2 GB free (Get-Volume), 69% free | Disk Management, `Get-Volume` |
| Storage page | 24,7 GB used, 54,1 GB free, Installed apps 5,23 GB, Temporary files 14,3 MB | Settings, System, Storage |
| Storage Sense | On, runs during low free disk space, recycle bin after 30 days, cleaned up 0 bytes in the past month | Settings, Storage Sense page |
| Cleanup recommendations | "Storage optimized, no action required" | Settings, System, Storage |

The values describe UMNGA-PC1 on UmngaNet. Another PC will show other values.

## Ticket guide

Each guide gives the order in which to look. The repair steps are Listed, because nothing was broken in this project.

### 1. "I have no network"

1. Read the address. `ipconfig` shows the address, mask, gateway and suffix. Proved. A 169.254 address means the PC found no DHCP server. Proved: after a release the PC showed 169.254.213.143 with mask 255.255.0.0.
2. Ping the domain controller: `ping -n 1 192.168.20.10`. Proved: it replied with TTL=128 on a good lease and printed "General failure." with no lease.
3. If there is no lease, release and renew at the PC: `ipconfig /release`, then `ipconfig /renew`. Proved: the PC got 192.168.20.101 back from 192.168.20.11 and the ping worked again. If the renew gives nothing, the DHCP server on UMNGA-SVR1 is the next place to look (project 03).
4. If the address is right but a name does not work, flush the cache: `ipconfig /flushdns`, which prints "Successfully flushed the DNS Resolver Cache." Proved. Look first with `ipconfig /displaydns | Select-String "intranet"`, and look the name up again with `ping -n 1 intranet`. Proved: the entry was gone after the flush and came back after the lookup.
5. To read the lease without printing the MAC address, filter `ipconfig /all`. Proved.
6. `Clear-DnsClientCache`, `Get-DnsClientCache`, `ipconfig /registerdns` and `Get-NetIPConfiguration`. Listed.

### 2. "Windows is broken"

1. Run the scans in this order, in an administrator window. All three were Proved and all three were clean.
   `DISM /Online /Cleanup-Image /CheckHealth` is the quick check of the component store. It reads a flag that Windows has already recorded, which is general knowledge and was not tested.
   `DISM /Online /Cleanup-Image /ScanHealth` is the full scan of the component store.
   `sfc /scannow` checks the protected system files against the store.
2. Read the result. "No component store corruption detected." and "Windows Resource Protection did not find any integrity violations." mean no damage was found. Proved.
3. If a scan finds damage, the repair is `DISM /Online /Cleanup-Image /RestoreHealth`. Listed. It needs a source of good files, which is Windows Update or an install image, and UmngaNet has no internet. Run it first, and then run `sfc /scannow` again. The order is general knowledge and was not tested.
4. `sfc /verifyonly`, `DISM /Online /Cleanup-Image /RestoreHealth /Source:` with an install image and `C:\Windows\Logs\CBS\CBS.log`. Listed.
5. Do not repair on the first symptom. A PC that is slow or unstable may have a full disk, a driver or a startup fault. See project 09.

### 3. "My disk is full"

1. Open Settings, System, Storage. Proved. The bar shows used and free space, and the categories show where the space went. UMNGA-PC1 shows 24,7 GB used and 54,1 GB free.
2. Open Temporary files. Proved: Thumbnails 7,01 MB, Delivery Optimization Files 224 KB and DirectX Shader Cache 24,0 KB were the first three entries. Remove files is Listed, because it deletes and I did not press it. Cleanup system files is Listed.
3. Open Storage Sense. Proved. It was On, set to run during low free disk space, with a 30 day recycle bin. Run Storage Sense now and changing a schedule are Listed.
4. Read the disks. Proved: Disk Management and `Get-Disk`, `Get-Partition` and `Get-Volume` show the same disk, partitions and free space.
5. To add space, add a disk. Proved on a virtual disk: Initialize Disk with GPT, New Simple Volume, then a file system. `Initialize-Disk` and `New-Partition` are Listed. `Format-Volume` is Proved.
6. Shrink Volume, Extend Volume, `diskpart` and `cleanmgr`. Listed. Do not touch C: before the BitLocker status is known.

### 4. "Which file system for this disk?"

| | NTFS | exFAT | FAT32 | ReFS |
|---|---|---|---|---|
| Offered in the Disk Management format window on UMNGA-PC1 | Yes, the default. Proved | No. Proved | Yes. Proved | No. Proved |
| Created on UMNGA-PC1 | Yes, from Disk Management. Proved | Yes, with `Format-Volume`. Proved | No. Listed | No. Listed |
| File permissions (ACLs) | Preserves & Enforces ACL's. Proved | `icacls` printed "No permissions are set. All users have full control." Proved | Listed | Listed |
| Compression, quotas, sparse files, reparse points, named streams, hard links, USN journal | In the `fsutil` list. Proved | Not in the `fsutil` list. Proved | Listed | Listed |
| Encrypted File System flag | In the `fsutil` list. Proved | In the `fsutil` list. Proved. Encryption was not tested | Listed | Listed |
| Typical use | Windows system and data disks, shared folders | Removable or shared drives where permissions are not needed | Old devices. A 4 GB file limit is general knowledge and was not tested | Described only. Not tested |

The File Explorer format window offered the same three entries, but I kept no screenshot of its open list. Rule of thumb: choose NTFS for anything that needs permissions. Choose exFAT for a drive that moves between systems and holds nothing that needs protecting. The first part is Proved on this PC and the second is general knowledge.

## Command reference

| Command | What it does | Status |
|---|---|---|
| `ipconfig /flushdns` | Empties the DNS cache | Proved |
| `ipconfig /displaydns` | Shows the DNS cache | Proved, filtered |
| `ipconfig /release` | Gives up the DHCP lease | Proved |
| `ipconfig /renew` | Asks the DHCP server for a lease | Proved |
| `ipconfig /all` with a filter | Shows lease times and the DHCP server | Proved |
| `DISM /Online /Cleanup-Image /CheckHealth` | Quick check of the component store | Proved |
| `DISM /Online /Cleanup-Image /ScanHealth` | Full scan of the component store | Proved |
| `sfc /scannow` | Checks and repairs protected system files | Proved, the scan found nothing |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Repairs the component store from a source | Listed |
| `sfc /verifyonly` | Checks without repairing | Listed |
| `Get-Disk`, `Get-Partition`, `Get-Volume` | Read disks, partitions and volumes | Proved |
| `Format-Volume -DriveLetter E -FileSystem exFAT -NewFileSystemLabel Data_exFAT` | Formats a volume. It erased E: with no confirmation question | Proved |
| `fsutil fsinfo volumeinfo E:` | Shows the file system and its features | Proved |
| `icacls E:\hello_exfat.txt` | Shows file permissions | Proved |
| `Initialize-Disk`, `New-Partition` | Prepare a new disk from PowerShell | Listed |
| `diskmgmt.msc` | Opens Disk Management | Listed as a command. The tool itself was opened and read, Proved |
| `cleanmgr` | Opens Disk Cleanup | Listed |

## Open items found on UMNGA-PC1

1. Medium: C: is BitLocker encrypted. The protection state and the place of the recovery key were not read. Recommended: read them in Stage 11 and record where the key is kept. Never write a recovery key in the repo.
2. Low: the DISM tool version (10.0.26100.8972) is not the image version (10.0.26300.9457). The reason was not looked up.
3. Low: the new lease expires 6 seconds later than 8 days after the time it was obtained. The reason was not looked up.
4. Low: neither the Disk Management nor the File Explorer format window offered exFAT or ReFS. The reason was not looked up.
5. Low: UMNGA-PC1_data.vdi (2 GB) is still attached to the VM and holds the exFAT volume E:.
6. Still open from project 09: the Windows Security warning in the tray was not read.

## Not covered

1. A damaged PC. No file or store was damaged, so no repair ran and no repair output was seen.
2. A repair that needs a source. The lab has no internet and no install image was mounted.
3. A failing, full or foreign disk, a USB drive, shrinking or extending C:, chkdsk, Optimize Drives and Disk Cleanup.
4. ReFS. It was not offered and not created.
5. Running Storage Sense or removing temporary files.
6. A standard user or the helpdesk account. Every command was run as labadmin.
7. The Listed rows in the tables above.

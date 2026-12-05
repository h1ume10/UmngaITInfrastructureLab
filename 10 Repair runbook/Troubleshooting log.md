# Troubleshooting log: 10 Repair runbook

Nothing in this project broke. The entries below are things that went wrong in my own advice or evidence, and things that did not match what I expected. After them are the observations I made and the things I did not record.

## 1. The first DNS picture ended before the proof

1. Symptom: the picture 10_step02_flushdns_pc1.png shows the cache entry and the flush message, but ends before the check that the cache is empty.
2. Cause: the capture was taken one step too early. A flush message alone does not show that the entry is gone.
3. Fix: I ran `ipconfig /displaydns | Select-String "intranet"` again and took a second picture, 10_step02_flushdns_pc1_b.png. It shows that nothing is listed after the flush, and that a lookup brings the entry back.
4. Takeaway: capture the check after the command, and not only the command.

## 2. My prediction about the released address was half right

1. Symptom: I expected that the IPv4 line would be missing after `ipconfig /release`. Right after the release the adapter showed no IPv4 line, but a plain `ipconfig` a moment later showed an Autoconfiguration IPv4 Address, 169.254.213.143, with the mask 255.255.0.0.
2. Cause: Windows gives itself a 169.254 address when it finds no DHCP server. I had not said that this would happen. The ping to the domain controller then failed with "PING: transmit failed. General failure." and not with a time out.
3. Fix: I recorded both outputs and added the 169.254 address to the runbook as the sign of "no lease".
4. Takeaway: a missing IPv4 line and a 169.254 address can both be what a PC without a lease shows.

## 3. The new lease expires 6 seconds past 8 days

1. Symptom: after the renew the filtered `ipconfig /all` shows Lease Obtained 17:49:31 and Lease Expires 17:49:37 eight days later. Before the release, Obtained read 11:38:16 and Expires read 17:29:26.
2. Cause: not investigated. The lease runs for 8 days, so I expected the same minutes and seconds in both times. I did not look at the lease on UMNGA-SVR1. The earlier pair may mean that the lease had been renewed at about 17:29 while Obtained kept the first time, but that is a guess.
3. Fix: none. I recorded the numbers and made no claim about them.
4. Takeaway: a lease time is a pair of times from the server and the client, and they do not have to match to the second.

## 4. The DISM tool version is not the image version

1. Symptom: each DISM run prints Version: 10.0.26100.8972 for the tool and Image Version: 10.0.26300.9457 for the running image.
2. Cause: not investigated. The PC runs Windows 11 build 26300, and the tool that ran is a build 26100 tool. I do not know if that is normal for this build, and I did not look it up.
3. Fix: none. Both scans and SFC report no damage, and I did not run a repair that could be affected by it.
4. Takeaway: read both version lines in a DISM header before a repair, because a repair uses the tool and the image together.

## 5. A picture was named wrongly, and one was repeated

1. Symptom: the first Get-Disk picture was saved as 0_step05_get_disk_pc1.png, and the next one repeated `Get-Disk` and did not show `Get-Partition`. The Disk Management picture also came late.
2. Cause: a typing slip in the file name, and the wrong command in one capture.
3. Fix: I asked for the file to be renamed to 10_step05_get_disk_pc1.png and for a capture with all three commands. The final picture shows `Get-Disk`, `Get-Partition` and `Get-Volume`.
4. Takeaway: check the file name against the list of names before moving on.

## 6. C: is BitLocker encrypted

1. Symptom: Disk Management lists C: as NTFS (BitLocker Encrypted).
2. Cause: not investigated. I do not know when or how BitLocker was turned on. I had never looked at the encryption of C: in projects 08 or 09.
3. Fix: none. I did not touch C: in this project, and I did not open the BitLocker page. The status, the protection state and the recovery key belong in Stage 11.
4. Takeaway: read what a disk is before you change it. A recovery key screen would have been a real problem if I had resized or repaired the system disk.

## 7. Neither graphical format window offered exFAT

1. Symptom: the Format E: window in Disk Management lists only NTFS, FAT and FAT32. File Explorer's Format window (opened from This PC) gave the same three entries. ReFS was not offered either.
2. Cause: not investigated. The volume is a small fixed volume of 1,98 GB. I do not know the rule that Windows uses to build the list.
3. Fix: I closed both windows without formatting and used `Format-Volume -DriveLetter E -FileSystem exFAT -NewFileSystemLabel Data_exFAT`, which worked.
4. Takeaway: the tool you open decides which file systems you see. If a file system is missing from a window, try the PowerShell command before you decide that it is not supported.

## 8. Phone photos are not evidence

1. Symptom: twice the picture of the format window came as a phone photo of the monitor, and the one screenshot of File Explorer's window that I kept shows the list closed.
2. Cause: I sent phone photos of the monitor instead of taking screenshots from the host.
3. Fix: for Disk Management I asked for a host screenshot of the same list, and 10_step08_filesystem_list_pc1.png shows it. For File Explorer I kept the closed window and say in the README that the open list was seen on a phone photo that is not in the repo.
4. Takeaway: take the screenshot with the list open, from the host. A photo of a screen is not a screenshot.

## 9. My prediction about the confirmation question was wrong

1. Symptom: I told you that `Format-Volume` would ask "Are you sure you want to perform this action?". It did not. The command ran at once and printed its table.
2. Cause: not investigated. I did not check how Format-Volume handles confirmation on this build.
3. Fix: I recorded that no question appeared, and the runbook says that the command erased E: with no confirmation question.
4. Takeaway: do not rely on a prompt to catch a wrong drive letter. Run `Get-Volume` first.

## 10. hello.txt was gone before the format

1. Symptom: the "before" `Get-ChildItem E:\` in 10_step08_format_volume_pc1.png printed nothing, although I created hello.txt on E: at 06:48.
2. Cause: I had deleted hello.txt by hand before the format.
3. Fix: I wrote this in the README and made no claim that the format erased the file. The changed volume serial number (0x4cc6893d to 0xc604b3ec) and the fsutil lists are the proof that the format happened.
4. Takeaway: if you want a format to show that it erases a file, list the file in the same window just before you format.

## Observations

1. Disk Management, `Get-Volume` and the Storage page show the same C: size and free space, to within 0,1 GB. Free space on C: reads 54,18 GB in Disk Management, 54,2 GB from Get-Volume and 54,1 GB on the Storage page.
2. Disk Management lists three partitions on Disk 0 (EFI System, C: and Recovery), and `Get-Partition` lists four, because the 0,02 GB Reserved partition is not shown in Disk Management.
3. `Get-Volume` lists two volumes with no drive letter: an NTFS volume of 0,9 GB (probably the recovery partition) and a FAT32 volume of 0,2 GB (probably the EFI System Partition). I matched them by size and did not check.
4. The disc in D: is labelled VBox_GAs_7.2.20. It looks like the VirtualBox Guest Additions disc, and VBoxGuestAdditions.iso is on the SATA controller in the VM storage settings. That would put the host's VirtualBox at version 7.2.20, but I did not check the version.
5. Initialize Disk offers GPT by default for the new disk, and the wizard assigned E: with Default allocation unit size.
6. The wizard summary says Volume size 2030 MB for a 2 GB disk, and Disk Management shows the volume as 1,98 GB.
7. `fsutil` lists Supports Encrypted File System for both NTFS and exFAT. I did not test encryption.
8. `Format-Volume` prints sizes as 1.98 GB with a point, and the other commands on this PC print 1,98 with a comma.
9. The `icacls` result on exFAT is a normal result, "Successfully processed 1 files; Failed processing 0 files", with the line "No permissions are set. All users have full control." It is not an error.
10. Storage Sense says it cleaned up 0 bytes in the past month. The disk is 69% free and Storage Sense runs when disk space is low.
11. The snapshot picture shows the other lab VMs and a CentOS 9 Stream machine from another project.
12. The pictures for steps 2 to 4 are dated 4 December and the pictures for steps 5 to 9 are dated 5 December, because I did the lab over two days.

## Not recorded

1. What `DISM /RestoreHealth` does on this PC without internet.
2. Why the DISM tool version differs from the image version.
3. Why the lease expiry is 6 seconds past 8 days.
4. The BitLocker status of C:, whether it is protected and where the recovery key is.
5. The VirtualBox version of the host, and whether the Guest Additions disc in D: is the cause of the label.
6. Whether UMNGA-PC1_data.vdi is dynamically allocated or fixed, and what restoring the snapshot Stage 10 start does to it.
7. The Downloads setting on the Storage Sense page, and the rest of the Temporary files list.
8. A screenshot of File Explorer's Format window with its file system list open.
9. Whether the leftover test file E:\Finance\pc1_test.txt from project 08 was deleted from UMNGA-SVR1.
10. Whether the stray files from project 08 (a duplicate network check picture and two files named "Screenshot From 2026-12-04" followed by a time) were deleted from the repo folder.

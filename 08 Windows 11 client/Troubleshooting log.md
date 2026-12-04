# Troubleshooting log: 08 Windows 11 client

This log lists what went wrong or looked wrong in the lab, what caused it, and what I did. The first entry is a real fault I had to fix. The next entries are mistakes in my own advice or evidence, and things that did not match my expectation. After them are the observations I made and the things I did not record.

## 1. Windows setup would not go past the network screen

1. Symptom: after the first restart, setup showed "Let's connect you to a network" with a button to install a driver, and Next was greyed out.
2. Cause: Windows 11 setup wants an internet connection and a Microsoft account, and UmngaNet has no internet. The hint about a driver was wrong for this case. Shift+F10 and ipconfig /all showed the Ethernet adapter was fine and already had a lease of 192.168.20.101 from UMNGA-SVR1, with the DNS suffix umnga.local, so the adapter and DHCP were working. Windows could not reach the internet and so would not continue.
3. Fix: in the command window I set the two values BypassNRO and HideOnlineAccountScreens to 1 under HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\OOBE and restarted. After the restart the "I don't have internet" link appeared, and I continued with limited setup and a local account. The restart took a few minutes on a screen that read "This might take a few minutes", and I waited for it.
4. Takeaway: a greyed Next at this screen is a missing internet connection and not a faulty adapter. Read ipconfig /all before touching drivers. I set both values at once, so I do not know which one was needed. The method is a workaround that Microsoft has been removing from newer builds.

## 2. My advice about the host laptop was wrong

1. Symptom: I told you to look at Task Manager on the host to check memory and disk before building. The laptop runs Ubuntu, and Task Manager is a Windows tool.
2. Cause: I assumed the host was Windows.
3. Fix: I used the VirtualBox memory slider instead, which offers up to 15360 MB, and said the host looks like a 16 GB machine. That is an inference and not a measurement.
4. Takeaway: free memory and free disk space on the host, and the VirtualBox version, were never read or recorded. I list them under Not recorded.

## 3. Screenshots with the wrong name and a visible MAC address

1. Symptom: two screenshots were saved under names that did not match what they showed, and two images showed a network adapter MAC address (the VM network settings, and ipconfig /all during setup, which also showed the DUID).
2. Cause: the images were saved with their default names, and the adapter details are shown on screen by VirtualBox and by ipconfig.
3. Fix: I renamed the pictures to follow the project naming pattern, covered the MAC address and the DUID with a dark rectangle in the copies that go into the repo, and asked you to delete the original files from the evidence folder. Three stray files were left: "08_step04_network_check_pc1 2.png" and two files named "Screenshot From 2026-12-04" followed by a time.
4. Takeaway: a MAC address is not secret in a lab, but it is a habit to cover it, and the names must say what the picture shows.

## 4. The first network check screenshot was cut off

1. Symptom: the first capture of the network checks did not show the whole output, so the port 389 result was missing.
2. Cause: the Terminal window was too small for the three commands.
3. Fix: you took the capture again with the three commands visible. The accepted file is 08_step04_network_check_pc1.png.
4. Takeaway: check the last line of the output is in the picture before saving.

## 5. A phone photo is not evidence

1. Symptom: during the long restart in entry 1 I received a phone photo of the "This might take a few minutes" screen.
2. Cause: the VirtualBox window was not captured.
3. Fix: it was used only to tell me what stage setup was at, and it is not in the repo. The evidence images are VirtualBox screenshots.
4. Takeaway: the same rule as in Stage 7.

## 6. The computer account landed in the Computers container

1. Symptom: after the join, UMNGA-DC1 showed UMNGA-PC1 in the default Computers container and not in an OU.
2. Cause: a join with no OU specified puts the account in the default container. That container is not an OU, so no Group Policy can be linked to it.
3. Fix: I moved the account to OU Workstations in Active Directory Users and Computers. I did not use the Add-Computer -OUPath option, which would have placed it there during the join, so I did not test that option.
4. Takeaway: create the OU before the join and know where the account will land. Anything that should be linked to PCs later needs them in an OU first.

## 7. My prediction about the server share listing was wrong

1. Symptom: I told you that when you opened \\UMNGA-SVR1 as sitholet you would see only his own department share. The listing showed all seven.
2. Cause: the share level permission on each share is Everyone Full Control, so the share list is not filtered. Access based enumeration only hides files and folders inside a share, and it does not hide the share names. NTFS permissions are what refused sitholet in the Finance share.
3. Fix: I corrected my explanation and recorded the result as observed. I did not change any share permission.
4. Takeaway: a visible share name is not access. Test the open, not the list.

## 8. The Entra join link did not appear

1. Symptom: I expected the Connect box under Accounts, Access work or school to offer "Join this device to Microsoft Entra ID". It showed "Set up a work or school account" and an email field.
2. Cause: not investigated. The box may show the join link only in some builds or only after a first attempt, or the build on the ISO may differ from what I described. I did not enter an email address.
3. Fix: none. I recorded what the screen showed and wrote Entra join as Design only.
4. Takeaway: check the build you have before describing the screens of a lecture.

## 9. The forced password change was not captured

1. Symptom: the picture for the password change shows the sign in screen after "Your password has been changed", and no screen that demanded the change.
2. Cause: the change screen passed before I took a capture.
3. Fix: I captioned the picture as the result only. I did not capture the same event for sitholet.
4. Takeaway: if a step is a prompt, capture the prompt as well as the result.

## Observations

1. Windows 11 Pro 26H2 (build 26300.9457) from the ISO installed with 4 GB of memory, 2 processors, EFI, Secure Boot and the virtual TPM, and Windows read each of them correctly.
2. No default gateway was handed out by DHCP, which is by design on this isolated network. Name resolution to the domain controller worked without it.
3. The lease for 192.168.20.101 was obtained at 10:55, during setup, before the join.
4. Joining the domain added UMNGA\Domain Admins to the local Administrators group of the PC.
5. Profiles are made at first sign in, which is why C:\Users shows one folder per account that signed in.
6. The snapshot list screenshots show the other lab VMs and a CentOS VM name that belongs to another project.

## Not recorded

1. Free disk space and free memory on the host laptop, and the VirtualBox version.
2. Whether the PC is activated, and any Windows Update status.
3. The screen that demands the forced password change, for khumalos or for sitholet.
4. Which account was signed in when the intranet page was opened.
5. Whether pc1_test.txt was deleted from E:\Finance on UMNGA-SVR1.
6. Whether the Entra join link exists on this build.

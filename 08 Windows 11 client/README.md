# 08 Windows 11 client: a Windows 11 Pro PC on the Umnga domain

Status: complete (4 December 2026)
Deliverable: [Umnga Windows 11 Client](Windows%2011%20client.md)
Builds on: [02 Identity and policy](../02%20Identity%20and%20policy), [03 Core services](../03%20Core%20services), [04 Departmental file server](../04%20Departmental%20file%20server), [05 Onboarding automation](../05%20Onboarding%20automation)

## Scenario

Umnga is moving its office staff to Windows 11 Pro PCs. Every service in projects 01 to 07 had only ever been tested from servers, so nobody had seen a real client take a DHCP lease, join the domain, sign in as a staff member, or open a department share. I built the first client, UMNGA-PC1, as a VirtualBox machine on UmngaNet, joined it to umnga.local, and ran the tests from it that the server projects could not run. I also compared local, domain and Microsoft accounts on the machine and looked at where Microsoft Entra ID fits.

## Objectives

1. Build a virtual machine that meets the Windows 11 hardware requirements.
2. Install Windows 11 Pro without a product key and without a Microsoft account.
3. Show that the PC takes its address and DNS from the DHCP server built in project 03.
4. Rename the PC, join it to umnga.local, and put its computer account in an OU of its own.
5. Sign in as two script created staff users, one allowed into the Finance share and one not, and test both.
6. Compare local, domain and Microsoft accounts, and show whether the PC is joined to Active Directory or to Entra ID.
7. Retest the intranet page and its scoped firewall rule from a client.

## State at the end of the project

1. UMNGA-PC1 is a VirtualBox machine with 4 GB of memory, 2 processors, an 80 GB dynamically allocated disk, UEFI with Secure Boot, a virtual TPM 2.0, and one network adapter on the internal network UmngaNet. It runs Windows 11 Pro version 26H2, build 26300.9457. I entered no product key and did not check activation.
2. It took the address 192.168.20.101 from the DHCP server UMNGA-SVR1 (192.168.20.11), with DNS 192.168.20.10, the DNS suffix umnga.local and no default gateway.
3. It is joined to umnga.local as UMNGA-PC1. Its computer account sits in a new OU, Workstations, under OU Umnga.
4. The local account labadmin (invented) was made during setup. The domain users khumalos (Finance) and sitholet (Technical Services) have signed in and each has a profile on the PC. The Finance user changed his password at first sign in.
5. khumalos created a file in the Finance share and sitholet was refused access to it. sitholet could open the TechnicalServices share. UMNGA-SVR1 lists all seven shares for him, so the NTFS permissions do the blocking.
6. dsregcmd shows DomainJoined YES and AzureAdJoined NO. The PC is not joined to Entra ID, and no Microsoft account or Entra tenant was used.
7. Edge opens the internal page at http://intranet from the PC.
8. The VirtualBox snapshots of UMNGA-PC1 are Stage 8 start (clean Windows 11, not joined) and Stage 8 joined.

![UMNGA-PC1 taking a lease and finding the domain controller](evidence/08_step04_network_check_pc1.png)

## Design decisions

1. The VM has 4 GB of memory and 2 processors, the Windows 11 minimum for memory, on a 16 GB laptop that also runs UMNGA-DC1 and UMNGA-SVR1. UMNGA-CORE1 stayed switched off, because nothing in this project needs it.
2. The disk is 80 GB and dynamically allocated. Windows 11 needs 64 GB or more, and a dynamic disk only uses the space Windows fills.
3. Windows 11 will not install without UEFI, Secure Boot and a TPM 2.0, so the VM has EFI, Secure Boot and the VirtualBox virtual TPM 2.0. The hardware check from inside Windows proves them.
4. The edition is Pro, because Pro can join a domain and Home cannot. The media is the free ISO from Microsoft with no product key, so I did not check or claim activation.
5. The first account is a local account. A Microsoft account needs the internet and would tie the lab PC to a personal identity. The domain account is the real identity for a staff PC.
6. The PC uses DHCP and not a fixed address. Client PCs are supposed to take what project 03 hands out, and this is the first proof that it does.
7. I renamed the PC and joined the domain in one step with one restart, using the domain Administrator for the join. The computer account then landed in the default Computers container, and I moved it into a new OU, Workstations. Group Policy cannot be linked to the default container, and a client OU lets later policy apply to PCs and not to servers.
8. I tested with two users made by the Stage 5 script, so the test also covers a script created account with a forced password change. One user is in Finance and one is not, because a permission has to be shown to allow and to refuse.
9. Entra ID is covered by explanation, and by reading the join state with dsregcmd. I did not create a tenant, and the project marks an Entra join as Design only. The ECRDA tenant and any employer device are never used.
10. I took two snapshots: Stage 8 start, a clean Windows 11 before the join, and Stage 8 joined.

## Implementation

### 1. Plan the machine

I checked the laptop before building. VirtualBox offers up to 15360 MB for a VM, which is consistent with a 16 GB laptop. I did not record the free disk space or the VirtualBox version. The laptop runs Ubuntu, and DC1 and SVR1 were running.

Not recorded: free disk space and the VirtualBox version.

### 2. Create the VM

In VirtualBox I created UMNGA-PC1 with the Windows 11 ISO attached, 4096 MB of memory and 2 processors, with Skip Unattended Installation ticked so I could see each setup screen. In Settings I confirmed the System page and the network and storage pages.

Observed:

1. The Motherboard tab shows Base Memory 4096 MB, TPM Version 2.0, and UEFI and Secure Boot ticked. The chipset is PIIX3.
2. Adapter 1 is an Intel PRO/1000 MT Desktop attached to Internal Network, named UmngaNet. The MAC address field is covered in the picture.
3. The SATA controller holds UMNGA-PC1.vdi and the Windows 11 ISO.

![System settings: memory, TPM 2.0, UEFI and Secure Boot](evidence/08_step02_vm_system_pc1.png)

![Network settings: UmngaNet](evidence/08_step02_vm_network_pc1.png)

![Storage settings: disk and ISO](evidence/08_step02_vm_storage_pc1.png)

Evidence: 08_step02_vm_system_pc1.png, 08_step02_vm_network_pc1.png, 08_step02_vm_storage_pc1.png

### 3. Install Windows 11 Pro

I started DC1 and SVR1 first, then started UMNGA-PC1 and pressed a key to boot from the ISO. I chose Windows 11 Pro, Custom install, and the 80 GB disk. At the first setup screen after the restart, Windows asked me to connect to a network and the Next button was greyed out. I opened a command window with Shift+F10 and ran ipconfig /all, then set two registry values and restarted. After the restart an I don't have internet link appeared, and I continued with limited setup and made the local account labadmin. See the [Troubleshooting log](Troubleshooting%20log.md). Then I checked the machine from inside Windows and took a snapshot.

Observed:

1. The Select Image list has Windows 11 Pro highlighted. The disk page shows Disk 0 Unallocated Space, 80.0 GB.
2. ipconfig /all, run during setup, shows the Ethernet adapter with a DHCP lease of 192.168.20.101 from 192.168.20.11, DNS server 192.168.20.10, connection specific DNS suffix umnga.local and an empty default gateway. The lease was obtained at 10:55 on 4 December. The MAC address and the DUID are covered.
3. On the desktop at 11:20, Get-ComputerInfo shows Microsoft Windows 11 Pro, version 10.0.26300, build 26300, 4274917376 bytes of memory, 2 logical processors and firmware type UEFI. Confirm-SecureBootUEFI prints True. Get-Tpm shows TpmPresent True and TpmReady True.
4. winver shows Version 26H2 (OS Build 26300.9457) and the licence holder labadmin.
5. The snapshot list for UMNGA-PC1 shows Stage 8 start, taken at 11:22. The list also shows the Stage 7 verified snapshots on DC1, SVR1 and CORE1.

![Windows 11 Pro chosen at setup](evidence/08_step03_edition_choice_pc1.png)

![The 80 GB disk at setup](evidence/08_step03_disk_choice_pc1.png)

![ipconfig during setup: a lease from UMNGA-SVR1](evidence/08_step03_oobe_ipconfig_pc1.png)

![The hardware as Windows sees it](evidence/08_step03_hardware_check_pc1.png)

![winver: version 26H2](evidence/08_step03_winver_pc1.png)

![The Stage 8 start snapshot](evidence/08_step03_snapshot_pc1.png)

Evidence: 08_step03_edition_choice_pc1.png, 08_step03_disk_choice_pc1.png, 08_step03_oobe_ipconfig_pc1.png, 08_step03_hardware_check_pc1.png, 08_step03_winver_pc1.png, 08_step03_snapshot_pc1.png

### 4. Join the domain

From a Terminal on UMNGA-PC1 I checked that the PC could find the domain controller. On UMNGA-DC1 I created the OU Workstations under Umnga. Then on the PC I opened sysdm.cpl, changed the computer name to UMNGA-PC1 and the membership to the domain umnga.local in one step, signed in with the domain Administrator, and restarted. Afterwards I found the computer account on the domain controller and moved it.

Observed:

1. At 11:31 Get-NetIPConfiguration shows 192.168.20.101 and DNS server 192.168.20.10, with no gateway. Resolve-DnsName umnga.local returns 192.168.20.10, and Test-NetConnection to UMNGA-DC1.umnga.local on port 389 returns TcpTestSucceeded True.
2. At 11:34 Active Directory Users and Computers on UMNGA-DC1 shows the new OU Workstations beside Departments, Groups and Servers, empty.
3. At 11:37 the join dialog reads Computer name UMNGA-PC1, Domain umnga.local, and a message says Welcome to the umnga.local domain.
4. At 11:39 the Computers container on UMNGA-DC1 holds UMNGA-PC1. At 11:40 the Workstations OU holds it, and the Computers container is empty.

![Name resolution and the directory port from the PC](evidence/08_step04_network_check_pc1.png)

![The new OU Workstations](evidence/08_step04_ou_workstations_dc1.png)

![The join succeeds](evidence/08_step04_join_welcome_pc1.png)

![The computer account in the default container](evidence/08_step04_computer_account_dc1.png)

![The computer account moved to Workstations](evidence/08_step04_computer_moved_dc1.png)

Evidence: 08_step04_network_check_pc1.png, 08_step04_ou_workstations_dc1.png, 08_step04_join_welcome_pc1.png, 08_step04_computer_account_dc1.png, 08_step04_computer_moved_dc1.png

### 5. Sign in as a staff user and open the Finance share

I signed in as UMNGA\khumalos (Sipho Khumalo, Finance), a user from the Stage 5 script with a forced password change. I changed his password, read his identity with whoami, and opened \\UMNGA-SVR1\Finance.

Observed:

1. The sign in screen for Other user reads "Your password has been changed." This shows the result and not the demand to change, which I did not capture.
2. At 11:49 whoami prints umnga\khumalos, hostname prints UMNGA-PC1, and whoami /groups filtered for GG_ shows UMNGA\GG_Finance.
3. At 11:51 File Explorer shows Network, UMNGA-SVR1, Finance with one file, pc1_test.txt, 0 KB, which I created.

![The password change at first sign in](evidence/08_step05_password_change_pc1.png)

![khumalos is in GG_Finance](evidence/08_step05_whoami_khumalos_pc1.png)

![The Finance share opens and accepts a new file](evidence/08_step05_finance_share_allowed_pc1.png)

Evidence: 08_step05_password_change_pc1.png, 08_step05_whoami_khumalos_pc1.png, 08_step05_finance_share_allowed_pc1.png

### 6. Sign in as a user outside Finance

I signed out and signed in as UMNGA\sitholet (Thabo Sithole, Technical Services). I read his identity, opened \\UMNGA-SVR1\Finance, then his own share, and looked at the list of shares on the server.

Observed:

1. At 12:29 whoami prints umnga\sitholet and UMNGA-PC1, and the only GG_ group is UMNGA\GG_TechnicalServices.
2. At 12:30 \\UMNGA-SVR1\Finance fails with "Windows cannot access \\UMNGA-SVR1\Finance. You do not have permission to access \\UMNGA-SVR1\Finance. Contact your network administrator to request access."
3. At 12:32 \\UMNGA-SVR1\TechnicalServices opens. The folder is empty.
4. At 12:39 \\UMNGA-SVR1 lists all seven shares: CommunityServices, CorporateServices, Finance, ict, MunicipalManagerOffice, PlanningEconomicDev and TechnicalServices. I had expected only his own. The shares all give Everyone access at the share level, so the list is not filtered, and the NTFS permissions decide who may open each one.

![sitholet is in GG_TechnicalServices only](evidence/08_step06_whoami_sitholet_pc1.png)

![Finance refuses sitholet](evidence/08_step06_finance_share_blocked_pc1.png)

![His own share opens](evidence/08_step06_own_share_allowed_pc1.png)

![The server lists all seven shares](evidence/08_step06_server_listing_pc1.png)

Evidence: 08_step06_whoami_sitholet_pc1.png, 08_step06_finance_share_blocked_pc1.png, 08_step06_own_share_allowed_pc1.png, 08_step06_server_listing_pc1.png

### 7. Compare account types and read the join state

I signed in as the local labadmin and, in a Terminal as administrator, read the local accounts, the local Administrators group, the profile folders and the join state. I then opened Settings, Accounts, Access work or school and clicked Connect, and stopped.

Observed:

1. At 12:43 whoami /user prints umnga-pc1\labadmin with a SID that starts S-1-5-21-213384423. khumalos' group SID in step 5 started S-1-5-21-1488851187. The first belongs to this PC and the second to the domain.
2. Get-LocalUser lists Administrator, DefaultAccount, Guest and WDAGUtilityAccount as disabled, and labadmin as enabled.
3. The local Administrators group holds UMNGA\Domain Admins (Group), UMNGA-PC1\Administrator (User) and UMNGA-PC1\labadmin (User).
4. C:\Users holds khumalos, labadmin, Public and sitholet, so each account that signed in got a profile folder on the PC.
5. At 12:47 dsregcmd /status shows AzureAdJoined NO, EnterpriseJoined NO, DomainJoined YES, DomainName UMNGA and Device Name UMNGA-PC1.umnga.local.
6. At 12:49 the Connect box reads Set up a work or school account and asks for an email address. The link Join this device to Microsoft Entra ID did not appear on this build. The Settings page behind it shows labadmin as a Local Account. I entered nothing.
7. At 12:50 I took the snapshot Stage 8 joined.

![The local account and the local group](evidence/08_step07_account_types_pc1.png)

![Local accounts, local administrators and profiles](evidence/08_step07_account_types2_pc1.png)

![dsregcmd: domain joined, not Entra joined](evidence/08_step07_dsregcmd_pc1.png)

![Settings: a local account and the work or school box](evidence/08_step07_entra_join_option_pc1.png)

![The Stage 8 joined snapshot](evidence/08_step07_snapshot_pc1.png)

Evidence: 08_step07_account_types_pc1.png, 08_step07_account_types2_pc1.png, 08_step07_dsregcmd_pc1.png, 08_step07_entra_join_option_pc1.png, 08_step07_snapshot_pc1.png

### 8. The intranet page and its firewall rule

In Edge on UMNGA-PC1 I opened http://intranet. The scoped rule from project 06 allows port 80 only from 192.168.20.0/24.

Observed: at 12:57 Edge shows the page titled Umnga ICT Intranet with the text "Umnga Local Municipality. Internal ICT page. Authorised use only." The address bar reads intranet/ with Not secure, because the page uses HTTP. I did not record which account was signed in.

![The intranet page by name](evidence/08_step08_intranet_pc1.png)

Evidence: 08_step08_intranet_pc1.png

## Verification

1. Get-ComputerInfo, Confirm-SecureBootUEFI and Get-Tpm show that Windows 11 Pro sees UEFI, Secure Boot, a TPM 2.0 and 2 processors, and the disk page showed 80 GB.
2. ipconfig /all shows a lease of 192.168.20.101 from UMNGA-SVR1 with DNS 192.168.20.10, and the PC resolved umnga.local and reached the directory port of UMNGA-DC1.
3. The join dialog welcomed the PC to umnga.local, the computer account exists on UMNGA-DC1 and sits in the Workstations OU, and dsregcmd reads DomainJoined YES.
4. khumalos signed in as a domain user, changed his password, carried GG_Finance in his token and created a file in the Finance share.
5. sitholet carried GG_TechnicalServices only, was refused by the Finance share with a permission error, and could open his own share.
6. The SIDs and profile folders show that local and domain accounts are different things on the same PC.
7. The intranet page opened by name from the client.

## Limitations

1. I did not record the free disk space on the laptop or the VirtualBox version, so I cannot say what version the virtual TPM and Secure Boot options came from.
2. I made no product key entry and did not check activation, so I do not claim it is activated. No Windows updates were installed, and the build is the one on the ISO.
3. The registry change I used to pass the network screen is not an official feature. Microsoft has been removing such workarounds, and this one may stop working on later builds. I do not know which of the two values I set made the difference, because I set both before the restart.
4. The screenshot of the first sign in shows the password already changed. I did not capture the screen that demanded the change, and I did not capture the same screen for sitholet.
5. The pc1_test.txt file I created in the Finance share is not confirmed deleted. The folder on UMNGA-SVR1 is E:\Finance.
6. The access test covers two users and two shares, one allowed and one refused for each. I did not test the other five departments, and I did not test whether a user added to a group has to sign out and in again.
7. The list of shares on the server shows every share name to every signed in user. I did not change the share permissions, and the names reveal the department structure.
8. I did not join the PC to Entra ID, use a Microsoft account, create a tenant, or see the Entra join option on screen. Entra ID is covered by explanation only and the join is Design only.
9. No Group Policy applies to the PC. The only GPOs in the domain are linked to OU Servers, and nothing is linked to OU Workstations, so I did not test policy from the client.
10. I did not test Remote Desktop, printing, the logon notice, Windows Update, Defender, BitLocker or time sync on the client. Those belong to later stages.
11. The local administrator labadmin stays on the PC and its password was set by hand. A real PC would not keep one.
12. The machine runs in VirtualBox with a virtual TPM. It proves the settings and the flow, and it does not prove how a physical PC or a real TPM behaves.

## Files

1. [Windows 11 client](Windows%2011%20client.md)
2. [Captions](evidence/Captions.md)
3. [Troubleshooting log](Troubleshooting%20log.md)
4. [Naming and IP standard](../docs/Naming%20and%20IP%20standard.md)

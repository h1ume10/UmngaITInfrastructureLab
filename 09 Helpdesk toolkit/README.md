# 09 Helpdesk toolkit: the first screens, tools and commands for a Windows 11 PC

Status: complete (4 December 2026)
Deliverable: [Umnga Windows 11 Helpdesk Toolkit](Helpdesk%20toolkit.md)
Builds on: [08 Windows 11 client](../08%20Windows%2011%20client), [03 Core services](../03%20Core%20services)

## Scenario

Umnga's helpdesk spends its day at the desktop. A user says "my internet is down", "the PC is slow", "the screen looks wrong" or "I can't find that setting". Project 08 built UMNGA-PC1, but nobody had written down where things are on a Windows 11 PC, or what a healthy one looks like. I used UMNGA-PC1 as the reference PC. I opened the tools the helpdesk reaches for first, GUI route first and PowerShell route second, and recorded what each one shows when nothing is wrong. I broke nothing on purpose and repaired nothing.

## Objectives

1. Reach Settings, Control Panel, the power user menu and the network settings, and read the DHCP setting both ways.
2. Read the taskbar and the system tray, and see what the network icon says when there is no internet.
3. Use File Explorer view options, window snapping and the capture tool.
4. Open Edge and clear its cache, and open Copilot and Edge sign in without an account.
5. Read Device Manager and the driver of one device.
6. Read Task Manager, memory use and startup items.
7. Read the services list and use two system utilities.
8. Use Command Prompt and PowerShell for the same kind of checks.
9. Write the results up as one page the helpdesk can use.

## State at the end of the project

1. UMNGA-PC1 was restored from the snapshot Stage 8 joined. I then took the snapshots Stage 8 verified (1:26 PM) and Stage 9 start (1:28 PM), and signed in as the local account labadmin for the whole project.
2. I changed three things on the PC: two File Explorer view options (file name extensions and hidden items are now shown), the Edge cache (cleared), and Notepad, which I opened and ended. I did not change a service, a driver, a startup item or a network setting.
3. The PC is still on 192.168.20.101 by DHCP, with DNS 192.168.20.10, the DNS suffix umnga.local and no gateway. It takes its time from UMNGA-DC1.umnga.local. Windows reports "No internet" for Ethernet, which is correct for UmngaNet.
4. The tray shows a Windows Security icon with a warning mark. I did not read what it asks for. It stays open for Stage 11.
5. The toolkit page marks each entry Proved (seen on UMNGA-PC1 with evidence) or Listed (named, not run).
6. The evidence folder holds 33 screenshots. The PowerShell outputs that I quote were pasted into the chat as text and are not stored as files.

![The snapshot list for UMNGA-PC1 at the start of the project](evidence/09_step01_snapshot_pc1.png)

## Design decisions

1. I restored Stage 8 joined first. The starting point of a project is a known state, and the two snapshots made at that point let me return to it. UMNGA-DC1 and UMNGA-SVR1 were running and already showed Stage 8 verified.
2. I used labadmin, the local administrator. Device Manager, services and the system utilities need administrator rights, and a staff account would be refused. A real helpdesk would use its own named admin account, which is a Project 07 recommendation. I did not test any of this as the helpdesk user tauk.
3. I looked and did not change. A tool that is only read cannot damage the PC, and a toolkit needs to show what normal looks like before it shows what broken looks like.
4. UmngaNet has no internet, so Copilot and the Edge sign in are shown signed out and I say so. Windows Update status could not be tested either.
5. Each tool is shown in the GUI first and then as a command, because the GUI is how the helpdesk talks a user through a fix by phone, and the command is how the helpdesk repeats a check.
6. I used `ipconfig` and not `ipconfig /all` in screenshots, and scrolled the MAC address out of view, because `ipconfig /all` prints the MAC address and the DUID.
7. The toolkit separates Proved from Listed. A Run box command that I did not open is named but not claimed.

## Implementation

### 1. A clean starting point

UMNGA-DC1 and UMNGA-SVR1 were already running at their snapshot Stage 8 verified. I restored UMNGA-PC1 to its snapshot Stage 8 joined, took the snapshot Stage 8 verified, signed in as `.\labadmin` and took the snapshot Stage 9 start.

Observed:

1. The snapshot list for UMNGA-PC1 is a single chain: Stage 8 start (11:22 AM), Stage 8 joined (12:50 PM), Stage 8 verified (1:26 PM) and Stage 9 start (1:28 PM), with Current State (changed) below it.
2. The machine list shows UMNGA-DC1 and UMNGA-SVR1 as Stage 8 verified and running, UMNGA-CORE1 as Stage 7 verified and powered off, UMNGA-TMP1 and a CentOS 9 Stream machine from another project powered off, and UMNGA-PC1 as Stage 9 start and running.

Evidence: 09_step01_snapshot_pc1.png (shown above)

### 2. Start menu, Settings, Control Panel and networking

I right clicked Start, searched for Control Panel, opened Settings, Network & internet, Ethernet, and the classic adapter dialog with `ncpa.cpl`, and read System, About. I cancelled every dialog.

Observed:

1. At 13:34 the power user menu lists Installed apps, Mobility Center, Power Options, Event Viewer, System, Device Manager, Network Connections, Disk Management, Computer Management, Terminal, Terminal (Admin), Task Manager, Settings, File Explorer, Search, Run, Shut down or sign out, and Desktop.
2. At 13:34 a Start search for control panel gives Control Panel as Best match, with Device Manager and System listed under Settings. At 13:50 the Control Panel window opens in Category view: System and Security, Network and Internet, Hardware and Sound, Programs, User Accounts, Appearance and Personalization, Clock and Region and Ease of Access.
3. At 13:37 Settings, Network & internet, Ethernet shows IP assignment Automatic (DHCP), DNS server assignment Automatic (DHCP), link speed 1000/1000 Mbps, IPv4 address 192.168.20.101, IPv4 DNS servers 192.168.20.10 (Unencrypted), primary DNS suffix umnga.local and the Intel PRO/1000 MT Desktop Adapter with driver 8.4.13.0. The account at the top reads labadmin, Local Account.
4. At 13:38 the classic dialog for Internet Protocol Version 4 (TCP/IPv4) has Obtain an IP address automatically and Obtain DNS server address automatically selected. The address bar of that window reads Control Panel, Network and Internet, Network Connections.
5. At 13:43 System, About shows Device name UMNGA-PC1, Full device name UMNGA-PC1.umnga.local, the processor Intel Core i5-1035G1 and Installed RAM 3,98 GB.
6. The command `Get-NetIPInterface -InterfaceAlias Ethernet | Select-Object InterfaceAlias, AddressFamily, Dhcp` printed Dhcp Enabled for IPv6 and for IPv4. This output is text only.

![The power user menu](evidence/09_step02_power_user_menu_pc1.png)

![Start search for Control Panel](evidence/09_step02_control_panel_pc1.png)

![The Control Panel window](evidence/09_step02_control_panel_window_pc1.png)

![Settings: Ethernet](evidence/09_step02_settings_ethernet_pc1.png)

![The classic IPv4 dialog](evidence/09_step02_adapter_ipv4_pc1.png)

![Settings: About](evidence/09_step02_about_pc1.png)

Evidence: 09_step02_power_user_menu_pc1.png, 09_step02_control_panel_pc1.png, 09_step02_control_panel_window_pc1.png, 09_step02_settings_ethernet_pc1.png, 09_step02_adapter_ipv4_pc1.png, 09_step02_about_pc1.png

### 3. Taskbar, system tray and the clock

I opened the Quick Settings panel, the hidden icons, the taskbar settings and the date and time page, and ran two time checks.

Observed:

1. At 13:52 the Quick Settings panel opened on its second page: Airplane mode (greyed out), Accessibility, Energy saver, Live captions, Night light, Nearby sharing, a volume slider and battery at 100%. The Ethernet tile is on the first page, which I did not capture.
2. At 13:53 the hidden icons flyout shows two icons. The second is the Windows Security shield with a yellow warning mark. The first looks like the VirtualBox icon, but I did not confirm it. The tray itself also shows a cloud icon with a slash, a network globe, a volume icon and a battery.
3. At 13:53 Personalization, Taskbar shows Search as Search box, Task view On, Widgets On, Resume On, and under System tray icons Emoji and more Never and Pen Menu Off. The Microsoft 365 Copilot icon is a pinned app and is not one of these switches.
4. At 14:00 Time & language shows 14:00, Friday 04 December 2026, time zone (UTC+02:00) Harare, Pretoria, and region South Africa.
5. `w32tm /query /source` first returned "Access is denied. (0x80070005)" in one window. That window was not running as administrator, which is why it was refused. In the window that worked it printed UMNGA-DC1.umnga.local. `Get-TimeZone` printed South Africa Standard Time. These outputs are text only.

![Quick Settings, second page](evidence/09_step03_quick_settings_pc1.png)

![Hidden icons](evidence/09_step03_hidden_icons_pc1.png)

![Taskbar settings](evidence/09_step03_taskbar_settings_pc1.png)

![Time and language](evidence/09_step03_date_time_pc1.png)

Evidence: 09_step03_quick_settings_pc1.png, 09_step03_hidden_icons_pc1.png, 09_step03_taskbar_settings_pc1.png, 09_step03_date_time_pc1.png

### 4. File Explorer and productivity tools

I turned on file name extensions and hidden items, opened a share by name as a local user, snapped two windows and opened the capture toolbar.

Observed:

1. At 14:03 the View, Show menu has Navigation pane, File name extensions and Hidden items ticked.
2. At 14:04 opening a share on UMNGA-SVR1 by name as labadmin gave the Windows Security window "Enter network credentials ... to connect to: UMNGA-SVR1", with an empty User name and Password and the line Domain: UMNGA. It was not an access error. I did not type a password and I cancelled it. The picture shows the server name but not the share name that I typed.
3. At 14:06 File Explorer and Settings sit side by side after Win+Left Arrow and Win+Right Arrow. Settings Home shows UMNGA-PC1, VirtualBox, Ethernet with No internet, and Windows Update with Up to date. The taskbar tooltip reads Microsoft 365 Copilot.
4. At 14:07 Win+Shift+S dims the screen and shows the capture toolbar (screenshot, video, shape and close). I did not open the Snipping Tool editing window.

![File Explorer view options](evidence/09_step04_explorer_view_options_pc1.png)

![The credentials prompt for a local user](evidence/09_step04_share_as_local_pc1.png)

![Two windows snapped](evidence/09_step04_snap_pc1.png)

![The capture toolbar](evidence/09_step04_snipping_tool_pc1.png)

Evidence: 09_step04_explorer_view_options_pc1.png, 09_step04_share_as_local_pc1.png, 09_step04_snap_pc1.png, 09_step04_snipping_tool_pc1.png

### 5. Edge, the cache and Copilot

I opened Edge without signing in, loaded the intranet, cleared the cache, opened the profile panel and clicked the Microsoft 365 Copilot icon on the taskbar.

Observed:

1. At 14:10 Edge shows the tab Umnga ICT Intranet at `intranet/`, marked Not secure, with the heading "Umnga Local Municipality" and the line "Internal ICT page. Authorised use only."
2. At 14:12 the Delete browsing data window at `edge://settings/clearBrowserData` has Time range All time and only Cached images and files ticked. The size under it reads Less than 1 MB.
3. I clicked Clear now. At 14:13 the same window reads Less than 1 MB again, so the picture cannot show the clear working.
4. At 14:14 the profile panel reads Profile 1, "Sign in to sync your browsing data, history, passwords, and more", with a Sign in with Microsoft button. Edge is signed out.
5. At 14:16 the Microsoft 365 Copilot app shows "Sorry, we ran into a problem loading this app", with Error code 13 and the address https://www.microsoft365.com/hwav2. It did not offer a sign in. I did not sign in.

![Edge on the intranet page](evidence/09_step05_edge_intranet_pc1.png)

![The cache clear window, before](evidence/09_step05_clear_cache_before_pc1.png)

![The cache clear window, after](evidence/09_step05_clear_cache_after_pc1.png)

![Edge signed out](evidence/09_step05_edge_signed_out_pc1.png)

![Copilot cannot load](evidence/09_step05_copilot_signed_out_pc1.png)

Evidence: 09_step05_edge_intranet_pc1.png, 09_step05_clear_cache_before_pc1.png, 09_step05_clear_cache_after_pc1.png, 09_step05_edge_signed_out_pc1.png, 09_step05_copilot_signed_out_pc1.png

### 6. Device Manager and drivers

I opened Device Manager from the power user menu, opened the Driver tab of the network adapter and ran two read only commands.

Observed:

1. At 14:20 Device Manager lists the display adapter as VirtualBox Graphics Adapter (WDDM). Network adapters holds the Intel PRO/1000 MT Desktop Adapter and eight WAN Miniport entries (IKEv2, IP, IPv6, L2TP, Network Monitor, PPPOE, PPTP and SSTP). I see no yellow triangle in the part of the list that is visible, and the top of the list is scrolled out of view.
2. At 14:21 the Driver tab reads Driver Provider Microsoft, Driver Date 2010/03/23, Driver Version 8.4.13.0 and Digital Signer Microsoft Windows. Roll Back Driver is greyed out. I touched none of the buttons.
3. `Get-PnpDevice -PresentOnly | Where-Object Status -ne 'OK'` printed nothing, so no present device has a problem status.
4. `Get-CimInstance Win32_PnPSignedDriver` for the PRO/1000 adapter printed DriverVersion 8.4.13.0 and Manufacturer Intel. These two outputs are text only.

![Device Manager](evidence/09_step06_device_manager_pc1.png)

![The driver tab of the network adapter](evidence/09_step06_network_driver_pc1.png)

Evidence: 09_step06_device_manager_pc1.png, 09_step06_network_driver_pc1.png

### 7. Task Manager and startup items

I opened Task Manager, sorted by memory, read the Performance and Startup apps tabs, opened the end task menu for Notepad and ran two commands.

Observed:

1. At 14:40 the Processes tab shows CPU 5%, Memory 67%, Disk 1% and Network 0%, sorted by Memory. The top entries are Antimalware Service Executable (156,0 MB), Windows Explorer (65,3 MB), Service Host: SysMain (51,0 MB), Task Manager (44,2 MB) and Windows Widgets (40,6 MB).
2. At 14:41 the Performance tab shows Memory 2,7 of 4,0 GB (68%), Available 1,3 GB, Committed 2,4 of 5,4 GB and Cached 1,3 GB. Disk 0 (C:) reads HDD (SATA) at 0% and Ethernet reads 0 Kbps.
3. At 14:42 Startup apps shows Last BIOS time 1.4 seconds. Enabled: msedge.exe (High), OneDrive.exe (High), SecurityHealthSystray.exe (Medium) and VBoxTray.exe (Low). Disabled: Microsoft 365 Copilot and Terminal (both None).
4. At 14:43 the right click menu for Notepad.exe offers Expand, End task, Resource values, Provide feedback, Efficiency mode, Create memory dump file, Go to details, Open file location, Search online and Properties. Notepad is listed under Apps (2) and Memory reads 71% in that picture. I ended Notepad with End task and saw the Performance tab change. I did not capture what changed.
5. The command `Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5` printed explorer (372 MB), MsMpEng (304 MB), Taskmgr (137 MB), StartMenuExperienceHost (124 MB) and dwm (121 MB). Task Manager and PowerShell give different numbers for the same process, such as 156 MB and 304 MB for the Defender engine.
6. `Get-CimInstance Win32_StartupCommand` printed OneDriveSetup (twice), OneDrive, MicrosoftEdgeAutoLaunch, SecurityHealth and VBoxTray. These two outputs are text only.

![Task Manager processes](evidence/09_step07_task_manager_processes_pc1.png)

![Task Manager performance](evidence/09_step07_task_manager_performance_pc1.png)

![Startup apps](evidence/09_step07_startup_apps_pc1.png)

![The end task menu](evidence/09_step07_end_task_menu_pc1.png)

Evidence: 09_step07_task_manager_processes_pc1.png, 09_step07_task_manager_performance_pc1.png, 09_step07_startup_apps_pc1.png, 09_step07_end_task_menu_pc1.png

### 8. Services and system utilities

I opened `services.msc`, the properties of the DHCP Client, `msinfo32` and Event Viewer, and read six services with PowerShell. I stopped nothing.

Observed:

1. At 14:58 the Services list has the columns Name, Description, Status, Startup Type and Log On As. Startup Type shows Manual, Disabled and Automatic in full, and also Manual (Trig..., Automatic (T... and Automatic (D... cut off by the column width. I read those as Trigger Start and Delayed Start.
2. At 14:58 DHCP Client has Service name Dhcp, Startup type Automatic and Service status Running. The path to the executable is `C:\WINDOWS\system32\svchost.exe -k LocalServiceNetworkRestricted -p`.
3. `Get-Service Dhcp, Dnscache, W32Time, Spooler, wuauserv, WinDefend` printed Dhcp Running Automatic, Dnscache Running Automatic, Spooler Running Automatic, W32Time Running Manual, WinDefend Running Automatic and wuauserv Stopped Manual. This output is text only.
4. At 15:00 System Information shows OS Name Microsoft Windows 11 Pro, Version 10.0.26300 Build 26300, System Name UMNGA-PC1, System Manufacturer innotek GmbH, System Model VirtualBox, Processor 2 Core(s) and 2 Logical Processors, BIOS Version innotek GmbH VirtualBox dated 2006/12/01, BIOS Mode UEFI and Secure Boot State On. PCR7 Configuration reads Elevation Required to View.
5. At 15:03 the System log in Event Viewer holds 808 events. The newest are Information entries from Kernel-Power, GroupPolicy and Kernel-General. The newest Errors are DistributedCOM event 10001, at 13:33:52 and 13:33:53. I did not read their text. The open event is Kernel-Power 566, "The system session has transitioned from 13 to 15", reason InputHid.

![The Services list](evidence/09_step08_services_list_pc1.png)

![Properties of the DHCP Client](evidence/09_step08_service_properties_pc1.png)

![System Information](evidence/09_step08_msinfo32_pc1.png)

![The System log](evidence/09_step08_event_viewer_pc1.png)

Evidence: 09_step08_services_list_pc1.png, 09_step08_service_properties_pc1.png, 09_step08_msinfo32_pc1.png, 09_step08_event_viewer_pc1.png

### 9. Command Prompt and PowerShell

I ran the same kind of checks in a Command Prompt tab and in an administrator PowerShell tab of Windows Terminal.

Observed:

1. At 15:08 Command Prompt prints UMNGA-PC1 for `hostname` and `umnga-pc1\labadmin` for `whoami`. `ipconfig` shows DNS suffix umnga.local, IPv4 192.168.20.101, mask 255.255.255.0 and an empty default gateway. `ping -n 2 192.168.20.10` gets 2 replies out of 2, with 0% loss and TTL=128.
2. I ran `nslookup umnga.local` after the ping and it returned 192.168.20.10. The picture does not show it, because the capture ends after the ping statistics.
3. At 15:10 the PowerShell tab is titled Administrator: Windows PowerShell, and the Command Prompt tab is not. Both sit in `C:\Users\labadmin`. `Get-Command -Noun Service` lists Get, New, Restart, Resume, Set, Start, Stop and Suspend, version 3.1.0.0. `Get-Service | Where-Object Status -eq 'Stopped' | Measure-Object` prints Count 173.
4. At 15:11 `Resolve-DnsName intranet` returns the CNAME intranet.umnga.local to UMNGA-SVR1.umnga.local and then the A record 192.168.20.11. `Get-WinEvent -LogName System -MaxEvents 5` lists Kernel-Power 566 at 14:57:17 and 14:51:51, GroupPolicy 1500 at 14:46:29, Kernel-General 16 at 14:42:39 and Kernel-Power 566 at 14:39:53. These are the same rows that Event Viewer showed.

![Command Prompt](evidence/09_step09_cmd_pc1.png)

![PowerShell, first part](evidence/09_step09_powershell_pc1.png)

![PowerShell, second part](evidence/09_step09_powershell_pc1_b.png)

Evidence: 09_step09_cmd_pc1.png, 09_step09_powershell_pc1.png, 09_step09_powershell_pc1_b.png

## Verification

1. The network settings agree across sources. Settings, the classic IPv4 dialog and `Get-NetIPInterface` all show that DHCP is on. Settings and `ipconfig` both show 192.168.20.101 and the suffix umnga.local, and Settings shows DNS 192.168.20.10.
2. The PC reaches the domain controller (ping 2 of 2) and resolves the intranet alias to UMNGA-SVR1.
3. The time source is UMNGA-DC1.umnga.local and the time zone is South Africa Standard Time.
4. The driver of the network adapter is the same in Settings, in the Driver tab and in PowerShell: version 8.4.13.0, dated 2010/03/23. No present device has a problem status.
5. Task Manager and PowerShell name some of the same busy processes (the Defender engine, Windows Explorer and Task Manager itself), but the memory figures and the order differ, because the two tools count memory differently. The startup items in Task Manager (Edge, OneDrive, Security Health, VBoxTray) also appear in the `Win32_StartupCommand` list.
6. The services DHCP Client, DNS Client, Print Spooler, Windows Time and Microsoft Defender Antivirus Service are Running, and Windows Update is Stopped, in a PC with no internet.
7. The graphical Event Viewer and `Get-WinEvent` list the same System events.

## Limitations

1. Everything was done as labadmin, a local administrator. I did not test any tool as a standard user, as a domain user or as the helpdesk account tauk.
2. I only looked. I did not stop a service, change a driver, disable a startup item or repair a fault, so the toolkit shows what normal looks like and not how a broken PC behaves. The one process I ended was Notepad.
3. The Edge cache was under 1 MB, so the clear cannot be shown to work. Edge sync and Copilot with an account were not tested, and I do not know what Copilot's error code 13 means.
4. The Windows Security icon warning is unread. I do not know why Windows Security needs action, and the first hidden icon and the cloud icon in the tray are unidentified. The cloud icon is probably OneDrive, because OneDrive starts with Windows, but I did not check.
5. The Quick Settings picture is the second page and does not show the network tile. The Device Manager picture starts mid list. The Snipping Tool picture is the capture toolbar and not the editor. The Control Panel window picture is Category view.
6. The DistributedCOM 10001 errors were not read, and Kernel-Power, Kernel-General and GroupPolicy events were not explained.
7. The `nslookup` result, the end task result and the Clear now click are not in any picture. The PowerShell outputs were copied from the terminal as text and are not stored as files.
8. The VirtualBox Guest Additions look to be installed, because of VBoxTray and the VirtualBox Graphics Adapter (WDDM), but I did not check Installed apps, and I have no record of installing them.
9. Windows Update shows Up to date with no internet and the service is stopped. I did not check for updates and I make no claim about them.
10. The disk shows as HDD (SATA), the BIOS as VirtualBox and the processor as that of the host laptop. A physical PC would show different hardware, so Device Manager and System Information show the flow and not real hardware.
11. Printing, OneDrive, Group Policy on the client and Remote Desktop were not tested.
12. The Run box commands marked Listed in the toolkit were not opened.

## Files

1. [Helpdesk toolkit](Helpdesk%20toolkit.md)
2. [Captions](evidence/Captions.md)
3. [Troubleshooting log](Troubleshooting%20log.md)
4. [Naming and IP standard](../docs/Naming%20and%20IP%20standard.md)

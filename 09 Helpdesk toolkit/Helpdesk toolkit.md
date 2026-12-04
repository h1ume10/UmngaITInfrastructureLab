# Umnga Windows 11 Helpdesk Toolkit

Umnga Local Municipality, ICT. Tested on UMNGA-PC1 on 4 December 2026 in the lab domain umnga.local, signed in as the local administrator labadmin. Each entry is marked Proved (seen on UMNGA-PC1, with a picture in the [project README](README.md)) or Listed (named for completeness, not opened). All names are invented.

## Before you start

1. Look first, change nothing. Every tool below can be opened and read without changing the PC. The buttons that change things (Update driver, Disable device, Stop, Disable, End task on a system process) were not pressed in this project.
2. Know whether the window is elevated. Device Manager, services and some commands need an administrator window. Proved: `w32tm /query /source` printed "Access is denied. (0x80070005)" in a window that was not running as administrator, and printed UMNGA-DC1.umnga.local in an administrator window. The folder in the prompt does not tell you. The title bar of the terminal tab reads "Administrator:" in an elevated window, and the tab shows a shield.
3. Quote the tool when you give a number. Task Manager showed 156,0 MB for the Defender engine and `Get-Process` showed 304 MB for the same program. Both are right, because they count memory differently. Write down which tool the number came from.
4. A stopped service is not always a fault. See the service table below.

## What a healthy UMNGA-PC1 looks like

| Item | Value seen | Where it was read |
|---|---|---|
| Name | UMNGA-PC1, full name UMNGA-PC1.umnga.local | Settings, System, About |
| Edition | Windows 11 Pro, version 10.0.26300, build 26300 | System Information |
| Hardware | VirtualBox, UEFI, Secure Boot On, 2 cores, about 4 GB memory | System Information, About |
| Address | 192.168.20.101 by DHCP, mask 255.255.255.0 | Settings Ethernet, `ipconfig` |
| DNS | 192.168.20.10, suffix umnga.local | Settings Ethernet, `ipconfig` |
| Gateway | None, by design on UmngaNet | `ipconfig` |
| Link | 1000/1000 Mbps, Intel PRO/1000 MT Desktop Adapter | Settings Ethernet |
| DHCP on the adapter | Automatic for address and DNS | Settings, classic IPv4 dialog, `Get-NetIPInterface` |
| Reaches the domain controller | 2 of 2 replies, TTL=128 | `ping -n 2 192.168.20.10` |
| Intranet name | intranet.umnga.local is a CNAME to UMNGA-SVR1.umnga.local, address 192.168.20.11 | `Resolve-DnsName intranet` |
| Time source | UMNGA-DC1.umnga.local | `w32tm /query /source`, administrator window |
| Time zone | South Africa Standard Time, UTC+02:00 | Settings, `Get-TimeZone` |
| Network driver | Provider Microsoft, 8.4.13.0, dated 2010/03/23, Roll Back Driver greyed out | Device Manager, Driver tab |
| Devices with a problem | None | `Get-PnpDevice -PresentOnly \| Where-Object Status -ne 'OK'` printed nothing |
| Load at rest | CPU 5%, memory 67% to 68% of 4,0 GB, disk 1%, network 0 | Task Manager |
| Biggest memory user | Antimalware Service Executable (the Defender engine) | Task Manager |
| Startup apps enabled | msedge.exe (High), OneDrive.exe (High), SecurityHealthSystray.exe (Medium), VBoxTray.exe (Low) | Task Manager, Startup apps |
| System log | 808 events at 15:03. Newest are Information events | Event Viewer |
| Stopped services | 173 | `Get-Service \| Where-Object Status -eq 'Stopped' \| Measure-Object` |

The network section of this table is Windows 11 reading UmngaNet. A PC on another network will show other values.

### Services seen

| Service | Name | Status | Startup type |
|---|---|---|---|
| DHCP Client | Dhcp | Running | Automatic |
| DNS Client | Dnscache | Running | Automatic |
| Print Spooler | Spooler | Running | Automatic |
| Windows Time | W32Time | Running | Manual |
| Microsoft Defender Antivirus Service | WinDefend | Running | Automatic |
| Windows Update | wuauserv | Stopped | Manual |

Windows Update is stopped and set to Manual on a PC that is working normally. A service with a Manual startup type runs when something asks for it, so Stopped alone is not a fault. A Stopped service with Automatic is worth a look.

## Ticket guide

Each guide gives the order in which to look. It does not say what the fix is, because nothing was broken in this project.

### 1. "My internet is down"

1. Look at the tray icon and at Settings, Home. Proved: on UmngaNet the tray shows the no internet icon and Settings Home reads "Ethernet, No internet", because the lab has no internet. The intranet and the domain still work.
2. Check the address. Settings, Network & internet, Ethernet shows IP assignment, DNS assignment, the IPv4 address and the DNS servers. Proved. `ipconfig` shows the same. An address that does not begin 192.168.20 on this network, or a missing address, points to DHCP.
3. Check that the PC reaches the domain controller: `ping -n 2 192.168.20.10`. Proved, 2 of 2 replies.
4. Check names: `Resolve-DnsName intranet`. Proved, answers with the CNAME and 192.168.20.11. Then open `http://intranet` in Edge. Proved, the page Umnga ICT Intranet loads and is marked Not secure because it uses HTTP.
5. The classic adapter dialog (`ncpa.cpl`, then the adapter, then Internet Protocol Version 4) shows whether the address and DNS are automatic. Proved. Cancel it when done.

### 2. "The PC is slow"

1. Open Task Manager (it is in the Win+X menu). Proved. On the Processes tab click the Memory column. At rest on this PC the Defender engine is at the top.
2. Open the Performance tab for Memory and Disk. Proved: 2,7 of 4,0 GB in use, 1,3 GB available, disk 0%.
3. Open Startup apps and read the Startup impact column. Proved. Four items are enabled. Disabling one was not tested.
4. To close a stuck user program, right click it and choose End task. Proved on Notepad. Do not end a service host or a system process.
5. Compare with the healthy table. This PC sits at 67% memory when idle because it has only 4 GB, so a number near that is not a fault.

### 3. "A device does not work"

1. Open Device Manager (it is in the Win+X menu). Proved. Look for a yellow triangle or a down arrow on a device. None was seen in the visible part of the list, and the top of the list was scrolled out of view.
2. Open the device, then the Driver tab. Proved for the network adapter: provider, date and version are listed, and Roll Back Driver is greyed out because there is no earlier driver.
3. In PowerShell, `Get-PnpDevice -PresentOnly | Where-Object Status -ne 'OK'` lists devices with a problem. Proved: it printed nothing.
4. Update driver, Roll Back Driver, Disable Device and Uninstall Device are on the same tab. Listed. They were not pressed.

### 4. "A service is stopped"

1. Open `services.msc`. Proved. The list shows Status and Startup Type.
2. Open the properties of the service. Proved for DHCP Client: service name Dhcp, startup type Automatic, status Running, and the path to the executable.
3. In PowerShell, `Get-Service Dhcp, Dnscache, W32Time, Spooler, wuauserv, WinDefend` prints status and name in one table. Proved.
4. `Get-Command -Noun Service` lists Get, New, Restart, Resume, Set, Start, Stop and Suspend. Proved. Running `Start-Service` or `Restart-Service` was not tested.

### 5. "A web page looks old or wrong"

1. In Edge open `edge://settings/clearBrowserData`. Proved. The Delete browsing data window offers a time range and the items to clear.
2. Choose All time with only Cached images and files ticked, then Clear now. Proved that the window opens and that the clear was clicked. The cache was under 1 MB before and after, so the picture does not show an effect.
3. Edge is signed out on this PC. The profile panel offers Sign in with Microsoft. Proved. Sync was not tested.

### 6. "I cannot open a share" or "my password is refused"

1. Proved: a local account opening a share on a domain server gets the window Enter network credentials with Domain: UMNGA, not an access denied message. This is what a local account is expected to get. I did not test the same share with a domain account from this PC in this project.
2. The time of a domain PC comes from the domain controller. Proved: `w32tm /query /source` printed UMNGA-DC1.umnga.local. Kerberos refuses a clock that is more than 5 minutes out. That limit is general knowledge and was not tested here.
3. Check the time zone with `Get-TimeZone`. Proved: South Africa Standard Time.

### 7. "What PC is this?" and "What happened?"

1. Settings, System, About shows the device name, full device name, processor and installed RAM. Proved.
2. `msinfo32` shows the edition, build, system model, BIOS mode and Secure Boot state. Proved. PCR7 Configuration reads Elevation Required to View.
3. Event Viewer, Windows Logs, System lists events with Level, Date and Time, Source and Event ID. Proved. In PowerShell, `Get-WinEvent -LogName System -MaxEvents 5 | Format-Table TimeCreated, Id, ProviderName -AutoSize` lists the same newest events. Proved: Kernel-Power 566, GroupPolicy 1500 and Kernel-General 16 appeared in both.

## Run box and shortcut reference

Open the Run box with Win+R or with the Win+X menu. The menu also lists Installed apps, Mobility Center, Power Options, Event Viewer, System, Device Manager, Network Connections, Disk Management, Computer Management, Terminal, Terminal (Admin), Task Manager, Settings, File Explorer, Search and Shut down or sign out.

| Open | Command or keys | Status |
|---|---|---|
| Power user menu | Right click Start, or Win+X | Proved |
| Settings | Win+X, Settings | Proved |
| Control Panel | Start search for control panel, opens in Category view | Proved |
| Network adapters, classic | `ncpa.cpl` | Proved |
| Services | `services.msc` | Proved |
| System Information | `msinfo32` | Proved |
| Device Manager | Win+X, Device Manager | Proved |
| Event Viewer | Win+X, Event Viewer | Proved |
| Task Manager | Win+X, Task Manager | Proved |
| Terminal (Admin) | Win+X, Terminal (Admin). The tab reads Administrator: Windows PowerShell | Proved |
| Snap two windows | Win+Left Arrow and Win+Right Arrow | Proved |
| Capture toolbar | Win+Shift+S | Proved, the toolbar only |
| Edge clear data | `edge://settings/clearBrowserData` | Proved |
| System properties and rename or join | `sysdm.cpl` | Proved in project 08 |
| Windows version | `winver` | Proved in project 08 |
| Disk Management | `diskmgmt.msc` | Listed |
| Computer Management | `compmgmt.msc` | Listed |
| Programs and Features | `appwiz.cpl` | Listed |
| Performance Monitor | `perfmon` | Listed |
| Resource Monitor | `resmon` | Listed |
| Local Group Policy Editor | `gpedit.msc` | Listed. It is not in Windows 11 Home |
| Task Manager by keys | Ctrl+Shift+Esc | Listed |

File Explorer options that were turned on and are now shown: File name extensions and Hidden items, under View, Show. Proved. Turn them on when you look for a file with a wrong extension.

## Open items found on UMNGA-PC1

1. Medium: the Windows Security icon in the tray carries a warning mark. The warning was not read, so the cause is not known. Recommended: open Windows Security and read what it asks for, then record it. It is a task for Stage 11.
2. Low: the first icon in the hidden icons flyout was not identified, and nor was the cloud icon with a slash in the tray. The cloud icon is probably OneDrive, but that was not checked.
3. Low: the System log holds Error events from DistributedCOM, event 10001, at 13:33:52 and 13:33:53. They were not read.
4. Low: Windows Update reads Up to date, but the PC has no internet and the Windows Update service is stopped. The status was not checked and no claim is made about updates.
5. Low: the Microsoft 365 Copilot app opens with "Sorry, we ran into a problem loading this app" and Error code 13, because it needs an account and an internet connection. The meaning of the code was not looked up.

## Not covered

1. A standard user or a domain user at the helpdesk desk. Every tool was used as a local administrator.
2. A broken PC. Nothing was stopped, disabled or repaired.
3. Printing, OneDrive, Group Policy on the client, Remote Desktop and Remote Assistance.
4. Windows Update, with the internet. Copilot and Edge sync with an account.
5. A physical PC. The hardware in these pictures is a VirtualBox machine with an HDD (SATA) disk.
6. The Listed rows in the shortcut table.

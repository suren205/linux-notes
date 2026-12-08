# Week 11 – Month 3 Project: KumarCorp Storage Upgrade 🏆

## The request
📞 *"The IT team needs a safe project folder. If a disk dies, work must continue. If someone deletes a file, we must get it back. And backups must run automatically every night."*

## Lab
- **DC01** – Domain Controller + storage server: mirror **F:** (Storage Spaces, RAID 1), backup disk **E:**
- **CLIENT01** – user Ram (IT group) works on `\\dc01\Projects`

## Task 1 – Health check before any change 🩺
```powershell
# Laptop (SUREN)
Get-Volume -DriveLetter D | Select-Object DriveLetter, @{n='FreeGB';e={[math]::Round($_.SizeRemaining/1GB,1)}}
Get-VMSnapshot -VMName DC01, CLIENT01          # should be empty
# DC01
Get-VirtualDisk | Select-Object FriendlyName, HealthStatus, OperationalStatus   # Healthy / OK
Get-IscsiServerTarget | Select-Object TargetName, Status                        # Connected
```

## Task 2 – Projects share on the mirror, IT only (PowerShell, no GUI) 📁
```powershell
New-Item -Path F:\Shares\Projects -ItemType Directory
"IT project plan 2027" | Out-File F:\Shares\Projects\plan.txt
New-SmbShare -Name Projects -Path F:\Shares\Projects -FullAccess Everyone
icacls F:\Shares\Projects /inheritance:r /grant "Administrators:(OI)(CI)F" "SYSTEM:(OI)(CI)F" "KUMAR\IT:(OI)(CI)M"
(Get-Acl F:\Shares\Projects).Access | Select-Object IdentityReference, FileSystemRights
```
| icacls part | Meaning |
|---|---|
| `/inheritance:r` | remove inherited permissions |
| `F` / `M` | Full Control / Modify (least privilege) |
| `(OI)(CI)` | also for files and subfolders inside |

Result: SYSTEM + Administrators = Full Control, **KUMAR\IT = Modify**, no Users. 🔒

## Task 3 – Automatic nightly backup with Task Scheduler 🌙
```powershell
$action  = New-ScheduledTaskAction -Execute "wbadmin.exe" -Argument "start backup -backupTarget:E: -include:C:\Shares,F:\Shares -quiet"
$trigger = New-ScheduledTaskTrigger -Daily -At 2am
Register-ScheduledTask -TaskName "Nightly-Shares-Backup" -Action $action -Trigger $trigger -User "SYSTEM" -RunLevel Highest

Start-ScheduledTask -TaskName "Nightly-Shares-Backup"      # test it now!
Get-ScheduledTaskInfo -TaskName "Nightly-Shares-Backup" | Select-Object LastRunTime, LastTaskResult, NextRunTime
wbadmin get versions -backupTarget:E:
```
| LastTaskResult | Meaning |
|---|---|
| `0` | finished OK ✅ |
| `267009` | still running 🏃 |
| other | error ❌ |

- A new backup version appeared (12/8/2026 1:59 PM). Next run: every night at 2:00 AM.
- The *Version identifier* uses **UTC** (04:59 = 13:59 in Japan).
- An automatic backup you never tested may be silently broken. Always run it once by hand.

## Task 4 – Failure test 1: a mirror disk dies 💀
1. Ram (CLIENT01) opened `\\dc01\Projects\plan.txt` ✅
2. Laptop: pulled out **Mirror1** while DC01 was running
   ```powershell
   Get-VMHardDiskDrive -VMName DC01 | Where-Object Path -like "*Mirror1*" | Remove-VMHardDiskDrive
   ```
3. Ram could still **open and save** plan.txt. He noticed nothing. 🪞
4. DC01: `Get-VirtualDisk` → **Warning / Degraded** 🚨
5. Replaced the disk and repaired → **Healthy / OK** ✅

Lesson: a broken mirror is **silent** for users. Only the admin sees it, so it must be monitored.

## Task 5 – Failure test 2: a file is deleted 🗑️
1. Ram deleted plan.txt on the share. It was deleted **permanently** (network shares have no Recycle Bin) and from **both** mirror disks.
2. DC01: **Windows Server Backup → Recover** → 12/8/2026 1:59 PM → Files and folders → `F:\Shares\Projects\plan.txt` → Original location ✅
3. plan.txt came back, but **without Ram's new line**, because he typed it **after** the 1:59 PM backup.

| Time | Event |
|---|---|
| 1:59 PM | backup taken |
| ~2:20 PM | Ram added a line |
| 2:26 PM | Ram deleted the file |
| 2:30 PM | restored from the 1:59 PM backup → new line lost |

**RPO (Recovery Point Objective)** = how much recent work you can afford to lose. Nightly backup → up to 1 day lost. More important data → back up more often.

---

## 📕 Runbook – what to do when things break

### 🚨 1. Mirror shows "Warning / Degraded"
**Meaning:** one disk died. Users can still work, but there is **no second copy**. Fix it today.
1. Check: `Get-VirtualDisk | Select-Object FriendlyName, HealthStatus, OperationalStatus`
2. Find the bad disk: `Get-PhysicalDisk | Select-Object FriendlyName, HealthStatus, OperationalStatus`
3. Replace the disk (lab: `Add-VMHardDiskDrive -VMName DC01 -Path <disk>.vhdx`)
4. Repair: `Repair-VirtualDisk -FriendlyName MirrorDisk`
5. Wait, then check again → **Healthy / OK**. If still Warning after a few minutes, check `Get-StorageJob`.

### 🗑️ 2. A user deleted a file on a share
**Meaning:** the file is gone from both mirror disks. Restore it from backup.
1. Ask the user: **which file**, **which folder**, and **when** it was last OK.
2. List backups: `wbadmin get versions -backupTarget:E:`
3. **Windows Server Backup → Recover** → choose the newest backup **before** the deletion → Files and folders → pick the file → Original location (or another folder if the user wants to compare).
4. Tell the user that changes made **after** that backup are lost.

### 🌙 3. The nightly backup did not run / failed
1. Check: `Get-ScheduledTaskInfo -TaskName "Nightly-Shares-Backup" | Select-Object LastRunTime, LastTaskResult, NextRunTime`
2. `LastTaskResult` not 0? Check free space on E: (`Get-Volume -DriveLetter E`) and the logs: **Event Viewer → Applications and Services Logs → Microsoft → Windows → Backup**.
3. Run it by hand: `Start-ScheduledTask -TaskName "Nightly-Shares-Backup"`
4. Confirm a new version: `wbadmin get versions -backupTarget:E:`

**Before any fix:** run `hostname` ⚠️ and, for risky changes, make one checkpoint (and delete it afterwards).

---

## Key ideas
- **Check first** (health check) before any change.
- **RAID keeps you working; backup takes you back in time.** You need both.
- Automate backups (Task Scheduler) **and test them**.
- **RPO** decides how often to back up.
- Write a **runbook** so the team can fix problems without you.

## In my own words
This was my Month 3 project. I built a safe Projects share for the IT team on my mirror, using only PowerShell, and set up an automatic backup that runs every night.
Then I broke things on purpose. When a disk died, Ram kept working and didn't notice; I saw the warning and repaired the mirror. When Ram deleted a file, the mirror couldn't help, but my backup could.
The surprise was that Ram's newest line was missing after the restore, which taught me what RPO means.
Finally I wrote a runbook, so anyone on the team can fix these problems at 3 AM.

**Month 3 (Virtualization & Storage) – project complete 🎓**

# Week 10 – Advanced Hyper-V: Checkpoints, Export/Import & Templates

## Lab
- **SUREN** – Windows 11 laptop, Hyper-V host (16 GB RAM, D: for VMs)
- **DC01** – now uses **Dynamic Memory** (1–2 GB)
- **CLIENT01** – Dynamic Memory (1–4 GB)

## 0. Fixing "Unable to allocate 2048 MB of RAM"
The laptop didn't have 2 GB free for DC01.
```powershell
[math]::Round((Get-CimInstance Win32_OperatingSystem).FreePhysicalMemory/1MB,1)   # free GB
wsl --shutdown                                                                     # free RAM
Set-VMMemory -VMName DC01 -DynamicMemoryEnabled $true -StartupBytes 1GB -MinimumBytes 1GB -MaximumBytes 2GB
Start-VM -Name DC01
```
Dynamic Memory: the VM starts small and grows only when it needs more. Later `Get-VM` showed DC01 had grown to 2048 MB by itself.

Typo of the day: `Start -VM` (space) → PowerShell ran `Start-Process`. It must be `Start-VM` (one word with a dash).

## 1. Checkpoints the right way 📸
A checkpoint is a **short undo button**, not a backup.

| ✅ Do | ❌ Don't |
|---|---|
| one checkpoint right before a risky change | many checkpoints "just in case" |
| delete it when the change works | keep it for weeks (disk-full incident!) |

```powershell
Checkpoint-VM -Name CLIENT01 -SnapshotName "Before-Test"     # 1. save
# on CLIENT01: "Oops, a bad change!" | Out-File $env:USERPROFILE\Desktop\bad.txt
Restore-VMSnapshot -VMName CLIENT01 -Name "Before-Test" -Confirm:$false   # 2. undo → bad.txt gone
Remove-VMSnapshot -VMName CLIENT01 -Name "Before-Test"       # 3. clean up
Get-VMSnapshot -VMName CLIENT01                              # empty ✅
```

## 2. Export & Import 📦
Move a VM to new hardware, or keep a full copy of it.
```powershell
New-VM -Name TestVM -Generation 2 -MemoryStartupBytes 512MB -NewVHDPath D:\VMs\Disks\TestVM.vhdx -NewVHDSizeBytes 1GB -SwitchName LabSwitch
Export-VM -Name TestVM -Path D:\VMs\Export          # folders: Snapshots, Virtual Hard Disks, Virtual Machines
Remove-VM -Name TestVM -Force                        # "disaster": the VM is gone
$vmcx = (Get-ChildItem "D:\VMs\Export\TestVM\Virtual Machines\*.vmcx").FullName
Import-VM -Path $vmcx -Copy -GenerateNewId -VirtualMachinePath D:\VMs\Imported -VhdDestinationPath D:\VMs\Imported\Disks
Get-VM                                               # TestVM is back ✅
```
| Part | Meaning |
|---|---|
| `.vmcx` | the VM's settings file |
| `-Copy` | copy the files, keep the export safe |
| `-GenerateNewId` | give it a new ID, like a brand-new VM |

⚠️ **`Remove-VM` does NOT delete the disk file.** `Test-Path D:\VMs\Disks\TestVM.vhdx` was still `True`. Forgotten disks fill the drive, so clean up.

## 3. VM templates 🧬
**Golden image:** install Windows once → **Sysprep** (removes the name and ID/SID) → save the disk as a read-only template → new servers in minutes.

- Without Sysprep, every copy has the same ID → problems in a domain.
- 🛑 Never Sysprep DC01 or CLIENT01.

**Differencing disks:** a child disk stores only the changes; the parent stays the same.
```powershell
New-VHD -Path D:\VMs\Template\Parent.vhdx -SizeBytes 2GB -Dynamic
New-VHD -Path D:\VMs\Template\Child1.vhdx -ParentPath D:\VMs\Template\Parent.vhdx -Differencing
New-VHD -Path D:\VMs\Template\Child2.vhdx -ParentPath D:\VMs\Template\Parent.vhdx -Differencing
Get-VHD D:\VMs\Template\Child1.vhdx | Select-Object Path, VhdType, ParentPath   # Differencing → Parent.vhdx
Set-ItemProperty -Path D:\VMs\Template\Parent.vhdx -Name IsReadOnly -Value $true
```
| | Without template | With differencing disks |
|---|---|---|
| 5 servers (15 GB Windows each) | ~75 GB | ~15 GB parent + ~5 GB changes = ~20 GB |

⚠️ Never change or delete the parent, or every child breaks.

## Key ideas
- Checkpoint = short undo: **save → change → undo → delete**.
- Export/Import moves whole VMs. `Remove-VM` keeps the disk file.
- Templates = golden image + Sysprep. Differencing disks save space.
- Dynamic Memory helps a small laptop run more VMs.
- Check free space (`Get-Volume`) and free RAM before big work.

## In my own words
This week I used Hyper-V like a real admin. I saved CLIENT01 with a checkpoint, made a bad change, went back in time, and then deleted the checkpoint so it can't fill my disk again.
I exported a test VM, deleted it, and imported it back, and I learned that deleting a VM leaves its disk file behind.
I also learned how companies build many servers quickly with a Sysprep'd golden image and differencing disks.
And I fixed the "not enough RAM" problem for good by giving DC01 Dynamic Memory.

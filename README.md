# SharePod on modern Windows (config fix)

A one-file fix that lets the classic **SharePod 3.x** iPod manager (the 2010-era build made for Windows XP/7) start on Windows 10, Windows 11 and Windows Server 2019/2022.

This repository contains **only a configuration file and instructions**. It does **not** include SharePod or any part of it, and it does not modify SharePod in any way. You need your own copy of SharePod.

## Compatible version

| SharePod version | File | Size | SHA-256 | Needs this fix? |
|---|---|---|---|---|
| **3.9.6** (x86, .NET 2.0, July 17 2010) | `SharePod.exe` | 5,470,720 bytes | `CD81D8CF4CD6C50E8524B59AB524065983579C73E56721E496C16064492FDCBC` | Yes, tested and confirmed |
| 4.2.0.0 (Macroplant, 2016) | installer | n/a | n/a | No, it already targets .NET 4 and starts on its own |

You can check your copy in PowerShell with `Get-FileHash .\SharePod.exe`. Other 3.x builds also target .NET 2.0 and should work the same way, but only 3.9.6 has been tested.

## Why it fails

SharePod 3.x was built for the .NET Framework 2.0 runtime. Windows 10/11 and Windows Server ship with .NET Framework 4.8 but not the older 2.0/3.5 runtime, so the program exits immediately on launch (error `0x80131700`, "could not load the runtime").

## The fix

Place `SharePod.exe.config` in the **same folder** as `SharePod.exe`. It tells Windows to run SharePod on the .NET 4 runtime that's already installed, falling back to 2.0 if that's present.

1. Download [`SharePod.exe.config`](SharePod.exe.config) from this repo.
2. Copy it next to your `SharePod.exe`. The file name must be exactly `SharePod.exe.config` (make sure Windows doesn't add `.txt`).
3. If Windows blocked the downloaded file, right-click it, choose **Properties**, and tick **Unblock**.
4. Start `SharePod.exe`.

To undo, delete `SharePod.exe.config`.

### Alternative: install .NET 3.5

Instead of the config file you can enable the old runtime from Microsoft:

- Windows 10/11: *Turn Windows features on or off*, then tick **.NET Framework 3.5**, or run `DISM /Online /Enable-Feature /FeatureName:NetFx3 /All` as administrator.
- Windows Server: `Install-WindowsFeature NET-Framework-Core` in an admin PowerShell.

## Tested

- SharePod 3.9.6 (x86, July 2010 build) on Windows Server 2022 (build 20348) with .NET Framework 4.8: launches and runs.
- iPod Classic (160 GB, disk mode).

Always back up your iPod before syncing (SharePod has a **Backup iPod** button).

## Legal

SharePod is the property of its authors (Macroplant). This project is not affiliated with, endorsed by, or supported by Macroplant or Apple. "iPod" is a trademark of Apple Inc. No SharePod binaries are distributed here; only the configuration file and documentation in this repository, which are released under the MIT License (see `LICENSE`). Use at your own risk.

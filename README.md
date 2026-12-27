# Fixing the leftover `ms-resource:DisplayName` in the Start menu (old Windows Security)

English | [繁體中文](README.zh_TW.md) | [日本語](README.ja_JP.md)

Author: Wakaba Mutsumi

Fix for a duplicate "Windows Security" entry in the Windows 11 Start menu
after upgrading from Windows 10, displayed as `ms-resource:DisplayName`
(`Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI`), where
`Remove-AppxPackage` fails with error `0x80070032`.

## Symptoms

After an upgrade from Windows 10 to Windows 11, an additional system app
named `ms-resource:DisplayName` remains in the Start menu.
Installing updates does not remove it.

Run the following command to check its AppID:

```powershell
Get-StartApps | Where-Object Name -like 'ms-resource*'
```

If the output is as follows:

```text
Name                    AppID
----                    -----
ms-resource:DisplayName Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI
```

the entry is a leftover registration of the Windows 10 Windows Security
package, `Microsoft.Windows.SecHealthUI`. The files no longer exist;
only the registration remains. The display-name resource therefore cannot
be loaded, and the raw resource string is displayed instead.

## Prerequisites

Before removing the old package, confirm that the new Windows Security
app is present and functional:

```powershell
Get-AppxPackage Microsoft.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
Get-StartApps | Where-Object Name -match 'Security'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
```

The prerequisites are met when all of the following hold:

- The new `Microsoft.SecHealthUI` exists, its InstallLocation is set,
  and a normal "Windows Security" entry is present in the Start menu.
- The old `Microsoft.Windows.SecHealthUI` has an empty InstallLocation
  and a Windows 10 version such as `10.0.19041.1023`.
- The folder `C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy`
  does not exist.

If these conditions do not hold, do not proceed. The steps below require
an administrator PowerShell. Use the old package's full name as found on
the system; the examples below use
`Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy`.

Direct removal with `Remove-AppxPackage` fails with error `0x80070032`,
because the package is a system package marked non-removable. After that
restriction is removed, removal still fails because the files are missing
and `resources.pri` cannot be read. Marking, unlocking, and reconstruction
of the missing folder and files are therefore required before removal
can complete.

## Steps

### 1. Back up the registry and mark the old package as EndOfLife / Deprovisioned

EndOfLife entries must be created under both the full package name and
the family name. If only one is created, policy blocks the removal.

```powershell
$old = 'Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy'
$fam = 'Microsoft.Windows.SecHealthUI_cw5n1h2txyewy'
$store = 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\AppxAllUserStore'
reg export 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Appx\AppxAllUserStore' "$env:USERPROFILE\Desktop\AppxAllUserStore-backup.reg" /y
New-Item "$store\Deprovisioned\$fam" -Force | Out-Null
$sids = @('S-1-5-18') + (Get-ChildItem $store | Where-Object PSChildName -like 'S-1-5-21*' | ForEach-Object PSChildName)
foreach ($sid in $sids) {
    New-Item "$store\EndOfLife\$sid\$old" -Force | Out-Null
    New-Item "$store\EndOfLife\$sid\$fam" -Force | Out-Null
}
```

### 2. Reconstruct the old package folder and files

Copy `resources.pri`, the Assets folder, and the executable from the new
package, and modify the manifest to identify as the old package.
The removal process requires these files to be readable.

```powershell
$src = (Get-AppxPackage Microsoft.SecHealthUI).InstallLocation
$dst = 'C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy'
New-Item -ItemType Directory $dst -Force | Out-Null
Copy-Item "$src\resources.pri", "$src\SecHealthUI.exe" $dst
Copy-Item "$src\Assets" $dst -Recurse -Force
[xml]$m = Get-Content "$src\AppxManifest.xml"
$m.Package.Identity.Name = 'Microsoft.Windows.SecHealthUI'
$m.Package.Identity.Publisher = 'CN=Microsoft Windows, O=Microsoft Corporation, L=Redmond, S=Washington, C=US'
$m.Package.Identity.Version = '10.0.19041.1023'
$m.Package.Identity.ProcessorArchitecture = 'neutral'
$m.Save("$dst\AppxManifest.xml")
```

After this step, the entry name reverts to "Windows Security" and
duplicates the new entry. This is expected. Proceed to the next step.

### 3. Remove the non-removable policy and uninstall the old package

```powershell
DISM /Online /Set-NonRemovableAppPolicy /PackageFamily:Microsoft.Windows.SecHealthUI_cw5n1h2txyewy /NonRemovable:0
Remove-AppxPackage -AllUsers -Package 'Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy'
```

### 4. Verification and cleanup

```powershell
Get-StartApps | Where-Object Name -match 'Security|ms-resource'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI
Remove-Item 'C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy' -Recurse -Force -ErrorAction SilentlyContinue
```

Removal is successful when the following hold:

- A single "Windows Security" entry remains in the Start menu,
  with AppID `Microsoft.SecHealthUI_8wekyb3d8bbwe!SecHealthUI`.
- `Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI` returns nothing.
- Retain `AppxAllUserStore-backup.reg` on the desktop for several days;
  delete it after confirming there are no adverse effects.

## Notes

- Remove only the old `Microsoft.Windows.SecHealthUI`.
  Do not modify the new `Microsoft.SecHealthUI`. Defender itself is unaffected.
- If the old package version differs, set `$old` and the manifest
  Version to the version found on the system.
- These steps were verified on 2026-12-27 on Windows 11
  (image version 10.0.26300). Other versions have not been tested.

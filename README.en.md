# Fixing the leftover `ms-resource:DisplayName` in the Start menu (old Windows Security)

[繁體中文](README.md) | English | [日本語](README.ja.md)

Author: Wakaba Mutsumi

## Symptoms

After upgrading from Windows 10 to Windows 11, an extra system app named
`ms-resource:DisplayName` appears in the Start menu and never goes away,
no matter how many updates you install.

Check its AppID:

```powershell
Get-StartApps | Where-Object Name -like 'ms-resource*'
```

If the result is:

```text
Name                    AppID
----                    -----
ms-resource:DisplayName Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI
```

this is a leftover registration of the old Windows 10 Windows Security package,
`Microsoft.Windows.SecHealthUI`. The files are already gone; only the
registration remains, so the display-name resource cannot be loaded and the
raw resource string is shown instead.

## Prerequisites

First confirm that the new Windows Security app exists and works, before
removing the old one:

```powershell
Get-AppxPackage Microsoft.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
Get-StartApps | Where-Object Name -match '安全性|Security'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
```

The prerequisites are met when:

- The new `Microsoft.SecHealthUI` exists, its InstallLocation has a path,
  and the Start menu has a normal "Windows Security" entry.
- The old `Microsoft.Windows.SecHealthUI` has an empty InstallLocation,
  with a version similar to `10.0.19041.1023` (a Windows 10 version).
- The folder `C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy`
  does not exist.

If this does not match your system, do not follow these steps. The steps below
require an administrator PowerShell. Use the old package's full name as found
on your system; the examples below use
`Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy`.

Running `Remove-AppxPackage` directly fails with error `0x80070032`, because
it is a system package marked non-removable; and after unlocking it, removal
still fails because the files are missing and `resources.pri` cannot be read.
So you first mark and unlock it, then fake the files back into place so the
removal process can run to completion.

## Steps

### 1. Back up the registry, and mark the old package as EndOfLife / Deprovisioned

The EndOfLife marks must be created for both the full package name and the
family name. With only one of them, removal is blocked by policy.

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

### 2. Fake the old package's folder and files back into place

Borrow `resources.pri`, the Assets folder, and the executable from the new
package, and rewrite the manifest to carry the old package's identity.
The removal process needs to read these files before it will run.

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

After this step, the Start menu entry's name turns back into
"Windows Security", duplicating the new one. That is expected; continue.

### 3. Unlock the non-removable policy and remove the old package

```powershell
DISM /Online /Set-NonRemovableAppPolicy /PackageFamily:Microsoft.Windows.SecHealthUI_cw5n1h2txyewy /NonRemovable:0
Remove-AppxPackage -AllUsers -Package 'Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy'
```

### 4. Verify and clean up

```powershell
Get-StartApps | Where-Object Name -match '安全性|ms-resource'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI
Remove-Item 'C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy' -Recurse -Force -ErrorAction SilentlyContinue
```

Success looks like:

- Only one "Windows Security" remains in the Start menu,
  with AppID `Microsoft.SecHealthUI_8wekyb3d8bbwe!SecHealthUI`.
- `Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI` returns nothing.
- Keep `AppxAllUserStore-backup.reg` on your desktop for a few days,
  then delete it if nothing breaks.

## Notes

- Only remove the old `Microsoft.Windows.SecHealthUI`.
  Do not touch the new `Microsoft.SecHealthUI`; Defender itself is unaffected.
- If your old package version differs, change `$old` and the manifest
  Version to the version you found.
- These steps were verified on 2026-12-27 on Windows 11
  (image version 10.0.26300). Other versions are untested.

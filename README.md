# 修復開始功能表殘留的 ms-resource:DisplayName（舊版 Windows 安全性）

繁體中文 | [English](README.en.md) | [日本語](README.ja.md)

作者：若葉 睦

## 症狀

從 Windows 10 升級到 Windows 11 後，開始功能表多出一條名稱為
`ms-resource:DisplayName` 的系統 App，怎麼更新都消不掉。

查它的 AppID：

```powershell
Get-StartApps | Where-Object Name -like 'ms-resource*'
```

如果結果是：

```text
Name                    AppID
----                    -----
ms-resource:DisplayName Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI
```

這是 Windows 10 的舊版 Windows 安全性套件
`Microsoft.Windows.SecHealthUI` 的註冊殘留。檔案已經不在了，
只剩註冊紀錄，所以名稱資源讀不到，顯示成資源字串。

## 前提

先確認新版 Windows 安全性正常存在，才可以移除舊的：

```powershell
Get-AppxPackage Microsoft.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
Get-StartApps | Where-Object Name -match '安全性|Security'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
```

前提成立的狀態：

- 新版 `Microsoft.SecHealthUI` 存在，InstallLocation 有路徑，
  開始功能表有正常的「Windows 安全性」。
- 舊版 `Microsoft.Windows.SecHealthUI` 的 InstallLocation 是空的，
  版本類似 `10.0.19041.1023`（Windows 10 的版本）。
- `C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy`
  資料夾不存在。

不符合就不要照做。以下步驟需要系統管理員 PowerShell。
舊套件完整名稱以你查到的為準，下面以
`Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy` 為例。

直接 `Remove-AppxPackage` 會失敗，錯誤 `0x80070032`，
因為它是系統套件、不可移除；解鎖後又會因為檔案不存在、
讀不到 `resources.pri` 而失敗。所以要先標記、解鎖，
再把檔案假造回去，移除程序才跑得完。

## 步驟

### 1. 備份登錄，並標記舊套件為 EndOfLife / Deprovisioned

EndOfLife 標記要同時建完整套件名稱和 family name 兩種，
只建一種移除會被政策擋下。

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

### 2. 把舊套件的資料夾和檔案假造回去

借新版套件的 `resources.pri`、Assets 和執行檔，
manifest 改成舊套件的身分。移除程序需要讀到這些檔案才肯跑。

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

這一步之後，開始功能表那條的名稱會先變回「Windows 安全性」，
和新版重複。正常，繼續下一步。

### 3. 解鎖不可移除政策，移除舊套件

```powershell
DISM /Online /Set-NonRemovableAppPolicy /PackageFamily:Microsoft.Windows.SecHealthUI_cw5n1h2txyewy /NonRemovable:0
Remove-AppxPackage -AllUsers -Package 'Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy'
```

### 4. 驗證與收尾

```powershell
Get-StartApps | Where-Object Name -match '安全性|ms-resource'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI
Remove-Item 'C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy' -Recurse -Force -ErrorAction SilentlyContinue
```

成功狀態：

- 開始功能表只剩一個「Windows 安全性」，
  AppID 是 `Microsoft.SecHealthUI_8wekyb3d8bbwe!SecHealthUI`。
- `Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI` 沒有輸出。
- 桌面上的 `AppxAllUserStore-backup.reg` 留幾天，沒事再刪。

## 注意

- 只移除舊的 `Microsoft.Windows.SecHealthUI`，
  不要動新版 `Microsoft.SecHealthUI`，Defender 本身不受影響。
- 舊套件版本號不同時，`$old` 和 manifest 的 Version 要換成你查到的。
- 這是 2026-12-27 在 Windows 11（映像版本 10.0.26300）上實測成功的步驟，
  其他版本未驗證。

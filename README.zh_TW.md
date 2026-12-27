# 修復開始功能表殘留的 ms-resource:DisplayName（舊版 Windows 安全性）

[English](README.md) | 繁體中文 | [日本語](README.ja_JP.md)

作者：若葉 睦

本文件處理 Windows 10 升級至 Windows 11 後，開始功能表出現重複的
「Windows 安全性」項目並顯示為 `ms-resource:DisplayName`
（`Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI`）的問題；
此時 `Remove-AppxPackage` 會以錯誤 `0x80070032` 失敗。

## 症狀

Windows 10 升級至 Windows 11 後，開始功能表出現名稱為
`ms-resource:DisplayName` 的系統 App，安裝更新後仍未消失。

執行下列指令確認其 AppID：

```powershell
Get-StartApps | Where-Object Name -like 'ms-resource*'
```

結果如下時：

```text
Name                    AppID
----                    -----
ms-resource:DisplayName Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI
```

此項目為 Windows 10 舊版 Windows 安全性套件
`Microsoft.Windows.SecHealthUI` 的註冊殘留。檔案已不存在，僅剩註冊紀錄，
名稱資源無法載入，故顯示資源字串本身。

## 前提

移除舊版前，先確認新版 Windows 安全性正常存在：

```powershell
Get-AppxPackage Microsoft.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
Get-StartApps | Where-Object Name -match '安全性|Security'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
```

符合下列狀態時，前提成立：

- 新版 `Microsoft.SecHealthUI` 存在，InstallLocation 具有路徑，
  開始功能表存在正常的「Windows 安全性」。
- 舊版 `Microsoft.Windows.SecHealthUI` 的 InstallLocation 為空，
  版本為 `10.0.19041.1023` 一類的 Windows 10 版本。
- `C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy`
  資料夾不存在。

不符合上述狀態時，不要執行以下步驟。以下步驟須在系統管理員 PowerShell 中執行。
舊套件完整名稱以實際查得者為準，以下以
`Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy` 為例。

直接執行 `Remove-AppxPackage` 將失敗，錯誤為 `0x80070032`。
該套件為不可移除的系統套件；解除限制後，仍會因檔案不存在、
無法讀取 `resources.pri` 而失敗。因此須先完成標記與解除限制，
再重建缺失的資料夾與檔案，移除程序始能完成。

## 步驟

### 1. 備份登錄，並將舊套件標記為 EndOfLife / Deprovisioned

EndOfLife 標記須同時建立完整套件名稱與 family name 兩種。
僅建立一種時，移除將遭政策封鎖。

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

### 2. 重建舊套件的資料夾與檔案

使用新版套件的 `resources.pri`、Assets 與執行檔，
並將 manifest 改為舊套件的身分。移除程序須讀取這些檔案始能執行。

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

執行此步驟後，該項目名稱將恢復為「Windows 安全性」，與新版重複。
此為預期狀態，繼續執行下一步驟。

### 3. 解除不可移除政策並移除舊套件

```powershell
DISM /Online /Set-NonRemovableAppPolicy /PackageFamily:Microsoft.Windows.SecHealthUI_cw5n1h2txyewy /NonRemovable:0
Remove-AppxPackage -AllUsers -Package 'Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy'
```

### 4. 驗證與清理

```powershell
Get-StartApps | Where-Object Name -match '安全性|ms-resource'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI
Remove-Item 'C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy' -Recurse -Force -ErrorAction SilentlyContinue
```

成功時應符合下列狀態：

- 開始功能表僅剩一個「Windows 安全性」，
  AppID 是 `Microsoft.SecHealthUI_8wekyb3d8bbwe!SecHealthUI`。
- `Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI` 沒有輸出。
- 桌面上的 `AppxAllUserStore-backup.reg` 保留數日，確認無異常後再刪除。

## 注意

- 僅移除舊版 `Microsoft.Windows.SecHealthUI`，
  不要更動新版 `Microsoft.SecHealthUI`。Defender 本身不受影響。
- 舊套件版本不同時，將 `$old` 與 manifest 的 Version 改為實際查得的版本。
- 本步驟於 2026-12-27 在 Windows 11（映像版本 10.0.26300）實測成功；
  其他版本未驗證。

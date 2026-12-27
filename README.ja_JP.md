# スタートメニューに残る `ms-resource:DisplayName` の修復（旧版 Windows セキュリティ）

[English](README.md) | [繁體中文](README.zh_TW.md) | 日本語

著者：若葉 睦

本書は、Windows 10 から Windows 11 へのアップグレード後、スタートメニューに
「Windows セキュリティ」が重複して表示され、その項目名が
`ms-resource:DisplayName`
（`Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI`）となる問題の
対処法である。この状態では `Remove-AppxPackage` がエラー `0x80070032` で失敗する。

## 症状

Windows 10 から Windows 11 へのアップグレード後、スタートメニューに
`ms-resource:DisplayName` という名前のシステムアプリが表示され続ける。
更新を適用しても解消しない。

AppID は次のコマンドで確認できる：

```powershell
Get-StartApps | Where-Object Name -like 'ms-resource*'
```

次の結果が得られた場合：

```text
Name                    AppID
----                    -----
ms-resource:DisplayName Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI
```

当該項目は、Windows 10 の旧版 Windows セキュリティのパッケージ
`Microsoft.Windows.SecHealthUI` の登録情報の残存である。ファイルは既に
存在せず、登録情報のみが残っているため、表示名のリソースを読み込めず、
リソース文字列自体が表示されている。

## 前提

旧版を削除する前に、新版の Windows セキュリティが正常に存在することを
確認する。

```powershell
Get-AppxPackage Microsoft.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
Get-StartApps | Where-Object Name -match '安全性|Security'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
```

次の状態をすべて満たす場合、前提が成立する：

- 新版 `Microsoft.SecHealthUI` が存在し、InstallLocation が設定されており、
  スタートメニューに正常な「Windows セキュリティ」が存在する。
- 旧版 `Microsoft.Windows.SecHealthUI` の InstallLocation が空であり、
  バージョンが `10.0.19041.1023` のような Windows 10 のものである。
- `C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy`
  フォルダが存在しない。

条件に一致しない場合は、以下の手順を実行しない。以下の手順は
管理者として実行した PowerShell を必要とする。旧パッケージの完全名には
実際の環境で確認したものを使用する。以下では
`Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy`
を例とする。

`Remove-AppxPackage` による直接の削除は、エラー `0x80070032` で失敗する。
当該パッケージが削除不可のシステムパッケージであるためである。制限を
解除した後も、ファイルが存在せず `resources.pri` を読み込めないため、
削除は失敗する。したがって、マークと制限解除を行ったうえで、不足して
いるフォルダとファイルを再構築する必要がある。

## 手順

### 1. レジストリのバックアップと、旧パッケージへの EndOfLife / Deprovisioned マーク

EndOfLife のエントリは、完全なパッケージ名とファミリー名の両方について
作成しなければならない。一方のみでは、ポリシーにより削除がブロックされる。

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

### 2. 旧パッケージのフォルダとファイルの再構築

新版パッケージから `resources.pri`、Assets フォルダ、実行ファイルを
コピーし、マニフェストを旧パッケージの ID に書き換える。
削除処理の実行には、これらのファイルが読み取り可能であることが必要である。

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

この手順を実行すると、項目名は「Windows セキュリティ」に戻り、
新版と重複する。これは想定された状態であるため、次の手順に進む。

### 3. 削除不可ポリシーの解除と旧パッケージの削除

```powershell
DISM /Online /Set-NonRemovableAppPolicy /PackageFamily:Microsoft.Windows.SecHealthUI_cw5n1h2txyewy /NonRemovable:0
Remove-AppxPackage -AllUsers -Package 'Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy'
```

### 4. 検証とクリーンアップ

```powershell
Get-StartApps | Where-Object Name -match '安全性|ms-resource'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI
Remove-Item 'C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy' -Recurse -Force -ErrorAction SilentlyContinue
```

次の状態を満たせば、削除は成功している：

- スタートメニューに「Windows セキュリティ」が1件のみ残り、
  AppID が `Microsoft.SecHealthUI_8wekyb3d8bbwe!SecHealthUI` である。
- `Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI` の出力が無い。
- デスクトップの `AppxAllUserStore-backup.reg` は数日間保持し、
  異常がないことを確認した後に削除する。

## 注意

- 削除対象は旧版 `Microsoft.Windows.SecHealthUI` のみである。
  新版 `Microsoft.SecHealthUI` は変更しない。Defender 自体には影響しない。
- 旧パッケージのバージョンが異なる場合は、`$old` とマニフェストの
  Version を実際のバージョンに置き換える。
- 本手順は 2026-12-27 に Windows 11（イメージ バージョン 10.0.26300）で
  検証済みである。他のバージョンでは未検証である。

# スタートメニューに残る `ms-resource:DisplayName` の修復（旧版 Windows セキュリティ）

[繁體中文](README.md) | [English](README.en.md) | 日本語

著者：若葉 睦

## 症状

Windows 10 から Windows 11 にアップグレードした後、スタートメニューに
`ms-resource:DisplayName` という名前のシステムアプリが増え、
いくら更新しても消えない。

その AppID を確認する：

```powershell
Get-StartApps | Where-Object Name -like 'ms-resource*'
```

結果が次のようであれば：

```text
Name                    AppID
----                    -----
ms-resource:DisplayName Microsoft.Windows.SecHealthUI_cw5n1h2txyewy!SecHealthUI
```

これは Windows 10 の旧版 Windows セキュリティのパッケージ
`Microsoft.Windows.SecHealthUI` の登録の残骸である。ファイルはすでに無く、
登録情報だけが残っているため、表示名のリソースが読み込めず、
リソース文字列がそのまま表示されている。

## 前提

旧版を削除する前に、新版の Windows セキュリティが正常に存在することを
確認する：

```powershell
Get-AppxPackage Microsoft.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
Get-StartApps | Where-Object Name -match '安全性|Security'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI | Select-Object PackageFullName, InstallLocation, Status
```

前提が成立する状態：

- 新版 `Microsoft.SecHealthUI` が存在し、InstallLocation にパスがあり、
  スタートメニューに正常な「Windows セキュリティ」がある。
- 旧版 `Microsoft.Windows.SecHealthUI` の InstallLocation が空で、
  バージョンが `10.0.19041.1023` のような Windows 10 のものである。
- `C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy`
  フォルダが存在しない。

当てはまらなければ、この手順は実行しないこと。以下の手順には
管理者として実行した PowerShell が必要である。旧パッケージの完全名は
自分の環境で確認したものを使うこと。以下では
`Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy`
を例とする。

`Remove-AppxPackage` を直接実行するとエラー `0x80070032` で失敗する。
システムパッケージで削除不可に設定されているためである。また、
ロックを解除しても、ファイルが無く `resources.pri` が読み込めないため
削除に失敗する。そのため、まずマークとロック解除を行い、
次にファイルを偽造して戻すことで、削除処理を最後まで実行させる。

## 手順

### 1. レジストリをバックアップし、旧パッケージを EndOfLife / Deprovisioned にマークする

EndOfLife のマークは、完全なパッケージ名とファミリー名の両方で
作成する必要がある。片方だけではポリシーにブロックされて削除できない。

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

### 2. 旧パッケージのフォルダとファイルを偽造して戻す

新版パッケージの `resources.pri`、Assets フォルダ、実行ファイルを借り、
マニフェストを旧パッケージの ID に書き換える。
削除処理はこれらのファイルを読めなければ実行されない。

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

この手順の後、スタートメニューの項目名は「Windows セキュリティ」に
戻り、新版と重複する。正常なので次に進む。

### 3. 削除不可ポリシーを解除し、旧パッケージを削除する

```powershell
DISM /Online /Set-NonRemovableAppPolicy /PackageFamily:Microsoft.Windows.SecHealthUI_cw5n1h2txyewy /NonRemovable:0
Remove-AppxPackage -AllUsers -Package 'Microsoft.Windows.SecHealthUI_10.0.19041.1023_neutral__cw5n1h2txyewy'
```

### 4. 確認と後片付け

```powershell
Get-StartApps | Where-Object Name -match '安全性|ms-resource'
Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI
Remove-Item 'C:\Windows\SystemApps\Microsoft.Windows.SecHealthUI_cw5n1h2txyewy' -Recurse -Force -ErrorAction SilentlyContinue
```

成功した状態：

- スタートメニューに「Windows セキュリティ」が1つだけ残り、
  AppID が `Microsoft.SecHealthUI_8wekyb3d8bbwe!SecHealthUI` である。
- `Get-AppxPackage -AllUsers Microsoft.Windows.SecHealthUI` の出力が無い。
- デスクトップの `AppxAllUserStore-backup.reg` は数日残し、
  問題が無ければ削除する。

## 注意

- 削除するのは旧版 `Microsoft.Windows.SecHealthUI` だけである。
  新版 `Microsoft.SecHealthUI` には触らないこと。Defender 自体には影響しない。
- 旧パッケージのバージョンが異なる場合は、`$old` とマニフェストの
  Version を確認したバージョンに置き換えること。
- これは 2026-12-27 に Windows 11（イメージ バージョン 10.0.26300）で
  実測して成功した手順である。他のバージョンでは未検証。

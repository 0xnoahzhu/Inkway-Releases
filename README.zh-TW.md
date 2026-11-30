# Inkway

[English](README.md) | [简体中文](README.zh-CN.md) | **繁體中文** | [日本語](README.ja.md)

Inkway 是以 [mihomo](https://github.com/MetaCubeX/mihomo) 核心為基礎的 Windows 桌面用戶端。

本儲存庫用於發布 Inkway 的版本，應用程式內更新也從這裡取得。

## 下載

在 **[Releases](https://github.com/0xnoahzhu/Inkway-Releases/releases/latest)** 下載
`Inkway-<版本>-win-x64-setup.exe` 並執行。Inkway 會為目前使用者安裝（不需要系統管理員權限），提供「開始」功能表項目，
並可選擇登入時啟動。支援 Windows 10 2004 以上與 Windows 11（x64）。

安裝後 Inkway 會自行更新：有新版本時，「設定 › 關於 Inkway」與系統匣選單會提示，按下「更新」之前不會安裝任何東西。

## mihomo 核心

首次啟動時，Inkway 會提示從 [mihomo 發布頁](https://github.com/MetaCubeX/mihomo/releases/latest)
下載核心，之後自動保持更新。如果無法連線至 GitHub，可以自行下載 `mihomo-windows-amd64-<版本>.zip`
（較舊的 CPU 請下載 `mihomo-windows-amd64-compatible-<版本>.zip`），解壓縮後把其中的 `.exe` 放到
`%LocalAppData%\Inkway\core`。核心所在位置可在「設定 › 核心 › 版本與更新」中查看。

## 驗證下載

每個版本的 `SHA256SUMS.txt` 列出了安裝程式的 SHA-256，可在 PowerShell 中核對：

```powershell
Get-FileHash .\Inkway-0.9.2-win-x64-setup.exe -Algorithm SHA256
```

應用程式內更新在執行下載的安裝程式前，會自動驗證大小與 SHA-256。

## 更新記錄

請見 [CHANGELOG.md](CHANGELOG.md) 或各版本的發布說明。

## 回報問題

請在 [Issues](https://github.com/0xnoahzhu/Inkway-Releases/issues) 回報，並附上 Inkway 版本（設定 ›
關於 Inkway）；如果發生當機，請附上 `%LocalAppData%\Inkway\logs\crash.log`。

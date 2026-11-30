# Inkway

A Windows desktop client for the [mihomo](https://github.com/MetaCubeX/mihomo) core.

This repository hosts Inkway's **releases**; the app also updates itself from here.
[简体中文](#简体中文)

## Download

Get `Inkway-<version>-win-x64-setup.exe` from
**[Releases](https://github.com/0xnoahzhu/Inkway-Releases/releases/latest)** and run it.
Inkway installs for your account (no admin rights needed), with a Start menu entry and an optional
"start at sign-in". Windows 10 2004 or later and Windows 11, x64.

Once installed, Inkway updates itself: when a new version is out, Settings › About Inkway and the
tray menu offer it. Nothing is installed until you press Update.

## Verify a download

Each release lists the SHA-256 of its installer in `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\Inkway-0.9.2-win-x64-setup.exe -Algorithm SHA256
```

The in-app updater checks the size and SHA-256 of every download before running it.

## Changes

See [CHANGELOG.md](CHANGELOG.md) or the notes of each release.

## Issues

Report problems in [Issues](https://github.com/0xnoahzhu/Inkway-Releases/issues). Please include the
Inkway version (Settings › About Inkway) and, after a crash, `%LocalAppData%\Inkway\logs\crash.log`.

---

## 简体中文

Inkway 是基于 [mihomo](https://github.com/MetaCubeX/mihomo) 内核的 Windows 桌面客户端。本仓库用于发布
Inkway 的版本，应用内更新也从这里获取。

### 下载

在 **[Releases](https://github.com/0xnoahzhu/Inkway-Releases/releases/latest)** 下载
`Inkway-<版本>-win-x64-setup.exe` 并运行。Inkway 会为当前用户安装（无需管理员权限），提供开始菜单入口，
可选择开机启动。支持 Windows 10 2004 及以上和 Windows 11（x64）。

安装后 Inkway 会自行更新：有新版本时，“设置 › 关于 Inkway”和托盘菜单会提示，点击“更新”之前不会安装任何东西。

### 校验下载

每个版本的 `SHA256SUMS.txt` 列出了安装包的 SHA-256，可在 PowerShell 中用
`Get-FileHash <文件> -Algorithm SHA256` 核对。应用内更新在运行下载的安装包前会自动校验大小和 SHA-256。

### 反馈问题

请在 [Issues](https://github.com/0xnoahzhu/Inkway-Releases/issues) 反馈，并附上 Inkway 版本号（设置 ›
关于 Inkway）；如果发生崩溃，请附上 `%LocalAppData%\Inkway\logs\crash.log`。

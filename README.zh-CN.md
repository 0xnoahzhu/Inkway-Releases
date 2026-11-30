# Inkway

[English](README.md) | **简体中文** | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

Inkway 是基于 [mihomo](https://github.com/MetaCubeX/mihomo) 内核的 Windows 桌面客户端。

本仓库用于发布 Inkway 的版本，应用内更新也从这里获取。

## 下载

在 **[Releases](https://github.com/0xnoahzhu/Inkway-Releases/releases/latest)** 下载
`Inkway-<版本>-win-x64-setup.exe` 并运行。Inkway 会为当前用户安装（无需管理员权限），提供开始菜单入口，
可选择开机启动。支持 Windows 10 2004 及以上和 Windows 11（x64）。

安装后 Inkway 会自行更新：有新版本时，“设置 › 关于 Inkway”和托盘菜单会提示，点击“更新”之前不会安装任何东西。

## mihomo 内核

首次启动时，Inkway 会提示从 [mihomo 发布页](https://github.com/MetaCubeX/mihomo/releases/latest)
下载内核，之后自动保持更新。如果无法连接 GitHub，可以自己下载 `mihomo-windows-amd64-<版本>.zip`
（较老的 CPU 请下载 `mihomo-windows-amd64-compatible-<版本>.zip`），解压后把其中的 `.exe` 放到
`%LocalAppData%\Inkway\core`。内核所在位置可在“设置 › 内核 › 版本与更新”中查看。

## 校验下载

每个版本的 `SHA256SUMS.txt` 列出了安装包的 SHA-256，可在 PowerShell 中核对：

```powershell
Get-FileHash .\Inkway-0.9.2-win-x64-setup.exe -Algorithm SHA256
```

应用内更新在运行下载的安装包前会自动校验大小和 SHA-256。

## 更新日志

见 [CHANGELOG.md](CHANGELOG.md) 或各版本的发布说明。

## 反馈问题

请在 [Issues](https://github.com/0xnoahzhu/Inkway-Releases/issues) 反馈，并附上 Inkway 版本号（设置 ›
关于 Inkway）；如果发生崩溃，请附上 `%LocalAppData%\Inkway\logs\crash.log`。

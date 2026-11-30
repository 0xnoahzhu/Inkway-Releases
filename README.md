# Inkway

**English** | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

A Windows desktop client for the [mihomo](https://github.com/MetaCubeX/mihomo) core.

This repository hosts Inkway's **releases**; the app also updates itself from here.

## Download

Get `Inkway-<version>-win-x64-setup.exe` from
**[Releases](https://github.com/0xnoahzhu/Inkway-Releases/releases/latest)** and run it.
Inkway installs for your account (no admin rights needed), with a Start menu entry and an optional
"start at sign-in". Windows 10 2004 or later and Windows 11, x64.

Once installed, Inkway updates itself: when a new version is out, Settings › About Inkway and the
tray menu offer it. Nothing is installed until you press Update.

## The mihomo core

On first start Inkway offers to download the mihomo core from the
[mihomo releases](https://github.com/MetaCubeX/mihomo/releases/latest) and keeps it up to date.
If GitHub can't be reached, download `mihomo-windows-amd64-<version>.zip` (older CPUs:
`mihomo-windows-amd64-compatible-<version>.zip`) yourself, unzip it, and put the `.exe` in
`%LocalAppData%\Inkway\core`. Settings › Core › Version & updates shows where the core is.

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

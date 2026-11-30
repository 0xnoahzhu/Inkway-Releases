# Inkway

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **日本語**

Inkway は [mihomo](https://github.com/MetaCubeX/mihomo) コアを使う Windows デスクトップクライアントです。

このリポジトリでは Inkway のリリースを公開しています。アプリ内の更新もここから取得します。

## ダウンロード

**[Releases](https://github.com/0xnoahzhu/Inkway-Releases/releases/latest)** から
`Inkway-<バージョン>-win-x64-setup.exe` をダウンロードして実行してください。Inkway は現在のユーザー用に
インストールされ（管理者権限は不要）、スタートメニューに追加されます。サインイン時の自動起動も選べます。
対応 OS は Windows 10 2004 以降と Windows 11（x64）です。

インストール後は Inkway が自動で更新を確認します。新しいバージョンがあると「設定 › Inkway について」と
トレイメニューに表示されます。「更新」を押すまで何もインストールされません。

## mihomo コア

初回起動時、Inkway は [mihomo のリリース](https://github.com/MetaCubeX/mihomo/releases/latest) から
コアをダウンロードするよう案内し、以降は最新の状態に保ちます。GitHub に接続できない場合は
`mihomo-windows-amd64-<バージョン>.zip`（古い CPU では `mihomo-windows-amd64-compatible-<バージョン>.zip`）
を自分でダウンロードして解凍し、`.exe` を `%LocalAppData%\Inkway\core` に置いてください。
コアの場所は「設定 › コア › バージョンと更新」で確認できます。

## ダウンロードの検証

各リリースの `SHA256SUMS.txt` にインストーラーの SHA-256 が記載されています。PowerShell で確認できます：

```powershell
Get-FileHash .\Inkway-0.9.2-win-x64-setup.exe -Algorithm SHA256
```

アプリ内の更新は、ダウンロードしたインストーラーを実行する前にサイズと SHA-256 を自動で確認します。

## 変更履歴

[CHANGELOG.md](CHANGELOG.md) または各リリースのノートをご覧ください。

## 問題の報告

[Issues](https://github.com/0xnoahzhu/Inkway-Releases/issues) で報告してください。Inkway のバージョン
（設定 › Inkway について）と、クラッシュした場合は `%LocalAppData%\Inkway\logs\crash.log` を添えてください。

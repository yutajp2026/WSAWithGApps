# Windows Subsystem for Android with GApps

[Move to English Version](/README_ENGLISH.md)

> [!WARNING]
> [WSA](https://learn.microsoft.com/ja-jp/previous-versions/windows/android/wsa/)自体は2025年3月5日にサービス終了しました。

[MagiskOnWSALocal](https://github.com/LSPosed/MagiskOnWSALocal)でビルドしたGoogle Apps入りWSA。  
英語にも対応。
# Androidアプリのインストール方法
## Google Playからインストール
大体のアプリはこの方法でインストールできます。
## APKファイルのインストール
ADBを使わなくてもインストールできる方法を見つけたので紹介します。
1. `詳細設定/試験的な機能/ユーザーフォルダを共有する`をオン
2. `システム`からWSAを停止
3. APKファイルをユーザーフォルダ内に配置
4. `システム/ファイル`を開いて`Windows`フォルダを開くと見慣れたファイル群が出てきます
5. APKファイルをクリック
6. 常時パッケージインストーラで開くように設定

2回目以降は手順3から5を行ってください。  

この方法をとるとADBを使わずにAPKファイルを開けます。

# Windows対応方法（最終更新日2020年11月）
1. 基本的にはCloud9（特に初学者向けの教材はMac,WindowsともにCloud9が望ましい）
2. MacがDockerであればWindowsもDockerで対応
　- Docker for Windowsの環境構築キットを使う(2020年11月現在、Windows10 homeではアップデートが必要)
　- どうしてもアップデートしたくない場合はDocker Toolboxを使用（操作の違いについては環境構築キットに記載済み）

## Dockerについて

### Docker対応バージョン
| 種類 | 環境構築手順 |
|:---|:---|
|Windows 10 Pro|Docker Desktop for Windowsを直接ダウンロード|
|Windows 10 Enterprise |Docker Desktop for Windowsを直接ダウンロード |
|Windows 10 Home バージョン2004,ビルド19041以上|Docker Desktop for Windowsを直接ダウンロード|
|上記以外|WSL 2のインストール→Docker Desktop for Windowsを直接ダウンロード or Docker Toolbox|

2020年11月現在、バージョン2004,ビルド19041以上への自動アップデートは行われないため、ほとんどのユーザーが手動でアップデートを行う必要がある。
※アップデート方法も環境構築キットに記載済み
※環境にもよるがアップデートに3時間ぐらいかかる（アップデート中もPCは触れる）

### Docker Toolboxはなぜだめなのか
- WindowsにVirtualBoxをインストールし、その上でDockerを起動させるので、よくわからないエラーが起きる
- 操作が若干違う（×localhost→直接IPを指定）

## Cloud9について

### メモ
- デフォルトでHomebrewがインストールされているので、Railsの環境構築はHomebrew

### Cloud9使用時の注意点


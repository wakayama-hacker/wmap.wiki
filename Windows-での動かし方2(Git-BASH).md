# 環境（インストールが必要なソフト）
- シェル:[Git BASH](https://git-for-windows.github.io/)

node.jsが無い場合
- node.jsをバージョン管理:[nodist](https://github.com/marcelklehr/nodist/releases
)

# アプリ開発環境の構築手順
## 必要なソフトのインストール
### [Git BASH](https://git-for-windows.github.io/)のインストール
- [https://git-for-windows.github.io/](https://git-for-windows.github.io/)からダウンロード
- ダウンロードしたセットアップEXEをインストール

node.jsが無い場合
### [nodist](https://github.com/marcelklehr/nodist)のインストール
- [https://github.com/marcelklehr/nodist/releases](https://github.com/marcelklehr/nodist/releases)からダウンロード
- ダウンロードしたセットアップEXEをインストール

## アプリ開発環境の設定作業
1. Git BASHを管理者権限で起動する。
   - スタートメニュー -> 【プログラムとファイルの検索】に「Git BASH」を入力 
   - 「Git BASH」が表示されたら、右クリックし「管理者として実行」を選択

## 開発環境を作る
1. [wnew](https://github.com/wakayama-hacker/wnew)のサイトから必要なファイルをダウンロード
   - 以下のコマンドを実行。
   ```
   git clone https://github.com/wakayama-hacker/wnew.git
   ```

## 開発環境を動かす
1. 以下のコマンドを実行

   ```
   cd wnew
   ```
1. 以下のコマンドを順番に実行
   ```
   npm install
   ```

   ```
   npm run build
   ```

   ```
   npm start
   ```

## 開発環境のWebサーバにアクセスする。(npm startで自動的にブラウザが起動されます)
1. ブラウザーを起動する(例：InternetExploreやFirefox)
1. アドレスバーに以下を入力

   ```
   http://127.0.0.1:8080/
   ```
1. 画面が表示されたら環境構築は成功
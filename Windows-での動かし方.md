# Windows での動かし方

# 環境（インストールが必要なソフト）
- Gitクライアント:[GitHub Desktop](https://desktop.github.com/)
- 仮想環境:[VirtualBox](https://www.virtualbox.org/)
- ターミナル:[Teraterm](https://ja.osdn.net/projects/ttssh2/releases/)
- ブラウザー:[FireFox](https://www.mozilla.org/ja/firefox/new/) or [Chrome](https://www.google.co.jp/chrome/browser/desktop/)


# アプリ開発環境の構築手順
## 必要なソフトのインストール
### [VirtualBox](https://www.virtualbox.org/)のインストール
- [https://www.virtualbox.org/](https://www.virtualbox.org/)からダウンロード
- ダウンロードしたセットアップEXEをインストール

### [GitHub Desktop](https://desktop.github.com/)のインストール
- 「DownLoad GitHub Desktop」をクリックする。 GingerSetup.exeがダウンロードされる。（ダウンロードフォルダか指定した場所にダウンロードされる。）
- GingerSetup.exeをクリックして、インストールを実行する。
- 「Welcome」の画面まできたらキャンセル

### [Teraterm](https://ja.osdn.net/projects/ttssh2/releases/)のインストール
- [https://ja.osdn.net/projects/ttssh2/releases/](https://ja.osdn.net/projects/ttssh2/releases/)からダウンロード
- ダウンロードしたセットアップEXEをインストール

### ブラウザ(例：[FireFox](https://www.mozilla.org/ja/firefox/new/))のインストール
- [https://www.mozilla.org/ja/firefox/new/](https://www.mozilla.org/ja/firefox/new/)からダウンロード
- ダウンロードしたセットアップEXEをインストール

## アプリ開発環境の設定作業
### 仮想PC環境を作る
1. コマンドプロンプトを起動する。
   - スタートメニュー -> 【プログラムとファイルの検索】に「cmd」を入力 
   - 「cmd.exe」が表示されたら、右クリックし「管理者として実行」を選択

1. コマンドプロンプトで作業用フォルダを作成して、そのフォルダに移動する。（例:C:\IODD)
   - 以下のコマンドを順番に実行
   ```
   mkdir C:\IODD
   ```
   ```
   cd C:\IODD
   ```

1. [wagrant](https://github.com/wakayama-hacker/wagrant)のサイトから必要なファイルをダウンロード
   - 以下のコマンドを実行
   ```
   git clone https://github.com/wakayama-hacker/wagrant.git
   ```

1. コマンドプロンプトでフォルダ「wagurant」に移動する。(例:C:\IODD\wagurant)
   ```
   cd C:\IODD\wagurant
   ```
1. 仮想PCを起動する。
   - 以下のコマンドを実行。（5分～10分ほど時間が掛かります。）
   ```
   vagrant up
   ```


## 仮想PCにログインする
1. Teratermを起動し以下の入力を行ってOKを押下
   - ホスト:127.0.0.1
   - TCPポート:2222
   - SSHを選択
1. 以下の入力を行ってログインを行う
   - ユーザ名:vagrant
   - パスワード:vagrant
   - 「プレンテキストを使う」を選択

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

## 開発環境のWebサーバにアクセスする。
1. ブラウザーを起動する(例：InternetExploreやFirefox)
1. アドレスバーに以下を入力

   ```
   http://192.168.33.10
   ```
1. 画面が表示されたら環境構築は成功
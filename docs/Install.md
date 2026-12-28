# Relay 0.2.9 のインストールと更新

[ダウンロード](#download)　·　[更新とバックアップ](#update)　·　[警告が出たら](#security)　·　[English](#english)

<a id="download"></a>
## 初めて使う方へ

| お使いのパソコン | ダウンロード |
| --- | --- |
| Mac · macOS 12以降、Apple Silicon / Intel | [Mac版をダウンロード（DMG・4.3 MB）](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-mac-universal.dmg) |
| Windows 11 / 10 22H2 · x64 | [Windows版をダウンロード（EXE・2.6 MB）](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-Windows-x64-Setup.exe) |

ダウンロードが始まらない場合は、[ファイル一覧](../downloads/0.2.9)でMacなら末尾が `.dmg`、Windowsなら `-Setup.exe` のファイルを選び、右上のダウンロードボタンを押してください。

### Windows

1. ダウンロードした `UCKM-Relay-0.2.9-Windows-x64-Setup.exe` を開きます。
2. セットアップの画面に沿って進めます。今のWindowsユーザー用にインストールされます。
3. スタートメニューで「UCKM Relay」を検索して開きます。

インストーラーを使わずに試したい方は、[Windows ZIP版](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-Windows-x64.zip)を右クリックして「すべて展開」し、展開先の `Relay.exe` を開きます。ZIP版でも同じWindowsユーザーのライブラリを使います。

### Mac

1. ダウンロードした `UCKM-Relay-0.2.9-mac-universal.dmg` を開きます。
2. `Relay.app` を同じ画面の「アプリケーション」へドラッグします。
3. コピーが終わったらディスクイメージを取り出し、「アプリケーション」からRelayを開きます。

[Mac ZIP版](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-mac-universal.zip)もあります。ダブルクリックで展開し、中の `Relay.app` を「アプリケーション」へ移動してください。

### 最初の音を鳴らす

音量を下げて「スターターキットを試す」を押すと、24音をパソコン内で生成します。ファイル名を押して音が出れば準備完了です。自分の音源は「フォルダを追加」で登録してください。音源ファイルは元の場所に残ります。Ableton Liveをお使いの方は[初回の連携設定](#live)に進んでください。

<a id="live"></a>
## Ableton Live 11・12とつなぐ

1. Relayの「Live」メニューで連携スクリプトの設定を選びます。Liveで使っている「User Library」を指定すると、その中の `Remote Scripts` に `UCKM_Relay` が追加されます。既存のスクリプトを編集している場合は、先に控えを保存してください。
2. Liveを再起動します。環境設定で空いているコントロールサーフェスに「UCKM Relay」を指定し、入力と出力はどちらも「なし」にします。
3. Relayで「Live → テンポとスケールに追従」を選びます。キーも合わせるときは、Live側でスケールをオンにします。

連携は同じパソコン上で動作します。試聴した音を曲に使うときはファイルをLiveへドラッグしてください。試聴時のテンポや移調を反映したい場合は、RelayでWAVに書き出してから読み込みます。

<a id="update"></a>
## すでにRelayをお使いの方へ

同じユーザーで、旧版を終了してから新しいアプリを入れます。先にアンインストールしたり、ライブラリを登録し直したりする必要はありません。大切なライブラリは、更新前に次の手順で控えを取っておくと安心です。

### Windowsで更新

1. 旧版の「設定 → ライブラリの場所を開く」を選び、Relayを終了します。
2. エクスプローラーで `%LOCALAPPDATA%\UCKM\Relay` フォルダ全体を別の場所にコピーします。0.2.9以降は「設定 → ライブラリをバックアップ…」でも解析データの控えを作れます。完了のお知らせが出るまで待ってから終了してください。
3. 新しいセットアップを開き、インストール後にRelayを起動します。ZIP版を使う方は新しいフォルダへ展開し、新しい `Relay.exe` を開きます。
4. 以前のフォルダ、お気に入り、プロジェクトを確認します。

Windows版0.2.4〜0.2.8と0.2.9は同じライブラリ形式と解析モデルを使います。更新による一括再解析は不要です。解析結果・波形・編集した情報は `Library.sqlite3` に、スキンや列幅などは `Preferences.ini` に入っています。通常の再スキャンでは、場所やサイズ、更新日時などが変わった音源が再解析の対象になります。「再解析」を選ぶと意図的に測り直します。

### Macで更新

1. 「ライブラリ → ライブラリをバックアップ」で控えを保存し、Relayを終了します。
2. 新しいDMGを開き、`Relay.app` を「アプリケーション」にドラッグします。既存のRelayを確認して「置き換える」を選びます。
3. 「アプリケーション」から起動し、以前のライブラリが表示されることを確認します。保存先は `~/Library/Application Support/UCKM/Relay/Relay.sqlite3` です。

### 控えの範囲と復元

アプリのバックアップ機能で保存するのは解析結果や波形、分類などを含むデータベースです。**元の音源とアプリ設定は別に保管してください。** ファイルの保存先を移動したり外付けドライブを取り外したりすると、登録は残っていても再生できないことがあります。

ライブラリの形式が変わるときは、初回起動時に旧形式の控えを作ってから移行します。同じ形式への更新ではこの自動バックアップは作成しません。復元するときはRelayを終了し、現在のフォルダを丸ごと退避してから[Windowsガイド](Windows.txt)または[Macガイドの06](Guide.txt)を参照してください。古い付属ファイルと新しいデータベースを混ぜないでください。

<a id="security"></a>
## 警告が出たら

この開発プレビューはWindows版が未署名、Mac版がアドホック署名でApple公証前です。配布元に心当たりがない場合や、ファイルが破損している、危険と判断されたなどの警告が出た場合は開かずに確認してください。OSのセキュリティ機能を無効にする必要はありません。

- **Mac**　開発元を確認できないという警告が出た場合は、配布元を信頼でき、ファイルの一致を確認した場合に限り「システム設定 → プライバシーとセキュリティ」でRelayだけを許可できます。macOS 12では「システム環境設定 → セキュリティとプライバシー」を開きます。
- **Windows**　発行元を確認できない場合は、ダウンロード元とファイル名を確認してください。組織の管理下にあるPCでは管理者の指示に従ってください。

<details>
<summary>ダウンロードしたファイルが配布物と一致するか確認する</summary>

次のコマンドで表示された文字列を、[SHA-256一覧](../downloads/0.2.9/Relay-0.2.9-SHA256.txt)の同じファイル名の行と照らし合わせてください。大文字と小文字の違いは無視できます。一致しない場合は実行せずにダウンロードし直してください。

WindowsのPowerShellで「ダウンロード」に保存したセットアップを確認します。

```powershell
Get-FileHash -Algorithm SHA256 "$HOME\Downloads\UCKM-Relay-0.2.9-Windows-x64-Setup.exe" | Select-Object -ExpandProperty Hash
```

Macのターミナルで「ダウンロード」に保存したDMGを確認します。

```sh
shasum -a 256 ~/Downloads/UCKM-Relay-0.2.9-mac-universal.dmg
```

</details>

## English

[Mac DMG](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-mac-universal.dmg) · [Windows Setup](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-Windows-x64-Setup.exe) · [Mac ZIP](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-mac-universal.zip) · [Windows ZIP](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-Windows-x64.zip) · [SHA-256 checksums](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/Relay-0.2.9-SHA256.txt)

Quit Relay before updating. On macOS 12 or later, open the DMG and drag Relay to Applications. On Windows 10 22H2 or Windows 11 x64, run Setup under the same user account. The Windows ZIP edition shares your local library. Extract the ZIP before starting Relay.exe.

Back up your library before updating. In Windows 0.2.8 or earlier, quit Relay and copy the entire `%LOCALAPPDATA%\UCKM\Relay` folder. In Windows 0.2.9, use **Settings → Back up library**. On Mac, choose **Library → Back up library**. The SQLite snapshot does not include audio files or application preferences. Keep separate copies of those.

This preview is unsigned on Windows and ad hoc signed without notarization on Mac. Verify the source and SHA-256 before opening. Keep system protections enabled. [Windows guide](Windows.txt) · [Mac guide](Guide.txt) · [Back to Relay](../README.md)

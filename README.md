# UCKM Relay

手持ちのサンプルを、曲のテンポとキーに合わせて聴き比べるためのアプリです。キックをひとつ選んで似た音を探したり、まだ聴いていないループをランダムに試したりできます。解析も検索もパソコンの中で完結します。

[0.2.9  ·  開発プレビュー](downloads/0.2.9/README.md)　[English](#english)　·　[更新とバックアップ](docs/Install.md#update)　·　[Ableton Live 連携](docs/Install.md#live)

| ダウンロード | 対応環境 | インストール |
| --- | --- | --- |
| [Mac 版 · DMG 4.3 MB](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-mac-universal.dmg) | macOS 12 以降 · Apple Silicon / Intel | DMG を開き、Relay を「アプリケーション」にドラッグ |
| [Windows 版 · EXE 2.6 MB](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-Windows-x64-Setup.exe) | Windows 11 / 10 22H2 · x64 | セットアップを開き、スタートメニューから起動 |

Mac 版は Apple 公証前、Windows 版は未署名です。初回起動時に警告が出ることがあります。[ファイルの確認方法](docs/Install.md#security)　·　[ZIP 版とリリースノート](downloads/0.2.9/README.md)

![Relay で 94 BPM の鍵盤ループを 124 BPM、C マイナーに合わせて試聴している画面](docs/Relay.png)

## まずは付属の24音で試す

音量を下げて「スターターキットを試す」をクリックします。自分のサンプルを使うときは右上の「フォルダを追加」を選びます。

1. **曲に合わせる**　`02 Amber Keys.wav` を選び、画面右下で `124 BPM` と `C min` を指定します。<kbd>L</kbd> で繰り返し、<kbd>B</kbd> で原音と聴き比べられます。
2. **似た音を探す**　`03 Asphalt Kick.wav` を選んで <kbd>S</kbd> を押します。候補をクリックしてから <kbd>A</kbd> で元の音と交互に試聴します。
3. **フォルダからランダムに聴く**　もう一度 <kbd>S</kbd> を押して一覧に戻り、左のフォルダを右クリックして「このフォルダと配下からランダム試聴」を選びます。<kbd>R</kbd> で次の音へ進めます。

| やりたいこと | 操作 |
| --- | --- |
| 前後の音を試す、同じ音をもう一度聴く | <kbd>↑</kbd> <kbd>↓</kbd> で移動、<kbd>→</kbd> で先頭から再生 |
| 今の検索結果やプロジェクトからランダムに選ぶ | <kbd>R</kbd> で一覧を一巡するまで重複を避けて試聴 |
| すべてのサンプルから選ぶ | <kbd>Shift</kbd> + <kbd>R</kbd> で絞り込みを解除して試聴 |
| 初めて聴く音だけを探す | シャッフル横の矢印から「未試聴」を選択 |
| 気に入った音を残す | <kbd>F</kbd> でお気に入りに追加 |

曲ごとに候補をまとめるには「プロジェクト」を使います。Ableton Live 11・12 をお使いの方は、[連携スクリプトを設定する](docs/Install.md#live)と Live のテンポやスケールに合わせて試聴できます。

[インストールと更新](docs/Install.md)　·　[Mac 操作ガイド](docs/Guide.txt)　·　[Windows 操作ガイド](docs/Windows.txt)　·　[SHA-256 一覧](downloads/0.2.9/Relay-0.2.9-SHA256.txt)

## English

UCKM Relay is a sample browser for macOS and Windows. Audition your own loops and one-shots, match the tempo and key of your track, and search for similar sounds. Analysis and search run locally.

- [Download for Mac · DMG](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-mac-universal.dmg) · macOS 12 or later, Apple Silicon and Intel. Drag Relay to Applications.
- [Download for Windows · Setup](https://github.com/uckm-audio/relay/raw/refs/tags/v0.2.9/downloads/0.2.9/UCKM-Relay-0.2.9-Windows-x64-Setup.exe) · Windows 11 or 10 22H2, x64. Run the installer, then open UCKM Relay from Start.

Turn the volume down, try the starter kit, and click a sound. Press **S** to find similar samples and **A** to compare a candidate with the original. Use **R** to shuffle the current results or **Shift+R** to explore the entire library. Right-click a folder to include its subfolders.

This is a development preview. The Mac build is ad hoc signed and has no Apple notarization. The Windows build is unsigned. Quit Relay and back up your library before updating. [Install, update and verify](docs/Install.md#english)

---

[Third-party notices](docs/Notices.txt) · [Additional Windows notices](docs/Windows-Notices.txt)

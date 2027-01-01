# UCKM Relay 0.5.1

[使い方](../../README.md)　·　[インストールと更新](../../docs/Install.md)　·　[English](#english)

| ダウンロード | 対応環境 | インストール |
| --- | --- | --- |
| [Mac版をダウンロード（DMG・5.5 MB）](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-mac-universal.dmg) | macOS 12 以降 · Apple Silicon / Intel | DMGを開いてRelayを「アプリケーション」にドラッグ |
| [Windows版をダウンロード（EXE・3.2 MB）](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Windows-x64-Setup.exe) | Windows 11 / 10 22H2 · x64 | セットアップを開き、スタートメニューから起動 |

Mac版はアドホック署名でApple公証前、Windows版は未署名の開発プレビューです。[警告と確認手順](../../docs/Install.md#security)

[Mac ZIP](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-mac-universal.zip)　·　[Windows ZIP](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Windows-x64.zip)　·　[SHA-256](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/Relay-0.5.1-SHA256.txt)

[Mac・Windowsと図解のセット（ZIP・10.7 MB）](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Share.zip) を使う場合は、すべて展開して `Start Here.html` を開いてください。[図解を見る](../../docs/Similarity.md)　·　[共有用ZIPのSHA-256](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Share.zip.sha256)

## 0.2.9からの主な変更

- **小節数の違うドラムを探す**　S → 6 で比較し、推定小節数が出たら Shift＋A で同じ拍に切り替えます。A の長さが違うときはもう一度 6 を押します。[手順を見る](../../docs/Similarity.md#bars)
- **打点で探す**　01 Alloy Break.wav で S → 6。キックやスネアの入る場所を比べ、Shift＋2 で音色を加えます。[画面と手順](../../docs/Similarity.md)
- **長い録音から探す**　短いループで検索し、候補に縦線と下線が出たら X でその区間から再生。→ で全体の頭に戻ります。
- **見本で絞り込む**　S で元の音を選び、候補を聴いて C でその音にも寄せます。Shift＋C なら似た音を減らせます。Q で見本を試聴、Backspace で解除。[画面と手順](../../docs/Similarity.md)
- **音の途中から探す**　波形で鍵盤やベースを0.2〜0.5秒ほど Shift＋ドラッグ。「総合」で区間内に出だしがあるかを推定します。H で条件を切り替え、Shift＋H で自動に戻せます。[音の途中から探す手順](../../docs/Similarity.md)を図解しています。
- **似たノリを探す**　ループを選んで S → 5 でリズムを優先。切り始めや繰り返し回数が違う音も探せます。波形に縦線が出たら X でそこから試聴し、Shift＋X で目印のある次の候補へ移れます。再生中の Shift＋A で対応する拍に切り替えます。詳しくは[ループでの操作例](../../docs/Similarity.md)をご覧ください。
- **聴きたい候補を選ぶ**　「次へ」の右クリックで P1、P2、P3 の候補名が並びます。一覧で番号の付いた行を選び、そこから P で次へ進めます。キックを指定すると、ハットが重なっているときも低音とアタックを比べます。
- **近い音を順に聴く**　「次へ」が出たら P で最大3音を試聴できます。A で元の音と比較、Shift＋P で再照合します。EQや歪みのかかった音も探せます。
- **候補の波形を照合する**　一打を Shift＋クリックし、P を押すと、立ち上がりの波形が近い候補へ移ります。短いファイルは選んで S → P。照合中にもう一度 P か Esc で中止できます。
- **重なった打音を選ぶ**　同じ一打からキックやハットに似た音を探せます。H で優先する楽器を替え、最初の候補を試聴。Shift＋H で自動に戻ります。
- **一部分から検索**　ドラムなら波形を Shift＋クリック。ベースや鍵盤は伸びている部分を Shift＋ドラッグ。「総合」で探します。重なった音は一緒に聴こえます。
- **すぐに聴き比べる**　候補に目印が出たら X でその位置から試聴します。A で基準音に戻り、→ で今の音を頭から鳴らせます。
- **音の選び方を変える**　音色、アタック、余韻、リズムを組み合わせられます。V でフォルダごとの代表を残し、D で同じ音をまとめられます。
- **見やすさ**　標準色をGraphiteに変更し、文字を標準の太さに整えました。[配色を選ぶ](../../docs/Skins.md)
- **更新**　バックアップを取ってRelayを終了し、同じユーザーで上書きします。元音源と設定はライブラリのバックアップとは別に保管してください。[更新手順](../../docs/Install.md#update)

## English

[Mac DMG](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-mac-universal.dmg) · [Windows Setup](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Windows-x64-Setup.exe) · [Mac ZIP](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-mac-universal.zip) · [Windows ZIP](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Windows-x64.zip) · [SHA-256](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/Relay-0.5.1-SHA256.txt)

Press S, then 6 to match one, two or four bars of 4/4. Press 6 again to correct the count in A, or Shift+A to switch on the same beat when both estimates appear.

Try S, then 6 on 01 Alloy Break.wav to compare drum patterns. Use Shift+2 to add timbre. For a short reference, look for an underline in a longer result. X plays from the matching passage.

Press S to set A. Choose a result and press C for more like it or Shift+C for less. Q plays the example. Backspace removes it.

Shift-drag over 0.2–0.5 seconds of a clear bass or piano note. H toggles between a selection with the attack and a note already in progress. Press A to compare and Shift+H to restore Auto.

On a loop, press S and choose 1 for Overall or 5 for Rhythm. X starts on the line in B. Shift+X plays the next marked result. Press Shift+A to switch at the corresponding beat, or at the same relative position if the beat is unclear.

Shift-click a drum hit and press H to audition a match for the other instrument in an overlapping hit. Shift+H restores automatic ranking. Press P to check candidate attacks. When Next appears, press P to cycle through up to three matches. Right-click Next to choose a match by name. P continues from the selected match. Shift+P runs a fresh check. For a file up to two seconds long, try S followed by P. You can also look for part of a sustained note. Select a clear part of a note, choose a candidate and press X when a marker is available. A brings you back to the reference. [Learn the controls](../../docs/Similarity.md#english) · [Install, back up and update](../../docs/Install.md#english)

This preview is ad hoc signed without notarization on macOS and unsigned on Windows. Verify the download before opening. [Previous version 0.2.9](../0.2.9/README.md)

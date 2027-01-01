# UCKM Relay

気に入ったベースの響きやループのノリを手がかりに、手持ちのサンプルを探せます。曲のBPMやキーに合わせた試聴も、解析も検索もパソコンの中で完結します。

[0.5.1 · 開発プレビュー](downloads/0.5.1/README.md)　·　[English](#english)　·　[更新とバックアップ](docs/Install.md#update)　·　[Ableton Liveと連携](docs/Install.md#live)

| ダウンロード | 対応環境 | インストール |
| --- | --- | --- |
| [Mac版をダウンロード（DMG・5.5 MB）](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-mac-universal.dmg) | macOS 12 以降 · Apple Silicon / Intel | DMGを開いてRelayを「アプリケーション」にドラッグ |
| [Windows版をダウンロード（EXE・3.2 MB）](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Windows-x64-Setup.exe) | Windows 11 / 10 22H2 · x64 | セットアップを開き、スタートメニューから起動 |

初めての方はお使いのパソコンに合う方をひとつ選んでください。更新する方は、ライブラリの控えを取ってからRelayを終了します。Mac版はApple公証前、Windows版は未署名です。[警告が出たら](docs/Install.md#security)　·　[ダウンロードが始まらないとき](docs/Install.md#download)

両方まとめて保存するなら [Mac・Windowsと図解のセット（ZIP・10.7 MB）](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Share.zip) をどうぞ。すべて展開し、`Start Here.html` を開くと、日英のガイドをオフラインで読めます。

## キックとスネアの入る場所が似たループを探す

1. スターターキットの `01 Alloy Break.wav` を選んで **S**。上に「打点」が出たら **6** を押します。
2. 24音だけの状態なら、先頭は `21 Radiant.wav`。**A** で交互に聴いてみてください。同じタイミングで、音色も近いものに絞るには **Shift＋2** を押します。
3. 音の強弱や全体のノリで探すには **5「リズム」**、迷ったら **1「総合」** に戻します。

![打点を選び、Alloy BreakとRadiantを比較](docs/images/Relay-0.5.1-Pattern-JA.png)

1小節のループで、2小節や4小節の別の演奏も探せます。下に「推定　A 1小節 / B 2小節」と出たら、**Shift＋A** で拍を合わせて切り替えられます。例えば B の2小節目の4拍目から、A の4拍目に移れます。[長さの違うループを聴き比べる](docs/Similarity.md#bars)

「打点」でもう一度 **6** を押すと、基準音 A の小節数を自動・1・2・4から選べます。今回の検索だけに使い、保存済みのBPMは変えません。

短いループしか残っていないときは、その音を選んで **S**。長い候補の波形に縦線と下線が出たら、**X** で一致した区間の頭から、**→** でファイルの先頭から聴けます。[区間の見方と探せる音](docs/Similarity.md)

## 気に入った候補から、もう一段絞り込む

1. `02 Amber Keys.wav` を選んで **S**。元の音が A になります。
2. 候補の `18 Mist Keys.wav` を聴いて **C**。A を残したまま、両方に近い音を探せます。スターターキットの24音だけなら `10 Echo Chords.wav` が先頭です。
3. **Q** で見本を、**A** で元の音と新しい候補を聴き比べます。逆に、見本に近い音の順位を下げるときは **Shift＋C**。**×** で見本を外せます。

![Aと見本に近いEcho Chordsを試聴中](docs/images/Relay-0.5.1-Guide-JA.png)

## ベースの途中から、似た音色を探す

1. ベースや鍵盤の音が伸びているところを **Shift＋ドラッグ** します。迷ったら0.2〜0.5秒ほど選び、次の音の手前で離してください。
2. 「総合」では、選んだ区間 A に音の出だしが含まれるかを自動で推定します。出だしが別の音に隠れたときや、フェードで始まるときは、**H** で「音の途中」と「出だし」を切り替えてみてください。新しい候補の先頭が鳴ります。
3. **A** で元の区間と聴き比べ、**Shift＋H** で自動に戻せます。絞り込みや書き出し範囲はそのままです。

![手で選んだベースの0.55秒を「音の途中」に指定し、04 Axis Subと比較する画面](docs/images/Relay-0.5.1-Note-JA.png)

手で選んだ55〜950ミリ秒の区間が対象です。波形を **Shift＋クリック** して一打を選んだ場合、**H** で重なった打音を切り替えられます。[ほかの音の探し方を見る](docs/Similarity.md)

## 似たノリのループを探す

1. ループを選び **S** を押します。音色を含めて探すなら **1「総合」**、違う音色でリズムを揃えたいなら **5「リズム」** を試してください。
2. 候補 B に縦の目印が出たら、**X** で元のループ A の出だしに当たる拍から再生します。
3. 一覧の右端にも目印が出ます。**Shift＋X** で目印のある候補だけを順番に聴けます。
4. 再生中に **Shift＋A** で、対応する拍に切り替えます。**→** は今の音を先頭から鳴らし直します。

![上段のBと下の波形で、元ループの1.21秒に当たる位置を確認](docs/images/Relay-0.5.1-Loop-JA.png)

テンポや切り始めが違う音、同じフレーズを2回・4回と繰り返す音にも対応します。位置が曖昧なら目印は出ず、**Shift＋A** は試聴範囲の同じ割合に移ります。[画面を見ながら試す](docs/Similarity.md)

## ループの一打から探す

1. 音量を下げ、「スターターキットを試す」で24音を用意します。手持ちの音源を使うには「フォルダを追加」を選びます。
2. `01 Alloy Break.wav` を選び、下の大きな波形の最初の山を **Shift＋クリック** します。その一音が基準音 A になります。
3. **H** を押すか「ハットを探す」をクリックします。スターターキットだけなら、最初の候補が `03 Asphalt Kick.wav` から `09 Dry Hat.wav` に替わり、ハットが鳴ります。
4. **A** を押すと元の一打と交互に聴けます。もう一度 **H** でキックを優先、**Shift＋H** で自動に戻ります。**→** は今の音を最初から再生し、**S** は元の一覧に戻ります。

「打音を選ぶ」からキック、スネア、ハット、シンバルを直接指定することもできます。元の音の再生や書き出しには両方の音が残ります。

## キックの候補を波形で聴き比べる

1. スターターキットの `06 Borderline.wav` を開きます。先頭の山を **Shift＋クリック** し、打音メニューから「キック」を選びます。
2. スターターキットだけなら、最初に `03 Asphalt Kick.wav` が鳴ります。**P** を押すか「照合」をクリックすると、波形の近い `14 Hollow Kick.wav` に移ります。
3. **A** で元の一打と聴き比べます。**P** を押すと `P1  14 Hollow Kick` → `P2  03 Asphalt Kick` → `P1` の順で切り替わります。
4. **「次へ」を右クリック** すると候補名が並びます。画面の外にある音も、ここから直接選んで聴けます。

![検索先頭の03にP2、試聴中の14 Hollow KickにP1が付いた画面](docs/images/Relay-0.5.1-Check-JA.png)

2秒以内の音なら、ファイルを選んで **S** → **P** と押すだけでも照合できます。手で囲んだ2秒以内の区間からも **P** を使えます。

波形の近い音が複数あると、ファイル名の横に **P1、P2、P3** が付きます。一覧で P2 の行を選んだら、次に **P** を押すと P3 へ進みます。2音だけなら P1 に戻ります。**Shift＋P** は再照合、照合中の **P** や **Esc** は中止です。

「近さ」の点数は音色やリズムなどを含む検索の指標です。「照合」は立ち上がりの波形を細かく比べるので、点数が一番高い音と違う候補を選ぶことがあります。

## 波形の中の似ている位置から聴く

出だしがほかの音で聞き取りにくいときは、好きな響きが残るところを **0.2〜0.5秒ほど Shift＋ドラッグ** します。**1** を押すと「総合」で探せます。

候補の波形に短い線が出たときは、**X** でその位置から再生できます。**A** で選んだ音に戻り、もう一度 **X** で確認できます。似た位置が絞れないときも、**A** で2つの音を比べられます。

![基準音に近い箇所を候補Bの波形の下に示した画面](docs/images/Relay-0.5.1-Cue-JA.png)

| やりたいこと | 操作 |
| --- | --- |
| 立ち上がりの近い音へ移動する | **P** で照合。「次へ」の右クリックで候補名から試聴。**P** で次の音、**Shift＋P** で再照合。実行中は **Esc** で中止 |
| ファイル全体を基準にする | 一覧で選んで **S** |
| 音色と立ち上がりを優先する | **2** のあと **Shift＋3**。**1** で総合に戻す |
| ほかのパックからも聴いてみる | **V** で各フォルダ1音、**D** で重複を除く |
| 検索結果をランダムに聴く | **R**。ライブラリ全体から探すには **Shift＋R** |
| フォルダとその下の階層から探す | 左のフォルダを右クリックしてランダム試聴 |
| 候補からさらに似た音を探す | **Shift＋S**。戻る矢印でひとつ前の比較へ |
| 気に入った音を残す | **F** でお気に入りに追加。曲ごとにまとめるには「プロジェクト」を使用 |

[似た音の探し方](docs/Similarity.md)　·　[8種類のスキン](docs/Skins.md)　·　[Macガイド](docs/Guide.txt)　·　[Windowsガイド](docs/Windows.txt)　·　[ZIP版とファイルの確認](downloads/0.5.1/README.md)

## English

UCKM Relay lets you browse your samples, audition them at your track’s tempo and key, and look for similar sounds. Analysis and search run locally on your computer.

- [Download for Mac · DMG](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-mac-universal.dmg) · macOS 12 or later, Intel and Apple Silicon. Drag Relay to Applications.
- [Download for Windows · Setup](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Windows-x64-Setup.exe) · Windows 11 or 10 22H2, x64. Run Setup, then open UCKM Relay from Start.
- [Both installers and the illustrated guide · ZIP](https://github.com/uckm-audio/relay/raw/refs/tags/v0.5.1/downloads/0.5.1/UCKM-Relay-0.5.1-Share.zip) · Extract the files, then open `Start Here.html` and choose English.

**Find a related drum pattern.** On `01 Alloy Break.wav`, press **S** and then **6**. In the 24-sound starter kit, the first result is `21 Radiant.wav`. Compare them with **A**. Add **Shift+2** to favor similar timbre as well. **5** follows the overall groove. **6** is available when Relay recognizes a drum loop.

![Drum pattern comparison](docs/images/Relay-0.5.1-Pattern-EN.png)

Use a one-bar loop to find similar two- or four-bar performances. When the status line shows estimated bars for A and B, **Shift+A** keeps the beat within the bar. For example, beat four of bar two in B takes you to beat four in a one-bar A. [Compare different lengths](docs/Similarity.md#bars-en)

Press **6** again to choose Auto, 1, 2 or 4 bars for A in this search. The saved BPM stays the same.

**Find where a short loop fits.** An underline and vertical mark on a longer result show a likely match. Press **X** to play from there or **→** to replay the whole file.

**Narrow down similar sounds.** Select `02 Amber Keys.wav` and press **S**. Click `18 Mist Keys.wav` and press **C** to find sounds like both. With just the starter kit, `10 Echo Chords.wav` comes first. Press **Q** to hear the example or **A** to compare the original and the new result. **Shift+C** puts sounds like the example lower. **×** clears the example.

![Comparing results using a second example](docs/images/Relay-0.5.1-Guide-EN.png)

**Find another note from the same instrument.** Shift-drag over 0.2–0.5 seconds of bass or keys. In Overall, Relay estimates whether the range includes the attack. Press **H** to try the other interpretation, **A** to compare and **Shift+H** to return to Auto. The range and filters stay in place. This shortcut applies to hand-drawn selections of 55–950 ms.

![Searching from the middle of a bass note](docs/images/Relay-0.5.1-Note-EN.png)

Start at low volume with the starter kit. For a loop, press **S** and try **1** for the overall sound or **5** for a similar rhythm. A vertical line in B shows where A begins. Press **X** to listen from there or **Shift+X** for the next marked candidate. Press **Shift+A** while playing to switch at the corresponding beat.

![Find the matching beat](docs/images/Relay-0.5.1-Loop-EN.png)

Select any sound and press **S**, Shift-click a drum hit or Shift-drag a section of a bass note. On an overlapping drum hit, press **H** to try the other drum. **Shift+H** restores automatic ranking. For a short sample, press **S** and then **P** to check the attacks of nearby matches. When **Next** appears, press **P** to cycle through up to three close waveform matches. Right-click **Next** to choose P1, P2 or P3 by name. **Shift+P** checks again. During a check, **P** or **Esc** cancels it. Press **A** to compare. If a bracket appears under B’s waveform, press **X** to try that position. **V** keeps one shortlisted sound per folder. **R** picks a random match. [Explore similar sounds](docs/Similarity.md#english)

This development preview is unsigned on Windows and ad hoc signed without Apple notarization on Mac. Back up your library and quit Relay before updating. [Setup and updates](docs/Install.md#english) · [Checksums and ZIP editions](downloads/0.5.1/README.md#english)

---

[Third-party notices](docs/Notices.txt) · [Additional Windows notices](docs/Windows-Notices.txt)

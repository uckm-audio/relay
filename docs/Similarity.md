# 似た音を探す

[ダウンロード](../README.md)　·　[Macガイド](Guide.txt)　·　[Windowsガイド](Windows.txt)　·　[English](#english)

## ハイハットの刻みや、スネアが入る場所で探す

**S → 6「打点」** を試してください。キック、スネア、ハイハットやシンバル、その他の打音が、どのあたりで鳴っているかを推定して比べます。**5「リズム」** は強弱とノリを広く比べます。

スターターキットの `01 Alloy Break.wav` を選んで **S → 6**。24音だけなら先頭は `21 Radiant.wav`。**A** で聴き比べ、**Shift＋2** で音色も近い音を優先できます。もう一度 **Shift＋2** で音色の条件だけを外せます。

![打点を選び、ドラムループを比較](images/Relay-0.5.1-Pattern-JA.png)

打点はドラムループと判断したときだけ選べます。見当たらなければ、まずループ全体で **S** を試してください。小さいウィンドウでは比較欄のメニューから選べます。重なった打音、歪みの強い音、細かな連打では推定を誤ることがあります。結果がしっくりこなければ **5** と **6** で聴き比べてください。

<a id="bars"></a>
## 1小節をもとに、もっと長い演奏も探す

1. 手持ちの4拍子のドラムループを選んで **S → 6**。1小節に近いノリが、別の演奏の2小節、4小節にもないか探せます。
2. 候補を選び、一覧のすぐ下を見ます。たとえば「推定　A 1小節 / B 2小節」と出たら、B の2小節目の4拍目で **Shift＋A** を押してみてください。A の4拍目に移ります。**A** だけなら頭から交互に試聴できます。
3. 合いそうな音に絞ったら **Shift＋2** で音色も加えます。スネアの質感よりリズム全体の雰囲気を重視するときは **5** を試してください。

![1小節のPocketと2小節のRadiantを比較。下部に推定小節数が出ています](images/Relay-0.5.1-Bars-JA.png)

**小節数が違って聞こえたら**　「打点」を選んだまま **6** をもう一度押すか、点灯した「打点」をクリックします。A の長さを「自動」「1小節」「2小節」「4小節」から選ぶと、候補が並び替わります。たとえば長さが4秒で120 BPMのループなら2小節です。メニュー横のBPMは4拍子で数えた目安です。変更が効くのはこの検索の A だけで、B の判定、音源、保存済みのBPM、Liveの設定は変わりません。指定した長さと現在のテンポが合わない場合は推定による拍合わせを行いません。

画面の `Pocket - 1 Bar.wav` は、スターターキットの `01 Alloy Break.wav` の前半を別名で書き出して取り込んだ例です。元のループの一部分をそのまま見つけたいときは、次の「総合」が便利です。

新しい比較は1〜24秒のドラムループが対象です。4拍子で、1拍目がファイルの頭にあると仮定します。**小節数は推定値**です。前に余白があるループ、変拍子、倍テンやハーフテンポではずれることがあります。打点が近く、小節数の推定が明確で、現在のBPMと両方の長さが合うときに拍合わせを使います。音に一致区間や開始位置の目印がある場合はそちらを優先します。どちらもない場合の **Shift＋A** は再生範囲内での相対位置を保ちます。元のファイルと書き出し範囲は変わりません。

## 短いループが元の録音のどこにあるか探す

1. 1小節だけ手元にあるときは、そのファイルを選んで **S**。聴きたい箇所が別の録音に入っていれば、大きな波形を **Shift＋ドラッグ** して、1小節か2小節を正確に囲みます。検索元のファイル自身は候補から外れます。
2. **1「総合」** のまま、長い候補の波形を見ます。縦線は A の出だしに対応する位置、下線は一致したと思われる区間です。小さい波形にポインターを合わせると秒数が出ます。
3. 候補を選んで **X** で縦線から、**→** でファイルの先頭から再生します。**Shift＋X** で次の目印に移れます。再生は下線の後も続き、書き出し範囲は変わりません。

![Drum Sketchの短いフレーズがAlloy Breakの途中で見つかった例](images/Relay-0.5.1-Passage-JA.png)

**Shift＋A** は A と B の一致区間で拍を合わせて切り替えます。B がその区間の外なら、曲中の相対位置を保ちます。先頭どうしが揃っている場合は、改めてジャンプするボタンを出しません。

1秒以上のループから、約2倍または4倍の長さの別のループを探します。候補は32秒までが対象です。強弱の変化が乏しい場合や、同じくらい似た位置が複数ある場合は、目印を出さないことがあります。これは録音の出所を証明する機能ではありません。

## 好きな音、避けたい音をひとつ指定する

「もう少しこの鍵盤に寄せたい」「このハットに似た音は減らしたい」というときに使えます。最初の音を **A** に残したまま、候補の音 **B** を見本にします。

1. スターターキットの `02 Amber Keys.wav` を選び、**S** を押します。
2. `18 Mist Keys.wav` をクリックして聴き、**C** または **＋寄せる** を押します。スターターキットの24音だけなら、次の先頭は `10 Echo Chords.wav` です。
3. **Q** で見本を再生します。**A** で元の音と今の候補を切り替え、**→** で今聴いている音を頭から聴き直せます。

![Amber Keysを基準にMist Keysも指定し、Echo Chordsを選んだ画面](images/Relay-0.5.1-Guide-JA.png)

見本に近い候補を減らすには **Shift＋C** または **− 避ける** を使います。たとえばこの画面では `08 Dawn Sequence.wav` を避け、A に近い別のループを上位に残しています。

![Dawn Sequenceを避ける例。候補のAとの近さ94、見本との近さ68、反映後の点数92](images/Relay-0.5.1-Avoid-JA.png)

| したいこと | 操作 |
| --- | --- |
| 見本を変える | 別の行を右クリックし「この音にも寄せる」または「この音を避ける」 |
| 同じ見本の扱いを反転する | 上段の見本を **Shift＋クリック**、または今と逆の指定 |
| 見本だけを外す | **×**、**Backspace**、または今と同じ指定。音色やフォルダの条件は残ります |
| 候補を新しい基準にする | **Shift＋S**。**Backspace** で元の比較と見本を復元できます |
| 比較をやめる | **S** で最初の一覧へ |

下の欄の **A 94 / 見本 68 → 92** は、選んだ特徴で B を A と見本に別々に比べた値と、指定を反映した最終値です。「避ける」では見本に近いほど順位を下げ、全測定値と保存波形が一致する見本のコピーも省きます。ほかの音の重複も省きたいときは **D** を押してください。

**ループを探すとき** は **5** でリズムを優先できます。音色の近い別のリズムを避けると欲しいリズムまで下がることがあります。いったん見本を外し、音色よりリズムで比べてから選び直してみてください。

見本は同時に1音。区間の目印と拍合わせは A を基準にします。検索を終了すると見本は消えます。元の音源、タグ、保存した解析情報は変わりません。

## 出だしが隠れた音から、同じ楽器の別の音を探す

大きな波形で、ベースや鍵盤がはっきり聴こえるところを **Shift＋ドラッグ** します。最初は0.2〜0.5秒くらいが目安です。指定した区間を A にして、手持ちの音から探します。

| 選んだ区間 A | 上のメニューで試すこと |
| --- | --- |
| 出だしを含むか迷う | 「自動」のまま試す。表示はどちらを重く見たかの目安です。 |
| キックを避けてベースが伸びるところだけを囲んだ | 「音の途中から始まる」を選ぶ。 |
| 鍵盤を弾いた瞬間や弦をはじく音も入れた | 「音の出だしを含む」を選ぶ。 |

![音の途中を選び、出だしを含めて探し直すHボタンが出た状態](images/Relay-0.5.1-Note-JA.png)

**H** で今と反対の条件を試せます。「総合」で先頭の候補が鳴ったら、**A** で元の音と聴き比べます。候補の波形に横線があれば **X** でその位置へ。絞り込みや書き出し範囲は変わりません。**Shift＋H** で自動に戻せます。

手で選んだ55〜950ミリ秒の区間が対象です。窓が狭いときは比較欄のメニューから「区間 A」を開きます。**Shift＋クリック** で打音を選んだときの **H** は、同時に鳴っている打音を切り替えます。「余韻」は減衰の形に注目する別の探し方です。

## テンポや切り始めが違っても、似たノリを探したい

1. ループを選んで **S** を押します。**1「総合」** は音色も含めて比較します。ドラムの音色を変えたいときは **5「リズム」** でアクセントの似た候補を探します。
2. 気になる候補を選びます。上段の **A** は元のループ、**B** は候補です。B の波形に縦の目印が出たら **X**。A の出だしに近い拍から B が鳴ります。
3. 再生中に **Shift＋A** で、その続きに当たる拍へ切り替えます。**A** は普通の聴き比べ、**→** は今の音を頭から鳴らし直します。

**目印のある候補だけを聴く**　一覧右端の小さな波形に注目してください。この例では `01 Alloy Break.wav` と `21 Radiant.wav` に縦線があります。**Shift＋X** を押すたびに、次の目印の位置から試聴できます。最後まで行くと先頭に戻ります。絞り込みを変えると、その結果から選び直します。画面下の目印ボタンを Shift＋クリックする方法もあります。

![元のドラムループと開始位置のずれた2回繰り返しの比較。候補の1.21秒に縦線がある](images/Relay-0.5.1-Loop-JA.png)

この例では、スターターキットの `01 Alloy Break.wav` を途中から始め、2回つないだ音を A に使いました。**B 1.21 秒** を押すと、元のループの同じ打点から鳴ります。上段の B の波形にある目印をクリックしても、A を聴きながら移れます。

縦線は1〜32秒のループ同士で、強弱から位置を推定できたときだけ出ます。切り始めが同じなら線は出ません。拍が曖昧なとき、**Shift＋A** は試聴範囲の同じ割合に移ります。速さも揃えるには試聴用のBPMを設定してください。元のファイル、書き出し範囲、Liveのプロジェクトは変わりません。

**違う音に出会うには**　**D** で重複を省き、**V** で各フォルダから1音ずつにして **R** でランダムに試聴します。気に入った音を **Shift＋S** で次の基準にできます。

## ループのキックを、手持ちの音に置き換えたい

1. スターターキットの `01 Alloy Break.wav` をクリックします。
2. 下の大きな波形の最初の山を **Shift＋クリック** します。近くの一音が自動で選ばれ、上段の **A** に入ります。
3. 一覧から `03 Asphalt Kick.wav` を選ぶと、その音が **B** になります。**A** キーで交互に聴きます。**→** で今の音をもう一度鳴らします。
4. 違う一音を選ぶときは **⌫** または **Backspace** で元の波形に戻ります。**S** で検索を終えます。

![ループの先頭を選び、近いキックを並べた画面](images/Relay-0.5.1-Hit-JA.png)

## 同じ一打からキックとハットを探す

`01 Alloy Break.wav` の先頭を Shift＋クリックしてから、次の操作を試してください。キーボードは検索欄からフォーカスを外して使います。

| やりたいこと | 操作 |
| --- | --- |
| キックの下で鳴るハットを聴きたい | **H** を押すか、画面上部の「ハットを探す」をクリック。スターターキットだけなら `09 Dry Hat.wav` が鳴ります。 |
| 元の一打と聴き比べたい | **A** を押します。もう一度押すと候補に戻ります。 |
| 今度はキックを試したい | もう一度 **H**。最初の候補に切り替わります。 |
| 探したい楽器を直接選びたい | 打音メニューでキック、スネア、ハット、シンバルから選びます。狭い画面では比較欄のメニューにある「打音を選ぶ」を使えます。 |
| 自動に戻したい | **Shift＋H**。同じ区間と絞り込みを保ちます。 |

![ハットに近い候補を探し、キックにも切り替えられる状態](images/Relay-0.5.1-Layers-JA.png)

キックまたはスネアと、ハットまたはシンバルが同時に鳴った可能性が高いときに、二つの打音が表示されます。先頭候補から判断して、別の方を優先して提案します。判断できないときは H でキック、スネア、ハット、シンバル、自動の順に試せます。

優先する打音を変えると、手持ちの音を並べ直して先頭の候補 B を鳴らします。A は元の音のままです。A を書き出しても二つの楽器は一緒に聞こえます。ファイル全体や Shift＋ドラッグで指定した区間では、打音メニューは出ません。

## キックの候補を波形で聴き比べる

1. スターターキットの `06 Borderline.wav` を開きます。先頭の山を **Shift＋クリック** し、打音メニューから「キック」を選びます。
2. スターターキットだけなら、最初に `03 Asphalt Kick.wav` が鳴ります。**P** を押すか「照合」をクリックすると、波形の近い `14 Hollow Kick.wav` に移ります。
3. **A** で元の一打と聴き比べます。**P** を押すと `P1  14 Hollow Kick` → `P2  03 Asphalt Kick` → `P1` の順で切り替わります。
4. **「次へ」を右クリック** すると候補名が並びます。画面の外にある音も、ここから直接選んで聴けます。

![検索先頭の03にP2、試聴中の14 Hollow KickにP1が付いた画面](images/Relay-0.5.1-Check-JA.png)

波形の近い音が複数あると、ファイル名の横に **P1、P2、P3** が付きます。一覧で P2 の行を選んだら、次に **P** を押すと P3 へ進みます。2音だけなら P1 に戻ります。**Shift＋P** は再照合、照合中の **P** や **Esc** は中止です。

「近さ」の点数は音色やリズムなどを含む検索の指標です。「照合」は立ち上がりの波形を細かく比べるので、点数が一番高い音と違う候補を選ぶことがあります。

- **短いファイルを探すとき** は、ファイルを選んで **S** → **P**。自分で波形を囲みたいときは **Shift＋ドラッグ** → **P**。どちらも長さ2秒以内の音を選んでください。楽器を指定するときは **Shift＋クリック** を使います。
- 画面が狭いときは、比較欄のメニューにある「候補の波形を照合」を使います。実行中は **P** または **Esc** で中止できます。別の音を選ぶと、前の照合が終わっても飛び移りません。
- **↑** **↓** でも音を選び直せます。塗りつぶした番号は最後に選んだ照合候補です。A や番号のない音を聴いても、次に進む位置を覚えています。再照合や検索条件の変更で印が消えます。
- **ハットが目立つキック** を探すときは「キック」を指定してから照合します。低音のほかに、アタックが重なるタイミングも調べます。元のループからハットを取り除く機能ではありません。
- 対象は現在の上位96件にある2秒以内の短い音です。欲しい音が候補に入りにくいときは、打音を指定し、「One-shots」や検索語で範囲を絞ってから試してください。別のフォルダも見たいときは **V** で表示を切り替えます。
- はっきり一致する音がなければ、選択と試聴はそのままです。録音の前後や音量が違っていても照合できますが、強く加工した音やピッチの異なる音には、音色やアタックの優先指定も試してください。同じ楽器の別テイクを選ぶ場合もあります。

## ベースの出だしにキックが重なっているとき

1. ベースだけが聴こえるところを **Shift＋ドラッグ** します。まずは0.2〜0.5秒ほどを目安に、次の音が入る手前で離します。**1** で「総合」を選びます。
2. 候補 B を選んで、下の波形に短い線があるか見ます。「B の目印から」ボタンか **X** で線の左端から聴けます。線の終わりを過ぎても再生は続きます。
3. **A** で基準音に戻し、**X** で同じ位置を何度でも確認できます。候補の立ち上がりまで聴きたいときは、B が鳴っている状態で **→** を押します。

![外部にコピーしたベースの1.50〜2.05秒を選択し、ライブラリの04 Axis Sub.wavに目印を表示](images/Relay-0.5.1-Cue-JA.png)

上の例ではスターターキットの `04 Axis Sub.wav` を別の場所にコピーし、外部の基準音として使いました。通常、選択元のファイル自体は候補から外れます。

目印は音量の動きがよく一致した箇所の推定です。似た楽器でも、演奏や強弱が違えば目印は出ないことがあります。同じ波形の繰り返し、ほぼ一定の音量、冒頭と重なる位置でも表示を控えます。目印がなくても **A** で比較できます。**X** は試聴位置だけを変えるので、候補をそのまま書き出せます。

## どこから探すか

| 基準にしたい音 | 操作 |
| --- | --- |
| 今のファイル全体 | 一覧で選び **S** |
| ループの一音 | 大きな波形で打音の少し後を **Shift＋クリック** |
| 自分で決めた区間 | 大きな波形を **Shift＋ドラッグ**。左右どちらからでも10ミリ秒以上 |
| 未登録のファイル | 「似た音」に1ファイルをドロップ。Macは **⇧⌘F**、Windowsは **Ctrl＋Shift＋F** でも選べます |
| 気に入った候補 | **Shift＋S** または「基準にする」。前の比較に戻る矢印は最大16段階です |

![手で波形の範囲を指定する画面](images/Relay-0.5.1-Range-JA.png)

**Esc** で範囲の選択や読み込みを中止できます。同時に鳴る楽器は一緒に聞こえます。シャリッとしたハットの後ろでキックが伸びているときは、検索用の分析だけで高音の立ち上がりを取り出す場合があります。Aで鳴る音や書き出す音は選んだ区間のままです。

取り違えたときは、打音の直前から次の打音の手前までドラッグしてみてください。ピアノやシンセなら、最初の一瞬に加えて音が伸びる部分も含めると、音色の違いを拾いやすくなります。長い録音の途中にある小さな音を選ぶときは、まず小節を囲み、その波形の中でもう一度範囲を決められます。

## 何が似ていてほしいか

上段の各ボタンに、AとBをその項目だけで比較した点数が出ます。候補の「近さ」は、選んだ項目を使った順位に対応します。

| キー | 特徴 | 使いどころ |
| --- | --- | --- |
| 1 | 総合 | 迷ったときの出発点。音色、強弱、長さ、演奏のアクセントから判断 |
| 2 | 音色 | 別の高さの同じ楽器、似た明るさや響きの音 |
| 3 | アタック | キックの硬さやスネアの入り方。発音から約120ミリ秒までを重視 |
| 4 | 余韻 | ピアノの伸び、クラップやシンバルの減衰 |
| 5 | リズム | テンポや小節の始点が違うループのアクセント |
| 6 | 打点 | ドラムループのキックやスネア、ハットが入る場所 |

たとえば **2** を押したあと **Shift＋3** で、音色とアタックを一緒に優先します。**Shift＋クリック** でも項目を足したり外したりできます。**1** で総合に戻ります。小さいウィンドウでは基準音の隣のメニューからも選べます。

![音色とアタックを選択して2つのキックを比較](images/Relay-0.5.1-Mix-JA.png)

点数は0〜100の相対的な目安です。100でも解析上区別できない別ファイルの可能性があります。複数の特徴を選んだときは、内部の距離を平均してから点数に換算します。表示された数字の平均とは異なることがあります。

## 似た音がひとつのパックに集中したら

**V** または「各フォルダ1音」を押すと、候補の中からフォルダごとに一番近い音を残します。ファイル名の下には直上のフォルダと、その親の名前が表示されます。たとえば `House/Kicks` と `Disco/Kicks` はそれぞれ1音ずつ残ります。小さいウィンドウでは「似た音」のメニューにもあります。

![各フォルダ1音を有効にして出どころを比較](images/Relay-0.5.1-Folders-JA.png)

- **R** でこの一覧からランダムに試聴し、**A** で元の音と比較します。**V** をもう一度押すと同じフォルダの別候補も並びます。
- フォルダごとに並べても同じ音が残るときは **D** で重複も省けます。
- これは音の近い候補を絞り込む機能です。すべてのフォルダが出るとは限りません。特定のパックを聴きたいときは、左のフォルダで絞ってみてください。

## 聴き比べと持ち出し

- **A** で基準音と候補を切り替えます。画面の **A** と **B** を直接クリックしても再生できます。キーボードの **B** はテンポ・音程補正を一時解除する原音モードです。
- **Shift＋A** は、対応する拍を推定できるループならその位置に切り替えます。それ以外は試聴範囲の同じ割合で、長さの違う余韻も比較できます。どちらもLiveの次の拍を待たずに切り替わります。
- **D** は重複を隠す／再表示。32個の解析値・波形のピーク・長さが一致する音を1件にまとめます。完全に一致する基準音のコピーは候補から外れます。ファイルは削除しません。
- **G** は、類似検索を始める前のフォルダや検索条件とライブラリ全体を切り替えます。探し始めは全体です。左側のフォルダ・プロジェクト・タグ、上のOne-shots・サウンド・BPM・キーなども使えます。結果が少ないときは「すべてのサンプル」を選び、絞り込みを解除してください。
- **R** で今の候補からランダムに試聴できます。良い候補は **F** でお気に入りに追加します。
- 選んだ区間だけ欲しいときは **A** 側を鳴らし、Macは **⌘E**、Windowsは **Ctrl＋E** で新しいWAVに書き出します。WAVコピーは **⇧⌘C** または **Ctrl＋Shift＋C**。ファイル名に `[500-1500ms]` のように元の音での範囲が入ります。通常の **⌘C** または **Ctrl＋C** はファイル全体のコピーです。

一時的な基準音や区間は、ライブラリや試聴履歴には登録しません。元ファイルの更新を検出すると、古い位置で切り出さないよう選択を中止します。再スキャンしてから選び直してください。

## English

**Listen for a drum pattern.** Press **S** on `01 Alloy Break.wav`, then **6**. The first result in the 24-sound starter kit is `21 Radiant.wav`. **6** compares the estimated timing of kicks, snares, hats and cymbals, and other percussion. **5** compares the broader accents. Press **Shift+2** to add or remove timbre. Pattern appears for recognized drum loops, also in the comparison menu. Dense fills and overlapping hits can be hard to identify.

![Compare kick and snare timing](images/Relay-0.5.1-Pattern-EN.png)

<a id="bars-en"></a>
### Compare one bar with two or four

Press **S → 6** on a full drum loop. Select a result. When the status line shows estimated bar counts, try **Shift+A** on beat four of the second bar of B. In this example, A is one bar long, so you land on its fourth beat. Use **A** alone to compare from the start.

![Estimated bars for a one-bar A and a two-bar B](images/Relay-0.5.1-Bars-EN.png)

**Hearing twice the number of bars?** Press **6** again or click the active Pattern button. Pick **Auto**, **1 bar**, **2 bars** or **4 bars** for A. For example, a four-second loop at 120 BPM covers two bars in 4/4. The tempo beside each option is a guide. Relay ranks the results again without changing B's estimate, either file, saved tempo or Live. This setting applies to A in this search. If the chosen length disagrees with the current tempo reading, Relay skips the estimated beat alignment.

The example uses the first half of `01 Alloy Break.wav`, exported as `Pocket - 1 Bar.wav`. The comparison uses one, two or four bars of 4/4 in full drum loops from 1 to 24 seconds. It assumes each file starts on a downbeat. Pickups, odd meters and half-time readings can throw off the estimate.

The switch uses these estimates only for a close drum pattern with clear bar counts that agree with both tempo readings. A matching passage or measured start takes priority. Otherwise **Shift+A** keeps the relative position in the audible range. The switch never changes a file or the export range.

**Locate a short loop in a longer take.** Select the file and press **S**, or Shift-drag over one or two complete bars in a different recording. The source file itself is excluded. With **1** selected, look for a vertical line and an underline in a longer result. Hover over the small waveform for the start and end times. **X** plays from the mark and continues past the underline. **→** restarts the full file. **Shift+A** lines up the phrases inside the match and preserves relative progress elsewhere. This leaves export ranges untouched.

![Locate Drum Sketch inside Alloy Break](images/Relay-0.5.1-Passage-EN.png)

The query must be a loop at least one second long. The result can be roughly twice or four times as long, up to 32 seconds. A repeated or ambiguous phrase may get a good rank without a jump point. These estimates cannot establish the origin of a recording.

**Keep A and add one example.** Try **S** on `02 Amber Keys.wav`. Listen to `18 Mist Keys.wav`, then press **C** or **+ More**. With just the starter kit, `10 Echo Chords.wav` comes first. **Q** plays the example without losing the new B. Use **A** to compare A and B.

![Adding Mist Keys while keeping Amber Keys as A](images/Relay-0.5.1-Guide-EN.png)

**Shift+C** or **− Less** moves sounds like the example down. Matching copies of the rejected sound are omitted. Other duplicates stay visible until you press **D**. Shift-click the example to reverse the choice or right-click a different result to replace it.

![Moving sounds like Dawn Sequence lower in the list](images/Relay-0.5.1-Avoid-EN.png)

In the status bar, **A 94 / Example 68 → 92** shows how B matches each sound separately, then the final score. Markers and beat alignment stay anchored to A. Try **5** for Rhythm if a vote also pushes down a groove you want to keep. **×**, **Backspace** or the active choice again clears the example. **Shift+S** promotes B to A. **Backspace** then restores the earlier comparison and its example. **S** returns to the original list. A vote only applies to the current comparison.

**Find another note from the same instrument.** Shift-drag over 0.2–0.5 seconds of bass or keys. In Overall, Relay estimates whether the range includes the attack. Press **H** to try the other interpretation, **A** to compare and **Shift+H** to return to Auto. The range and filters stay in place. This shortcut applies to hand-drawn selections of 55–950 ms.

![Searching from the middle of a bass note](images/Relay-0.5.1-Note-EN.png)

**Find another groove.** Choose a whole loop and press **S**. Try **1** for Overall or **5** for Rhythm. When you see a vertical line on B, press **X** or click the marker in the small B waveform. This plays the beat in B that corresponds to the start of A. Press **Shift+A** during playback to switch on the corresponding beat. **Right Arrow** restarts the current sound.

**Shift+X** plays the next marked result in the current list, then wraps. The waveform column shows a vertical tick on `01 Alloy Break.wav` and `21 Radiant.wav` below. For shorter references you may see a bracket instead. Hold Shift and click the marker button above the large waveform for the same action. The order and filters stay intact.

![The test reference starts partway into the original break and repeats twice. B has a marker at 1.21 seconds.](images/Relay-0.5.1-Loop-EN.png)

This example uses an edited copy of the starter kit’s `01 Alloy Break.wav`. A marker can appear when both loops last 1–32 seconds. It stays hidden for coincident starts or when multiple offsets sound equally likely. Set a target BPM to match the tempos. The marker affects playback only.

**Two hits at once.** Shift-click the first peak of `01 Alloy Break.wav`. With just the starter kit, press **H** to hear `09 Dry Hat.wav`, **A** to compare with the original and **H** again for a kick. **Shift+H** resets the ranking. Use the hit menu to choose Kick, Snare, Hi-hat or Cymbal directly. If the window is narrow, open the comparison menu and choose **Choose a hit**. The original reference and its export keep both sounds.

![Hi-hat selected, with the kick offered as the next priority](images/Relay-0.5.1-Layers-EN.png)

Select a sample and press **S**. To use a single hit, Shift-click the large waveform. Shift-drag a region for manual selection. Start with **01 Alloy Break.wav** in the starter kit. Try the first peak, then audition **03 Asphalt Kick.wav**. Overlapping instruments remain audible together.

**Check the attacks.** With just the starter kit, Shift-click the first peak of `06 Borderline.wav`. Pick Kick from the hit menu, listen to `03 Asphalt Kick.wav`, then press **P**. Relay marks `14 Hollow Kick.wav` as **P1** and `03 Asphalt Kick.wav` as **P2**. Press **A** to compare with the original. When **Next** appears, press **P** to switch to `03` and again to return to `14`. Right-click **Next** to choose a match by name, or select a numbered row. **P** continues from that choice. Use **Shift+P** to check again. The original scores and order stay visible. A different take can sound very close.

![P marks the close waveform match beside 14 Hollow Kick while 03 stays first](images/Relay-0.5.1-Check-EN.png)

For a file up to two seconds long, press **S** then **P**. For a manual selection of up to two seconds, Shift-drag then press **P**. Use Shift-click to specify a drum type.

During a check, press **P** or **Esc** to cancel. Once it finishes, **1/3** means you are on the first of three waveform matches. Cycle through up to three with **P**. The filled badge shows the last match you selected. To find a kick under a loud hi-hat, choose **Kick** before checking. Relay compares the low end and the timing of the attack. Both sounds still play together in A. Choosing another sound cancels an unfinished check. In a narrow window, open the comparison menu and choose **Check candidate audio**. This reads the attacks of short files up to two seconds long in the first 96 results. If there is no strong match, playback stays where you left it. Changing the search clears the mark.

For a bass or keyboard part with a masked attack, Shift-drag across 0.2–0.5 seconds of clear sound. Try **1** for Overall. A bracket under B’s waveform indicates a likely match. Click **B marker** or press **X** to hear B from that point, **A** to return to your selection and **X** to repeat. Playback continues past the bracket. Your export range stays intact. If the position is ambiguous or near the beginning, you can still compare from the start.

![A selection from a copy of the bass recording and its estimated position in the original](images/Relay-0.5.1-Cue-EN.png)

Use **A** to compare. **Shift+A** preserves relative progress when there is no reliable beat match. **B** on the keyboard bypasses matching. Keys **1–5** select Overall, Timbre, Attack, Tail and Rhythm. **6** selects Pattern for drum loops. Use **2**, then **Shift+3**, to favor both timbre and attack. **D** hides matching copies. Use **V** to show the closest shortlisted result from each folder, then **R** to try one at random. Press **V** again to restore the other matches. **G** switches between your previous filters and the whole library. **Shift+S** uses the candidate as a new reference. **Backspace** steps back and **S** exits.

![One match per folder, with the source under each filename](images/Relay-0.5.1-Folders-EN.png)

To save a selection, audition A and use **⌘E** on Mac or **Ctrl+E** on Windows. Ordinary copy gives you the complete original file. The top 200 results are ranked locally. Scores describe measured similarity. They cannot guarantee how a sound will fit your song.

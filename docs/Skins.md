# スキンを選ぶ

右上の「設定 → スキン」を開きます。Mac は ⇧⌘T、Windows は Ctrl+Shift+T でも開けます。見本にマウスを重ねるか、矢印キーで移動すると、選択中のサンプルや再生を保ったまま配色を試せます。

クリックまたは Return / Enter で確定します。Esc で開く前の色に戻ります。確定したスキンはその端末に保存され、次回起動時にも適用されます。

![スキンの見本と選択画面](images/Relay-Skins-JA.png)

## 配色の選び方

0.3.0以降の標準色はGraphiteです。旧標準を使っていた場合は初回起動時にGraphiteへ移ります。残りの7種類は更新後も選択が保たれます。明るい画面を使いたい場合はSolarized LightかCatppuccin Latteを選んでください。

定番のエディター用テーマなどを参考に、Relayの波形、BPM、キー、選択行を区別しやすいよう明度と彩度を調整しました。テーマ名のリンクから参考にした配色を確認できます。いずれもRelay独自の実装です。

| スキン | 明るさ | 一覧の背景と波形 | 再生ボタン |
| --- | --- | --- | --- |
| Graphite（初期設定） | ダーク | チャコールに青みのあるグレー | ミント |
| [Nord](https://www.nordtheme.com/docs/colors-and-palettes) | ダーク | 青みのあるグレーに水色 | ミント |
| [Solarized Light](https://ethanschoonover.com/solarized/) | ライト | アイボリーに青緑 | ゴールド |
| [Tokyo Night](https://github.com/enkia/tokyo-night-vscode-theme) | ダーク | 深いネイビーにブルー | シアン |
| [Catppuccin Latte](https://catppuccin.com/palette/) | ライト | 淡いグレーに紫 | ピンク |
| [Dracula](https://draculatheme.com/contribute) | ダーク | 青紫にラベンダー | ピンク |
| [Gruvbox Dark](https://github.com/morhetz/gruvbox) | ダーク | 暖かい墨色にグリーン | 琥珀色 |
| [Monokai](https://monokai.pro/) | ダーク | オリーブブラックにライム | ピンク |

## 同じ音で見比べる

Windows版0.3.0のスターターキットで「02 Amber Keys.wav」を選びました。下のプレーヤーでは、再生済みの区間が再生ボタンと同じ色になります。

### Graphite

![Graphite の全体表示](images/Relay-0.3.0-JA.png)

### Solarized Light

![Solarized Light の全体表示](images/Skin-solarized-light.png)

### Tokyo Night

![Tokyo Night の全体表示](images/Skin-tokyo-night.png)

## 見やすさの検証

[コントラストの計算式](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)を使い、主要な文字と背景の組み合わせで 4.5:1 以上、波形やお気に入りなどの表示で 3:1 以上をテストしています。アプリが指定する色の検査です。OS標準のメニューやダイアログには、システムの外観設定も反映されます。

[READMEに戻る](../README.md)

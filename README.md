# CaretWeft｜同じ合字の絵柄でも中間カーソル位置を分ける

[配布ZIPをダウンロード](./CaretWeft-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実測カードPDF（配布ZIP内: `examples/card.pdf`） · 主例レビュー（配布ZIP内: `examples/seals/review.html`） · 変更前TTF（配布ZIP内: `examples/seals/before.ttf`） · 変更後TTF（配布ZIP内: `examples/seals/after.ttf`） · 方法（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

2文字と3文字の入力列を同じ印章風合字に置換したい。絵柄が同一でも、2文字なら中間キャレット1件、3文字なら2件。OpenType GDEFではキャレット位置はグリフIDごとに定義されるため、同じグリフを使って両方の位置列を指定できません。

CaretWeftは、元グリフ・原位置列の変更候補・合字規則ごとの許容位置列と固定条件から、**輪郭・横メトリクスが同一の新規別名グリフ数→費用→GSUB参照変更数**が最少になる計画を作ります。GDEF LigCaretList形式1、独自の明示有効化GSUB4 feature CRTW付きの独自造形試験フォントを実際に出力します。既存フォントを読み取らず、自動修復しません。

## 見本
- seals（配布ZIP内: `examples/seals/review.html`）: 8規則・元2グリフ。初期6規則が許容位置列に不一致。別名2・費用5・4規則のGSUB出力先変更で全規則を許容内に。Sigilの元キャレットは320→352、2別名が[320,704]と[640]を保持。Badgeは元の空リストを[448]に変更。
- pinned（配布ZIP内: `examples/pinned/review.html`）: Sigilの元キャレットを320に固定、規則Amberの元グリフも固定。別名2・費用6。
- conflict（配布ZIP内: `examples/conflict/review.html`）: 元グリフへ固定された規則の要求が衝突してHOLD。budget（配布ZIP内: `examples/budget/review.html`）: 新規1グリフの予算では不可。
- reuse（配布ZIP内: `examples/reuse/review.html`）: 元グリフのキャレットなしを固定、2規則を共通別名1件に移して位置列[512]を付ける。

カードの1ページ目は実際にHarfBuzz成形・同APIで取得したキャレット位置をFreeType/RAQMの描画上に重ねた説明図（アプリのカーソル画面ではありません）。元と修正の輪郭は変わりません。ただし下記のヒント描画差があります。

**重要な実測:** 主例・固定例は全描画比較一致。reuseでは直接PUA U+E100の描画だけ32/64/128pxで156/188/424画素差（合計768）。この描画差はPillow内蔵FreeType 2.14.3の直接APIで既定・強制自動ヒント時に再現。ヒントなしでは全2,580,480画素一致、システムFreeType 2.13.3では3条件全一致。輪郭座標・メトリクス・HarfBuzz成形は一致。自動ヒント条件と版への依存を確認しましたが、内部の詳細原因は断定しません。フォント利用アプリでピクセル同一、カーソル・選択操作が同じとは保証しません。カード2ページ目参照。

## 自分の試験フォントを計算する
Python 3.10+、fontTools。未作成フォルダ指定。
```sh
python3 caretweft.py examples/seals.json my-seals
```
成功0: plan.json、review.html、before/after.ttf・fea。不可3: 計画票・HTMLのみ、フォント生成なし。入力/出力エラー1。既存ファイルを書き換えません。

入力:
- title、glyphs（1〜5件）、rules（1〜14件）、max_clones（0〜規則数）。
- glyph: id（大文字開始ASCII英数字・下線、24文字以下）、advance（256〜2048、UPM1024）、current（0〜4個の昇順キャレット）、allowed（元グリフの許容位置列と費用）。各候補 carets/cost、費用0〜10000、現在と同じなら0。元を固定するなら現在の位置列だけ。
- rule: id、seq（2〜5文字の小文字ASCII、重複・接頭辞競合不可）、glyph（元グリフID）、pinned（trueならGSUB出力先は元IDのまま）、options（len(seq)-1個のキャレットと費用を1〜8候補）。
- キャレット位置は1〜advance-1の厳密昇順整数。元グリフ/規則の候補積200万以下。同一の元グリフの異なる規則でも位置列が一致なら別名を共有できる。元位置列と一致する規則は元グリフを使用。違う元グリフ間での共有なし。

元グリフ・別名は完全独自の合成幾何字形。実用文字フォントではありません。CRTWは非標準の明示有効化専用タグで、対応しないアプリもあります。HarfBuzzによるLTR成形・GDEFキャレット取得は確認済みですが、アプリのキャレット移動・グラフェム分割・選択範囲・IME・RTL・縦組・可変フォント・複雑スクリプト・ヒント・輪郭点キャレット（形式2）・Device/VariationIndex（形式3）・任意既存フォントのGSUB前後処理は扱いません。原グリフを直に参照する他の用途がある場合、元位置列の変更が許されることを確認してください。

再試験（同一Linux環境、Python、fontTools、HarfBuzz、Pillow 13/RAQM、system/bundled FreeType、ReportLab）:
```sh
bash tests/verify_release.sh /absolute/path/to/new-proof
```
独立オラクル、実成形、GDEFキャレット、FreeType、PDFを比較します。外部通信・有料API・音声なし。

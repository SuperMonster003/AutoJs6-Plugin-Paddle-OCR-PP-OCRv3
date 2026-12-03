Paddle OCR (PP-OCRv3) は, AutoJs6 のスクリプトのために画面や画像内の文字を認識します. 認識は端末上で完全にオフラインで行われます. 文字だけを取得することも, 各テキストの信頼度と位置も合わせて取得することもできます. このプラグインは認識する文字ごとに 12 の言語パッケージに分かれており, 言語パッケージはそれぞれ独立したプラグインです.

### はじめに

1. AutoJs6 のプラグインセンターでこのプラグインが有効になっていることを確認します.
2. スクリプトで `ocr.paddle()` を呼び出すと現在の画面を認識し, `ocr.paddle("画像のパス")` を呼び出すと画像ファイルを認識します. 例は下記を参照してください.

### スクリプトでの使い方

現在の画面上の文字を認識し, 文字列の配列を返します (初回実行時にスクリーンキャプチャの権限を求めます):

```js
let texts = ocr.paddle();
console.log(texts);
```

画像ファイル内の文字を認識します:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

信頼度と位置も必要な場合は `detect` を使います. 各結果には文字, 信頼度, 矩形範囲が含まれます:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- 簡体字中国語パッケージ (既定) は英字と数字も認識できます. 繁体字中国語, 日本語, 韓国語, アラビア語などの文字を認識するには, 対応する言語パッケージをインストールしてください.
- 複数の Paddle OCR プラグイン (複数の言語パッケージを含む) がインストールされている場合, 既定で使うプラグインはこのプラグインの設定画面の "バリアント優先度" で調整できます. 呼び出し時に `profile` で言語パッケージを指定することもできます. 例: `ocr.paddle("./test.png", { profile: "ja" })`.
- `profile` の値には `zh`, `en`, `zh-hant`, `ja`, `ko`, `arabic` などがあります. 完全な一覧は [プロジェクトページ](https://github.com/SuperMonster003/AutoJs6-Plugin-Paddle-OCR-PP-OCRv3) を参照してください.
- `useCls: true` を指定すると先に文字の向きを判定するため, 180 度回転した文字も認識できます. 認識にかかる時間は少し長くなります.

### 動作要件

- Android 7.0 以降, AutoJs6 6.8.0 以降.
- 画面を認識するには, AutoJs6 にスクリーンキャプチャを許可する必要があります.

認識範囲の指定や結果の絞り込みなど, その他の使い方は AutoJs6 ドキュメントの [Optical Character Recognition (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) の章を参照してください.

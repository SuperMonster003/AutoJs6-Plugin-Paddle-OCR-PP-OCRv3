Paddle OCR (PP-OCRv3) recognizes the text on the screen or in images for AutoJs6 scripts, entirely offline on the device. It can return the text only, or also the confidence and position of each piece of text. This plugin comes in 12 language packages by the writing system it recognizes, and each language package is a separate plugin.

### Getting started

1. Make sure this plugin is enabled in the AutoJs6 Plugin Center.
2. Call `ocr.paddle()` in a script to recognize the current screen, or `ocr.paddle("path/to/image")` to recognize an image file; see the examples below.

### Using it in scripts

Recognize the text on the current screen and return an array of strings (the first run requests the screen capture permission):

```js
let texts = ocr.paddle();
console.log(texts);
```

Recognize the text in an image file:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

Use `detect` when the confidence and position are also needed; each result contains the text, its confidence and its bounding rectangle:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- The Simplified Chinese package (default) also recognizes English letters and digits. To recognize Traditional Chinese, Japanese, Korean, Arabic and other writing systems, install the matching language package.
- When several Paddle OCR plugins (including several language packages) are installed, the default one can be adjusted under "Variant priority" on this plugin's settings screen, or a language package can be specified per call with `profile`, for example `ocr.paddle("./test.png", { profile: "ja" })`.
- `profile` values include `zh`, `en`, `zh-hant`, `ja`, `ko` and `arabic`; see the [project homepage](https://github.com/SuperMonster003/AutoJs6-Plugin-Paddle-OCR-PP-OCRv3) for the full list.
- With `useCls: true` the text direction is checked first, so text rotated by 180 degrees can be read; recognition takes slightly longer.

### Requirements

- Android 7.0 or later and AutoJs6 6.8.0 or later.
- Recognizing the screen requires allowing AutoJs6 to capture the screen.

See the [Optical Character Recognition (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) chapter of the AutoJs6 documentation for more usage, such as recognition regions and filtering results.

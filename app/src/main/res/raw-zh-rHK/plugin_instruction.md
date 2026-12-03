Paddle OCR (PP-OCRv3) 為 AutoJs6 腳本識別螢幕或圖片中的文字, 識別在本機離線完成. 可以僅取得文字, 也可以同時取得每段文字的置信度與位置. 本插件按識別的文字分為 12 個語種包, 每個語種包是一個獨立的插件.

### 開始使用

1. 確認 AutoJs6 插件中心裏本插件已啟用.
2. 在腳本中調用 `ocr.paddle()` 識別目前螢幕, 或調用 `ocr.paddle("圖片路徑")` 識別圖片檔案, 範例見下文.

### 在腳本中使用

識別目前螢幕上的文字, 傳回文字陣列 (首次運行時會請求截圖權限):

```js
let texts = ocr.paddle();
console.log(texts);
```

識別圖片檔案中的文字:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

需要置信度與位置時改用 `detect`, 每項結果包含文字, 置信度與矩形範圍:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- 簡體中文語種包 (默認) 也能識別英文字母與數字. 識別繁體中文, 日文, 韓文, 阿拉伯文等文字時, 請安裝對應的語種包.
- 安裝了多個 Paddle OCR 插件 (包括多個語種包) 時, 默認使用的插件可以在本插件設定頁的 "變體優先級" 中調整; 也可以在調用時用 `profile` 指定語種包, 例如 `ocr.paddle("./test.png", { profile: "ja" })`.
- `profile` 的取值有 `zh`, `en`, `zh-hant`, `ja`, `ko`, `arabic` 等, 完整列表見 [項目主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-Paddle-OCR-PP-OCRv3).
- 設定 `useCls: true` 時會先判斷文字方向, 可以識別旋轉 180 度的文字, 耗時略有增加.

### 運行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 識別螢幕時需要允許 AutoJs6 截圖.

更多用法 (識別區域, 結果篩選等) 見 AutoJs6 文檔的 [光學字符識別 (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) 章節.

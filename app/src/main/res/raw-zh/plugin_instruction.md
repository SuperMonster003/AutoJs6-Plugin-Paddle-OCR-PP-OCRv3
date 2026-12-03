Paddle OCR (PP-OCRv3) 为 AutoJs6 脚本识别屏幕或图片中的文字, 识别在本机离线完成. 可以仅获取文字, 也可以同时获取每段文字的置信度与位置. 本插件按识别的文字分为 12 个语种包, 每个语种包是一个独立的插件.

### 开始使用

1. 确认 AutoJs6 插件中心里本插件已启用.
2. 在脚本中调用 `ocr.paddle()` 识别当前屏幕, 或调用 `ocr.paddle("图片路径")` 识别图片文件, 示例见下文.

### 在脚本中使用

识别当前屏幕上的文字, 返回文字数组 (首次运行时会请求截图权限):

```js
let texts = ocr.paddle();
console.log(texts);
```

识别图片文件中的文字:

```js
let texts = ocr.paddle("./test.png");
console.log(texts);
```

需要置信度与位置时改用 `detect`, 每项结果包含文字, 置信度与矩形范围:

```js
let results = ocr.paddle.detect("./test.png");
results
    .filter((o) => o.confidence >= 0.8)
    .forEach((o) => console.log(o.text, o.bounds));
```

- 简体中文语种包 (默认) 也能识别英文字母与数字. 识别繁体中文, 日文, 韩文, 阿拉伯文等文字时, 请安装对应的语种包.
- 安装了多个 Paddle OCR 插件 (包括多个语种包) 时, 默认使用的插件可以在本插件设置页的 "变体优先级" 中调整; 也可以在调用时用 `profile` 指定语种包, 例如 `ocr.paddle("./test.png", { profile: "ja" })`.
- `profile` 的取值有 `zh`, `en`, `zh-hant`, `ja`, `ko`, `arabic` 等, 完整列表见 [项目主页](https://github.com/SuperMonster003/AutoJs6-Plugin-Paddle-OCR-PP-OCRv3).
- 设置 `useCls: true` 时会先判断文字方向, 可以识别旋转 180 度的文字, 耗时略有增加.

### 运行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本.
- 识别屏幕时需要允许 AutoJs6 截图.

更多用法 (识别区域, 结果筛选等) 见 AutoJs6 文档的 [光学字符识别 (OCR)](https://supermonster003.github.io/AutoJs6-Documentation/#/ocr) 章节.

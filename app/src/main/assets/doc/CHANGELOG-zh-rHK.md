******

### 發行歷史

******

# v2.1.1

###### 2026/12/04

* `優化` 插件中心中的使用說明重新編寫, 分為開始使用, 在腳本中使用與運行要求三部分
* `優化` 指向 autojs6.com 的連結改為 GitHub 上的地址 (該域名將於 2027 年 3 月到期)

# v2.1.0

###### 2026/10/31

* `提示` 天城文, 泰盧固文, 卡納達文, 泰米爾文模型讀簡單詞語較準, 但連寫字母與寫在輔音前面的元音符號可能讀錯或順序不對
* `新增` 新增 7 個語種包: 拉丁字母語言 (`latin`), 阿拉伯文 (`arabic`), 西里爾字母語言 (`cyrillic`), 天城文 (`devanagari`), 泰盧固文 (`te`), 卡納達文 (`ka`), 泰米爾文 (`ta`); 每個語種包是獨立的 APK, 可與其他語種包同時安裝, 用括號裡的 `profile` 指定
* `新增` 阿拉伯文包按閱讀順序返回文字, 同一行的詞語從右到左排列

# v2.0.0

###### 2026/10/30

* `提示` 識別引擎由 Paddle Lite 改為 ONNX Runtime, 開發者改為 SuperMonster003; 原 Paddle Lite 實現改名為 Paddle OCR (PP-OCRv3 Paddle Lite) 單獨發佈 (插件 ID `paddle-ocr-pp-ocrv3-paddle-lite`, 變體 `v3-paddle-lite`), 可與本插件同時安裝; 1.0.6 及更早的版本記錄屬於這個 Paddle Lite 插件, 它現在在新倉庫繼續更新
* `提示` 按識別語種分為簡體中文, 英文, 繁體中文, 日文, 韓文 5 個語種包, 每個語種包是獨立的 APK; 簡體中文包沿用原來的包名與插件 ID
* `提示` 按 `profile` 選擇語種包與 `useCls` 選項需要 AutoJs6 6.8.0 或更高版本; 較舊的宿主不會按 `profile` 選擇, 也不會傳遞 `useCls`; 本插件聲明的最低宿主版本號為 5935 (AutoJs6 6.8.0)
* `新增` 支援 x86_64 與 x86 設備 (包括模擬器), 共 4 個 ABI
* `新增` 新增 `useCls` 選項, 識別前先判斷文字方向, 可識別旋轉 180 度的文字; 默認關閉
* `新增` `useOpenCL` 在 ONNX Runtime 版映射為 NNAPI: Android 8.1 及以上使用 NNAPI, 較低版本或 NNAPI 不可用時回退 CPU
* `新增` 新增語種包選擇: 用 `profile` 指定語種 (`zh`, `en`, `zh-hant`, `ja`, `ko`), 用 `variant: "v3-paddle-lite"` 指定 Paddle Lite 版; 不指定時, 在 PP-OCRv3 插件之間默認使用簡體中文包
* `優化` `useSlim` 改用由 ONNX Runtime 動態量化 (int8) 生成的檢測與識別模型
* `依賴` 新增 ONNX Runtime Android 1.21.1, 移除 Paddle Lite
* `依賴` PaddleOCR PP-OCRv3 模型改為 ONNX 格式 (由官方推理模型轉換), 新增英文, 繁體中文, 日文, 韓文識別模型與文字方向分類模型
* `依賴` OpenCV 4.8.0 改回以共享庫 libopencv_java4.so 隨 APK 提供, 每個 ABI 一份, 與 PP-OCRv4 插件相同 (1.0.6 曾把它靜態鏈接進 libNative.so); 打包應用時這個庫來自 OpenCV 插件, 不從本插件複製: 選用本插件打包會自動帶入 OpenCV 插件, 未安裝時打包報錯

# v1.0.6

###### 2026/10/10

* `提示` 打包應用使用本版本時, 宿主需為 AutoJs6 6.8.0 或更高版本; 舊版宿主只有同時勾選 OpenCV 才能打包
* `修復` 模型加載或推理出現原生異常時插件進程直接崩潰的問題, 現改為向宿主返回錯誤
* `優化` libNative.so 不再導出 OpenCV 符號, APK 不再攜帶 libopencv_java4.so 且體積更小, 打包應用中可與其他版本的 OpenCV 同時使用
* `依賴` 移除 OpenCV Android AAR 4.8.0, 僅保留靜態鏈接的 OpenCV Android SDK 4.8.0 (下載時校驗 SHA-256)

# v1.0.5

###### 2026/10/05

* `修復` AGP 9.1 構建時的 SDK XML v4 解析警告及 JVM 單元測試組裝任務誤觸發 APK 原生程式庫對齊檢查的問題 (共用構建外掛 1.8.3)
* `優化` 將 compileSdk 與 targetSdk 提升到 37 (Android 17), 插件行為不受新目標版本影響
* `優化` Android 系統應用程式資訊圖示與圖示工作台共用圖稿及明暗底色, 保留外掛程式中心透明圖稿與現有啟動器選項

# v1.0.4

###### 2026/09/13

* `修復` 初始化字串轉換的 JNI 臨時引用清理不完整的問題, 並在 JNI 異常時及時終止初始化 _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `修復` 外掛中心顯示的版本與 ABI 資訊符合實際安裝的 APK
* `修復` 編碼圖像最大為 64 MiB, 支援檔案描述符和管道傳輸
* `修復` 版本日期保持統一的英文格式
* `優化` 發佈下載檔案產生前校驗 APK 版本, 簽署與完整變體集合
* `優化` 影像最多包含 16777216 個像素, 原始影像緩衝區上限為 64 MiB

# v1.0.3

###### 2026/09/12

* `修復` 進程首次文字檢測使用較矮圖片 (如 1000 x 320) 時 Paddle Lite 崩潰 (SIGSEGV); 現在首次真實檢測前會先用 960 x 960 空白圖預熱檢測器一次

# v1.0.2

###### 2026/09/12

* `修復` Paddle OCR 原生依賴清理開關未初始化時 `clean` 任務執行失敗
* `優化` 同步 OpenCV 4.8.0 原生庫至 NDK r28c (Clang 19.0.1) 重編版本 (donor: AutoJs6-Plugin-OpenCV), 4 個 ABI 的 `libopencv_java4.so` 保持 16 KB `PT_LOAD` 對齊並附帶 provenance 清單

# v1.0.1

###### 2026/09/11

* `優化` 建置階段校驗 64 位原生程式庫的 16 KB 頁面大小對齊, 檢查 manifest 契約並輸出 JSON 報告

# v1.0.0

###### 2026/09/01

* `新增` Paddle OCR (PP-OCRv3) 插件服務, 插件 ID 為 `paddle-ocr-pp-ocrv3`, 引擎為 `paddle-ocr`, 變體為 `v3`
* `新增` 支援通過 `org.autojs.plugin.PADDLE_OCR` 發現並調用插件
* `新增` 支援 `ocr.paddle.recognizeText(image)` 文本識別和 `ocr.paddle.detect(image)` 文本檢測, 覆蓋截圖, 本地圖像文件和原始 ARGB_8888 圖像輸入
* `新增` 內置 PaddleOCR PP-OCRv3 CPU 模型, 基於 Paddle Lite 和 OpenCV 4.8.0 運行
* `新增` 插件信息, 使用說明, README 與 CHANGELOG 的多語言資源: 西班牙語/法語/俄語/阿拉伯語/日語/韓語/英語/簡體中文/香港繁體/台灣繁體
* `優化` 支援按 ABI 構建 APK, 包括 `arm64-v8a`/`armeabi-v7a` 以及 `universal` 通用包
* `優化` 發布 APK 文件名包含項目名, 版本號和 ABI 變體
* `優化` 統一 README 版式與 Gradle 平台版本管理方式

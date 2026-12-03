******

### 發行歷史

******

# v2.1.1

###### 2026/12/03

* `最佳化` 外掛中心中的使用說明重新撰寫, 分為開始使用, 在指令碼中使用與執行需求三部分
* `最佳化` 指向 autojs6.com 的連結改為 GitHub 上的網址 (該網域將於 2027 年 3 月到期)

# v2.1.0

###### 2026/10/31

* `提示` 天城文, 泰盧固文, 卡納達文, 坦米爾文模型讀取簡單詞語較準確, 但連寫字母與寫在子音前面的母音符號可能讀錯或順序不對
* `新增` 新增 7 個語種包: 拉丁字母語言 (`latin`), 阿拉伯文 (`arabic`), 西里爾字母語言 (`cyrillic`), 天城文 (`devanagari`), 泰盧固文 (`te`), 卡納達文 (`ka`), 坦米爾文 (`ta`); 每個語種包是獨立的 APK, 可與其他語種包同時安裝, 以括號內的 `profile` 指定
* `新增` 阿拉伯文包依閱讀順序回傳文字, 同一行的詞語由右至左排列

# v2.0.0

###### 2026/10/30

* `提示` 辨識引擎由 Paddle Lite 改為 ONNX Runtime, 開發者改為 SuperMonster003; 原 Paddle Lite 實作改名為 Paddle OCR (PP-OCRv3 Paddle Lite) 另行發布 (外掛 ID `paddle-ocr-pp-ocrv3-paddle-lite`, 變體 `v3-paddle-lite`), 可與本外掛同時安裝; 1.0.6 及更早的版本紀錄屬於這個 Paddle Lite 外掛, 它現在在新儲存庫繼續更新
* `提示` 依辨識語種分為簡體中文, 英文, 繁體中文, 日文, 韓文 5 個語種包, 每個語種包是獨立的 APK; 簡體中文包沿用原本的套件名稱與外掛 ID
* `提示` 依 `profile` 選擇語種包與 `useCls` 選項需要 AutoJs6 6.8.0 或更新版本; 較舊的宿主不會依 `profile` 選擇, 也不會傳遞 `useCls`; 本外掛宣告的最低宿主版本號為 5935 (AutoJs6 6.8.0)
* `新增` 支援 x86_64 與 x86 裝置 (包括模擬器), 共 4 個 ABI
* `新增` 新增 `useCls` 選項, 辨識前先判斷文字方向, 可辨識旋轉 180 度的文字; 預設關閉
* `新增` `useOpenCL` 在 ONNX Runtime 版映射為 NNAPI: Android 8.1 及以上使用 NNAPI, 較低版本或 NNAPI 無法使用時退回 CPU
* `新增` 新增語種包選擇: 以 `profile` 指定語種 (`zh`, `en`, `zh-hant`, `ja`, `ko`), 以 `variant: "v3-paddle-lite"` 指定 Paddle Lite 版; 未指定時, 在 PP-OCRv3 外掛之間預設使用簡體中文包
* `最佳化` `useSlim` 改用以 ONNX Runtime 動態量化 (int8) 產生的偵測與辨識模型
* `依賴` 新增 ONNX Runtime Android 1.21.1, 移除 Paddle Lite
* `依賴` PaddleOCR PP-OCRv3 模型改為 ONNX 格式 (由官方推論模型轉換), 新增英文, 繁體中文, 日文, 韓文辨識模型與文字方向分類模型
* `依賴` OpenCV 4.8.0 改回以共用程式庫 libopencv_java4.so 隨 APK 提供, 每個 ABI 一份, 與 PP-OCRv4 外掛相同 (1.0.6 曾將它靜態連結進 libNative.so); 打包應用程式時這個程式庫來自 OpenCV 外掛, 不從本外掛複製: 選用本外掛打包會自動帶入 OpenCV 外掛, 未安裝時打包會報錯

# v1.0.6

###### 2026/10/10

* `提示` 打包的應用程式使用本版本時, 宿主需為 AutoJs6 6.8.0 或更高版本; 舊版宿主只有同時勾選 OpenCV 才能打包
* `修復` 模型載入或推論發生原生例外時外掛行程直接當機的問題, 現改為向宿主回傳錯誤
* `最佳化` libNative.so 不再匯出 OpenCV 符號, APK 不再附帶 libopencv_java4.so 且體積更小, 打包的應用程式中可與其他版本的 OpenCV 同時使用
* `依賴` 移除 OpenCV Android AAR 4.8.0, 僅保留靜態連結的 OpenCV Android SDK 4.8.0 (下載時驗證 SHA-256)

# v1.0.5

###### 2026/10/05

* `修復` AGP 9.1 建置時的 SDK XML v4 解析警告及 JVM 單元測試組裝工作誤觸發 APK 原生程式庫對齊檢查的問題 (共用建置外掛 1.8.3)
* `最佳化` 將 compileSdk 與 targetSdk 提升到 37 (Android 17), 外掛程式行為不受新目標版本影響
* `最佳化` Android 系統應用程式資訊圖示與圖示工作台共用圖稿及明暗底色, 保留外掛程式中心透明圖稿與現有啟動器選項

# v1.0.4

###### 2026/09/13

* `修復` 初始化字串轉換的 JNI 暫存參照清理不完整的問題, 並在 JNI 例外時及時終止初始化 _[`issue #575`](https://github.com/SuperMonster003/AutoJs6/issues/575)_
* `修復` 外掛中心顯示的版本與 ABI 資訊符合實際安裝的 APK
* `修復` 編碼影像最大為 64 MiB, 支援檔案描述元和管線傳輸
* `修復` 版本日期保持統一的英文格式
* `最佳化` 發行下載檔案產生前驗證 APK 版本, 簽章與完整變體集合
* `最佳化` 影像最多包含 16777216 個像素, 原始影像緩衝區上限為 64 MiB

# v1.0.3

###### 2026/09/12

* `修復` 進程首次文字檢測使用較矮圖片 (如 1000 x 320) 時 Paddle Lite 崩潰 (SIGSEGV); 現在首次真實檢測前會先用 960 x 960 空白圖預熱檢測器一次

# v1.0.2

###### 2026/09/12

* `修復` Paddle OCR 原生依賴清理開關未初始化時 `clean` 任務執行失敗
* `最佳化` 同步 OpenCV 4.8.0 原生程式庫至 NDK r28c (Clang 19.0.1) 重新建置版本 (donor: AutoJs6-Plugin-OpenCV), 4 個 ABI 的 `libopencv_java4.so` 保持 16 KB `PT_LOAD` 對齊並附帶 provenance 清單

# v1.0.1

###### 2026/09/11

* `最佳化` 建置階段校驗 64 位原生函式庫的 16 KB 頁面大小對齊, 檢查 manifest 契約並輸出 JSON 報告

# v1.0.0

###### 2026/09/01

* `新增` Paddle OCR (PP-OCRv3) 外掛服務, 外掛 ID 為 `paddle-ocr-pp-ocrv3`, 引擎為 `paddle-ocr`, 變體為 `v3`
* `新增` 支援透過 `org.autojs.plugin.PADDLE_OCR` 發現並呼叫外掛
* `新增` 支援 `ocr.paddle.recognizeText(image)` 文字辨識和 `ocr.paddle.detect(image)` 文字偵測, 涵蓋截圖, 本機影像檔案和原始 ARGB_8888 影像輸入
* `新增` 內建 PaddleOCR PP-OCRv3 CPU 模型, 基於 Paddle Lite 和 OpenCV 4.8.0 執行
* `新增` 外掛資訊, 使用說明, README 與 CHANGELOG 的多語言資源: 西班牙語/法語/俄語/阿拉伯語/日語/韓語/英語/簡體中文/香港繁體/台灣繁體
* `最佳化` 支援按 ABI 建置 APK, 包括 `arm64-v8a`/`armeabi-v7a` 以及 `universal` 通用包
* `最佳化` 發行 APK 檔名包含專案名, 版本號和 ABI 變體
* `最佳化` 統一 README 版式與 Gradle 平台版本管理方式

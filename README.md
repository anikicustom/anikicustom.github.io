# 3D 教學小工具

打開網頁就能用的 3D 教學小工具，不用安裝、不用登入。

### 工具（tools/）

| 工具 | 說明 | 版本 |
| --- | --- | --- |
| [照片變 3D 點雲](tools/pointcloud/) | 一張照片 → AI 估深度 → 點雲、網格、高斯潑濺，可下載 | v1.6 |
| [3D 檢視器](tools/viewer/) | 拖進模型看尺寸、面數、貼圖；支援 .glb .gltf .fbx .obj .stl .ply .spz .splat | v1.0 |
| [居家空氣流動規劃器](tools/airflow/) | 畫格局、放設備，看空氣怎麼流、哪間會悶 | v1.2 |
| [序列圖轉 MP4](tools/seq2mp4/) | Unreal MRQ 序列圖 → MP4，在瀏覽器裡轉檔 | v1.0 |
| [Low Poly 色票產生器](tools/lowpoly-palette/) | 設計圖 → 16 色 4×4 色票貼圖（原名攤車色票產生器） | v1.0 |
| [VRoid 直播小舞台](tools/vroid-stage/) | 載入 .vrm，表情、動作、攝影機追蹤，錄成 .vrma（互動工具） | v1.0 |

### 遊戲與互動（play/）

| 作品 | 說明 | 版本 |
| --- | --- | --- |
| [拆除大隊](play/demolition/) | 第一人稱拆除小遊戲，可拖入自己切好的 .glb | v1.0 |
| [萬芳醫院站街景](play/wanfang-street/) | 程式搭的 3D 街景，白天／夜晚／下雨，可當待機畫面 | v1.0 |

入口頁的卡片在 `index.html` 的 `tools` 陣列，`cat: 'tool'` 或 `cat: 'play'` 決定放在哪一區。

### VRoid 直播小舞台的預設角色
在 `tools/vroid-stage/` 放一個 `default.vrm`，頁面打開就會自動載入它；沒有這個檔就維持「把 .vrm 檔拖進來」。目前放的是站長自製的「NEET廢人」（作者 TTY，約 13 MB），頁尾有註明。換角色時只放自己做的或授權允許再散布的模型，並更新頁尾的角色來源。

每個作品的更新紀錄在各自資料夾的 `CHANGELOG.md`。

## 使用的開放資源
- 深度模型：Depth Anything V2 Small（ONNX 版本由 onnx-community 提供，透過 Hugging Face 載入）
- Transformers.js、three.js
- 3D 檢視器的 .spz 讀取照 Niantic 開源的 spz 格式（MIT）自己寫，沒有直接用它的程式

## 人數統計
每個新工具頁的 `</head>` 前都要加上這行 GoatCounter（後台：https://anikitools.goatcounter.com）：

```html
<script data-goatcounter="https://anikitools.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>
```

## 中 / EN 切換（新工具照這個做）
- 複製工具頁 `<script>` 裡的 i18n 小段：`KEY = 'aniki-tools-lang'`（全站共用）、右上角 `#langBtn`、`L(中文, English)`、`onLang(fn)`。
- 固定文字加 `data-t="key"`，在 EN 字典放英文；程式裡的訊息用 `L('中文', 'English')`。
- 入口頁 `tools` 陣列每個工具加 `name_en`、`desc_en`。

## 搜尋引擎和分享預覽（新頁照這個做）
- 根目錄的 `sitemap.xml` 列出所有頁面，新頁要加一行；`robots.txt` 指向它。
- 每頁 `<head>` 裡要有：`<title>作品名｜3D 教學小工具</title>`、`meta description`（一兩句寫實說明做什麼）、`link rel="canonical"`（這頁的完整網址）、`og:title`／`og:description`／`og:url` 和 `twitter:card` 那幾行。照現有工具頁複製改字即可。
- 分享預覽圖（`og:image`）還沒有，之後做好封面再補。

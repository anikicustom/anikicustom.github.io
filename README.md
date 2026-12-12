# 3D 教學小工具

打開網頁就能用的 3D 教學小工具，不用安裝、不用登入。

| 工具 | 說明 | 版本 |
| --- | --- | --- |
| [照片變 3D 點雲](tools/pointcloud/) | 一張照片 → AI 估深度 → 彩色點雲，可下載 .ply | v1.1 |

每個工具的更新紀錄在各自資料夾的 `CHANGELOG.md`。

## 使用的開放資源
- 深度模型：Depth Anything V2 Small（ONNX 版本由 onnx-community 提供，透過 Hugging Face 載入）
- Transformers.js、three.js

## 人數統計
每個新工具頁的 `</head>` 前都要加上這行 GoatCounter（後台：https://anikitools.goatcounter.com）：

```html
<script data-goatcounter="https://anikitools.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>
```

## 中 / EN 切換（新工具照這個做）
- 複製工具頁 `<script>` 裡的 i18n 小段：`KEY = 'aniki-tools-lang'`（全站共用）、右上角 `#langBtn`、`L(中文, English)`、`onLang(fn)`。
- 固定文字加 `data-t="key"`，在 EN 字典放英文；程式裡的訊息用 `L('中文', 'English')`。
- 入口頁 `tools` 陣列每個工具加 `name_en`、`desc_en`。

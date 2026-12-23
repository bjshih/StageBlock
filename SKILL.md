---
name: stageblock
description: Construct 1:1 3D theater stage models from venue technical specs and turn stage play scripts into interactive 3D blocking rehearsal rooms (virtual character blocks, auto-laid-out prop blocks, click-to-move editing, and director's-view MP4 exports). Use for StageBlock、舞台走位、劇場排練、3D 舞台場景、走位積木、舞台陳設佈置、導演席預演錄影.
---

# StageBlock — 3D 劇場走位與舞台陳設排練技能

將「場館技術資料」與「舞台劇劇本」結合，建立 1:1 實測比例的 3D 互動排練室，供導演、舞台監督（SM）與演員進行走位對位、陳設擺放與預演錄影。

## 核心工作流程

### 1. 場館 1:1 3D 舞台建模
從場館技術資料（PDF／平面圖／剖面圖）提取實測尺寸，以 **公尺（1m = 1 單位）**、**原點 `(0, 0, 0)` 位於鏡框線 `PL` 與中心線 `CL` 交點之舞台地板面** 建構：
- **主舞台與前緣（Apron）**：鏡框寬高、舞台深度、弧形前舞台凸出深度、舞台高出觀眾席高度、鋼棚（Grid）高度。
- **左右側台（SL / SR）**：總寬、結構柱尺寸與位置、卸貨出入口位置。
- **懸吊系統與布幕**：各支吊桿距 `PL` 距離、桿長、升降範圍、載重；眉幕、對開大幕、沿幕、翼幕、中隔幕、天幕（CYC）與音樂廳反響板模式。
- 產出標準 `.obj` / `.mtl` 網格檔與獨立互動網頁檢視器。

### 2. 劇本解析與 `blocking.json` 結構
將舞台劇本拆解為 **場次（Scene）→ 關鍵節拍（Cue）**，產出 `blocking.json`（並內嵌一份至 HTML 確保 `file://` 可離線開啟）：
- `characters`：角色名稱、代表色、身高（約 `1.62m–1.78m`）。
- `cues[]`：
  - `id`, `scene`, `song`, `cycColor`, `curtains`（`mainOpen`, `travelOpen`）, `note`
  - `props[]`：`{ name, x, z, w, h, d, color, rotY }`
  - `actors[]`：`{ name, x, z, facing, pose }`（`pose` 支援 `stand` / `sit` / `kneel` / `lie`）

### 3. 3D 劇場走位排練室互動規範
- **虛擬人物積木**：分色積木 + 頭頂角色名牌 + 地面黃色面向箭頭 + 青色選取光環；切換 Cue 時平滑移動（`lerp`）並繪製地面虛線移動軌跡。
- **舞台九宮格**：疊加 `USL/USC/USR`、`CSL/CS/CSR`、`DSL/DSC/DSR` 輔助對位線與 `1m` 網格。
- **舞台陳設積木**：支援依場次一鍵「自動依本場佈置陳設」、從常用尺寸範本新增、滑鼠點選黃色邊框、點擊地板移動、即時修改旋轉與寬高深尺寸、刪除，並支援匯出更新後的 `blocking.json`。
- **場館切換與建館精靈（比照 StageLight 三層架構）**：支援內建場館一鍵切換（屏東藝術館、屏東演藝廳實驗劇場、標準中型鏡框劇場）、下載／匯入場館規格 `.json` 範本，以及 30 秒快速輸入尺寸重建 3D 場館（對齊 `PL × CL` 原點、`1m = 1 單位` 座標系）。
- **劇本匯入與自動編排 Cue 精靈**：支援貼上或上傳 `.txt` / `.md` / `.json` 劇本，自動辨識場次、曲目、登場角色、左右上下舞台位置、姿態（站/坐/跪/倒）、陳設關鍵字與燈光氛圍，一鍵生成並套用至 3D 舞台。
- **背景影像投影（CYC）**：支援為每個 Cue 個別匯入或拖放圖片投影至 `12m × 7m` 天幕（自動壓縮並隨 `blocking.json` 匯出保存）。
- **舞台燈光氛圍（Lighting）**：支援黑燈／全亮環境亮度切換、追蹤燈（Follow Spot）自動鎖定角色跟隨、依館方真實燈位（貓道／燈桿／包廂）新增區域聚光、點擊地板對焦、濾色片色票與體積光錐顯示。
- **排練視角**：導演席（控台區）、俯視走位圖（Top-Down）、舞台正視、左右側台、等角透視。

### 4. 導演席預演錄影（MP4）
- 檢視器提供 `?record=1` 確定性逐幀模式（隱藏編輯面板，保留標題與下方 Cue 提示列）。
- 使用 Playwright（開啟 SwiftShader WebGL）逐幀呼叫 `window.renderRecordFrame(cueIdx, dt)`，將 JPEG 串流管線送入 `ffmpeg`（注意將 `stderr` 導向檔案或 `DEVNULL` 避免管線緩衝阻塞），搭配劇目配樂或 AI 旁白混音輸出 1280×720 MP4。

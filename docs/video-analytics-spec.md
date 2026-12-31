# 足球比賽影片分析系統 — 規格文件

> 版本：v0.1 草案
> 日期：2026-09-29
>
> **范围说明：这是一个独立专案，不在 Formation Corner 战术板 App 的 M1–M6 路线图内。**
> 本文件保留作为日后扩展的参考。

---

## 1. 概述

本系統讓使用者上傳足球比賽影片，自動偵測並追蹤場上球員，辨識所屬球隊與個人身分，並統計每位球員的比賽數據，包括跑動距離、傳球數、傳球成功率、射門次數與射正數。

### 1.1 目標

- 從影片自動產出球員層級的比賽統計
- 支援人工校正球員身分與事件，並據此重算統計
- 處理流程可水平擴展（GPU worker）

### 1.2 非目標（v1 不做）

- 即時（直播）分析
- 越位、犯規等裁判判定
- 多機位影片同步融合
- 球員姿態、觸球部位（左右腳、頭球）分析

---

## 2. 使用者與使用情境

| 角色 | 需求 |
|------|------|
| 教練／分析師 | 上傳比賽影片，查看每位球員數據與熱區圖 |
| 資料校對員 | 修正錯誤的球員 ID、補登或刪除事件 |
| 管理員 | 管理球隊、球員名單與系統任務 |

### 2.1 使用者故事

1. 作為教練，我可以上傳一場比賽影片並指定兩隊名單，處理完成後收到通知。
2. 作為教練，我可以查看每位球員的跑動距離、傳球數、傳球成功率、射門與射正數。
3. 作為校對員，我可以把某條軌跡重新指派給正確球員，系統會重算統計。
4. 作為校對員，我可以新增、刪除或修改事件（傳球、射門）。
5. 作為教練，我可以匯出統計結果（CSV / JSON）。

---

## 3. 功能需求

### 3.1 影片匯入

- 支援格式：MP4（H.264/H.265）、MOV、MKV
- 單檔上限：10 GB（可設定）
- 使用 multipart / 可續傳上傳（例如 tus 協定或 S3 multipart）
- 上傳時必填：比賽名稱、日期、主隊、客隊
- 選填：鏡頭類型（`tactical_fixed` 固定戰術機位 / `broadcast` 轉播畫面）、上下半場起始時間

### 3.2 影片處理管線

| 階段 | 說明 | 建議技術 |
|------|------|----------|
| 1. 前處理 | 轉檔、統一 FPS（建議 25fps）、鏡頭切換偵測 | FFmpeg、PySceneDetect |
| 2. 物件偵測 | 偵測球員、守門員、裁判、球 | YOLO（Ultralytics）/ RT-DETR，以足球資料集微調 |
| 3. 多目標追蹤 | 為每位球員產生連續 track ID | ByteTrack / BoT-SORT + Re-ID |
| 4. 分隊 | 依球衣外觀分成主隊、客隊、裁判 | SigLIP/CLIP embedding + UMAP + KMeans |
| 5. 背號辨識 | 讀取背號，依軌跡投票後對應名單 | PARSeq 等 OCR 模型 |
| 6. 球場校正 | 偵測球場關鍵點，計算 homography | 關鍵點偵測模型 + OpenCV |
| 7. 座標轉換 | 像素座標轉為球場座標（公尺） | homography 矩陣 |
| 8. 球追蹤 | 球的軌跡補點與平滑 | 插值 + Kalman 濾波 |
| 9. 事件偵測 | 判定控球、傳球、射門 | 規則引擎，可搭配 SoccerNet Action Spotting |
| 10. 統計計算 | 彙總球員數據 | 批次計算，存入 DB |

### 3.3 球員身分辨識

- 每條軌跡（tracklet）記錄：所屬隊伍、背號候選與信心分數
- 背號信心分數低於閾值（預設 0.7）時，標示為「待確認」
- 同一球員可對應多條 tracklet（因遮擋或鏡頭切換而中斷）
- 系統嘗試以 Re-ID 特徵合併 tracklet；合併信心不足時保留為獨立軌跡

### 3.4 人工校正

- 將 tracklet 指派或改派給某位球員
- 合併或拆分 tracklet
- 新增、刪除、修改事件（類型、時間、球員、結果）
- 所有校正寫入稽核紀錄（audit log）
- 校正後觸發該場比賽的統計重算
- 校正資料可匯出作為模型再訓練資料

### 3.5 統計報表

- 球員層級：見第 5 節定義
- 球隊層級：控球率、總傳球數、總射門數
- 視覺化：球員熱區圖、跑動軌跡、傳球網路圖
- 匯出：CSV、JSON

---

## 4. 系統架構

```
[Client / Web UI]
       │  REST API
       ▼
[API Server] ──── [PostgreSQL]
       │                │
       │ 建立任務       │ 讀寫結果
       ▼                │
[Message Queue] ──▶ [GPU Workers] ──▶ [Object Storage (S3/MinIO)]
  (Redis/Kafka)        │                 影片、中間產物、Parquet
                       ▼
               [Tracking Store]
             (Parquet / TimescaleDB)
```

### 4.1 元件說明

| 元件 | 職責 | 建議技術 |
|------|------|----------|
| API Server | 上傳、查詢、校正、任務管理 | FastAPI / Go |
| Message Queue | 任務派發與重試 | Celery + Redis、或 Kafka |
| GPU Worker | 執行 CV 管線 | Python、PyTorch、CUDA |
| Object Storage | 原始影片、轉檔結果、中間產物 | S3 / MinIO |
| PostgreSQL | 比賽、球員、事件、統計 | PostgreSQL 16+ |
| Tracking Store | 逐幀座標資料（量大） | Parquet on S3，或 TimescaleDB |
| 通知 | 處理完成通知 | WebSocket / Email / Webhook |

### 4.2 平行處理

- 影片依鏡頭切換點或固定長度（例如 5 分鐘，前後重疊 5 秒）切段
- 各段平行執行階段 2–8
- 合併階段：依重疊區間的 IoU 與 Re-ID 特徵銜接跨段軌跡
- 階段 9–10 在合併後對整場執行

### 4.3 任務狀態

```
UPLOADED → PREPROCESSING → DETECTING → TRACKING → IDENTIFYING
        → CALIBRATING → EVENT_DETECTION → AGGREGATING → COMPLETED
                                                     ↘ FAILED
```

每個階段完成後寫入 checkpoint，失敗時可從最後成功的階段重跑。

---

## 5. 統計定義

| 指標 | 定義 |
|------|------|
| 跑動距離 | 球員在球場座標中每幀位移的累加（公尺）。計算前以 Kalman 濾波平滑，並排除速度 > 12 m/s 的異常點 |
| 高速跑動距離 | 速度 > 5.5 m/s 區間的累計距離（閾值可設定） |
| 衝刺次數 | 速度 > 7 m/s 且持續 ≥ 1 秒的次數 |
| 最高速度 | 平滑後的最大瞬時速度（km/h） |
| 控球者 | 與球距離 < 1.5 m 且為最近者的球員，需持續 ≥ 3 幀 |
| 傳球 | 控球者由 A 變為 B，且中間無其他球員控球 |
| 傳球成功 | A 與 B 同隊 |
| 傳球失敗 | B 為對手，或球出界 |
| 傳球成功率 | 成功傳球數 ÷ 傳球總數 |
| 射門 | 球離開球員後速度 > 閾值（預設 15 m/s），且方向指向球門區域（球門寬度兩側各擴 5 m） |
| 射正 | 射門軌跡終點落在門框內，或被守門員擋下 |

> 所有閾值存於設定檔，可依影片解析度與機位調整。

---

## 6. 資料模型（PostgreSQL）

```sql
CREATE TABLE teams (
    id          UUID PRIMARY KEY,
    name        TEXT NOT NULL
);

CREATE TABLE players (
    id          UUID PRIMARY KEY,
    team_id     UUID REFERENCES teams(id),
    name        TEXT NOT NULL,
    jersey_no   SMALLINT
);

CREATE TABLE matches (
    id            UUID PRIMARY KEY,
    title         TEXT NOT NULL,
    match_date    DATE,
    home_team_id  UUID REFERENCES teams(id),
    away_team_id  UUID REFERENCES teams(id),
    camera_type   TEXT CHECK (camera_type IN ('tactical_fixed', 'broadcast')),
    video_uri     TEXT NOT NULL,
    fps           REAL,
    status        TEXT NOT NULL,
    created_at    TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE match_rosters (
    match_id    UUID REFERENCES matches(id),
    player_id   UUID REFERENCES players(id),
    jersey_no   SMALLINT,          -- 該場背號（可能與預設不同）
    PRIMARY KEY (match_id, player_id)
);

CREATE TABLE tracklets (
    id               UUID PRIMARY KEY,
    match_id         UUID REFERENCES matches(id),
    start_frame      INT NOT NULL,
    end_frame        INT NOT NULL,
    team_side        TEXT CHECK (team_side IN ('home', 'away', 'referee', 'unknown')),
    player_id        UUID REFERENCES players(id),   -- 可為 NULL（未辨識）
    id_confidence    REAL,
    id_source        TEXT CHECK (id_source IN ('auto', 'manual')),
    positions_uri    TEXT            -- 指向 Parquet 逐幀座標
);

CREATE TABLE events (
    id            UUID PRIMARY KEY,
    match_id      UUID REFERENCES matches(id),
    type          TEXT CHECK (type IN ('pass', 'shot')),
    frame         INT NOT NULL,
    player_id     UUID REFERENCES players(id),
    target_player_id UUID REFERENCES players(id),  -- 傳球接球者
    outcome       TEXT,              -- pass: success/fail；shot: on_target/off_target/blocked
    start_x REAL, start_y REAL, end_x REAL, end_y REAL,  -- 球場座標（公尺）
    confidence    REAL,
    source        TEXT CHECK (source IN ('auto', 'manual')),
    deleted       BOOLEAN DEFAULT false
);

CREATE TABLE player_match_stats (
    match_id          UUID REFERENCES matches(id),
    player_id         UUID REFERENCES players(id),
    distance_m        REAL,
    hsr_distance_m    REAL,
    sprints           INT,
    max_speed_kmh     REAL,
    passes            INT,
    passes_completed  INT,
    shots             INT,
    shots_on_target   INT,
    computed_at       TIMESTAMPTZ,
    PRIMARY KEY (match_id, player_id)
);

CREATE TABLE audit_logs (
    id          BIGSERIAL PRIMARY KEY,
    match_id    UUID,
    user_id     UUID,
    action      TEXT,
    target_type TEXT,
    target_id   UUID,
    before      JSONB,
    after       JSONB,
    created_at  TIMESTAMPTZ DEFAULT now()
);
```

### 6.1 逐幀座標（Parquet）

| 欄位 | 型別 | 說明 |
|------|------|------|
| frame | int32 | 幀號 |
| tracklet_id | string | 軌跡 ID |
| bbox_x1, bbox_y1, bbox_x2, bbox_y2 | float32 | 像素座標 |
| pitch_x, pitch_y | float32 | 球場座標（公尺），無法投影時為 null |
| confidence | float32 | 偵測信心 |

球的軌跡另存一個 Parquet，`tracklet_id` 固定為 `ball`。

---

## 7. API 規格

Base path：`/api/v1`

### 7.1 比賽與上傳

| Method | Path | 說明 |
|--------|------|------|
| POST | `/matches` | 建立比賽，回傳上傳 URL（presigned） |
| POST | `/matches/{id}/upload-complete` | 通知上傳完成，觸發處理 |
| GET | `/matches/{id}` | 取得比賽資訊與處理狀態 |
| GET | `/matches/{id}/progress` | 處理進度（階段、百分比） |
| POST | `/matches/{id}/reprocess` | 從指定階段重跑 |

### 7.2 名單

| Method | Path | 說明 |
|--------|------|------|
| PUT | `/matches/{id}/roster` | 設定兩隊出場名單與背號 |

### 7.3 軌跡與校正

| Method | Path | 說明 |
|--------|------|------|
| GET | `/matches/{id}/tracklets` | 列出軌跡，可篩選 `unassigned`、`low_confidence` |
| PATCH | `/tracklets/{id}` | 指派球員 `{ "player_id": "..." }` |
| POST | `/tracklets/merge` | 合併 `{ "tracklet_ids": [...] }` |
| POST | `/tracklets/{id}/split` | 於指定幀拆分 `{ "frame": 12345 }` |

### 7.4 事件

| Method | Path | 說明 |
|--------|------|------|
| GET | `/matches/{id}/events` | 列出事件，可篩選類型、球員 |
| POST | `/matches/{id}/events` | 手動新增事件 |
| PATCH | `/events/{id}` | 修改事件 |
| DELETE | `/events/{id}` | 軟刪除事件 |

### 7.5 統計

| Method | Path | 說明 |
|--------|------|------|
| GET | `/matches/{id}/stats/players` | 球員統計 |
| GET | `/matches/{id}/stats/teams` | 球隊統計 |
| GET | `/matches/{id}/players/{pid}/heatmap` | 熱區圖資料（網格計數） |
| GET | `/matches/{id}/export?format=csv\|json` | 匯出 |
| POST | `/matches/{id}/stats/recompute` | 手動觸發重算 |

### 7.6 範例回應

```json
GET /api/v1/matches/{id}/stats/players

{
  "match_id": "5f1c...",
  "computed_at": "2026-09-29T10:12:00+08:00",
  "players": [
    {
      "player_id": "a12b...",
      "name": "王小明",
      "team": "home",
      "jersey_no": 10,
      "distance_m": 10432.5,
      "hsr_distance_m": 812.3,
      "sprints": 21,
      "max_speed_kmh": 31.4,
      "passes": 48,
      "passes_completed": 41,
      "pass_accuracy": 0.854,
      "shots": 4,
      "shots_on_target": 2,
      "data_quality": {
        "tracked_ratio": 0.87,
        "id_confidence_avg": 0.91
      }
    }
  ]
}
```

`data_quality.tracked_ratio`：該球員有軌跡覆蓋的時間比例，讓使用者判斷數據可信度。

---

## 8. 非功能需求

| 項目 | 目標 |
|------|------|
| 處理時間 | 90 分鐘影片，單張 A10 等級 GPU ≤ 2 小時；4 worker 平行 ≤ 40 分鐘 |
| 可擴展性 | worker 無狀態，可依佇列長度自動擴縮 |
| 可靠性 | 階段 checkpoint，失敗自動重試 3 次 |
| 儲存 | 原始影片保留 90 天（可設定）；統計與事件永久保留 |
| 安全 | JWT 驗證；影片以 presigned URL 存取；依球隊做資料隔離 |
| 可觀測性 | 每階段耗時、GPU 使用率、失敗率指標（Prometheus） |

---

## 9. 準確率指標與驗收

建立標註好的驗證集（至少 3 場完整比賽），以下列指標驗收：

| 項目 | 指標 | v1 目標 |
|------|------|---------|
| 球員偵測 | mAP@0.5 | ≥ 0.90 |
| 追蹤 | HOTA / IDF1 | IDF1 ≥ 0.70 |
| 分隊 | 準確率 | ≥ 0.95 |
| 背號辨識 | 軌跡層級準確率 | ≥ 0.80 |
| 跑動距離 | 與 GPS 背心資料的誤差 | ≤ 5%（固定機位） |
| 傳球偵測 | Precision / Recall | 各 ≥ 0.80 |
| 射門偵測 | Precision / Recall | 各 ≥ 0.85 |

---

## 10. 里程碑

| 階段 | 範圍 | 預估 |
|------|------|------|
| M1 — PoC | 固定機位影片；偵測、追蹤、分隊、球場投影；輸出跑動距離 | 4 週 |
| M2 — 事件 | 球追蹤、控球判定、傳球與射門偵測 | 4 週 |
| M3 — 身分 | 背號辨識、名單對應、tracklet 合併 | 3 週 |
| M4 — 產品化 | API、任務佇列、校正 UI、匯出 | 4 週 |
| M5 — 轉播畫面 | 鏡頭切換處理、動態 homography | 4 週 |

---

## 11. 風險

| 風險 | 影響 | 緩解 |
|------|------|------|
| 遮擋與鏡頭切換導致 ID 交換 | 個人數據錯誤 | Re-ID 合併 + 人工校正 + 資料品質指標 |
| 背號不可見（遠景、角度） | 無法辨識個人 | 軌跡投票；保留待確認狀態 |
| 轉播畫面不含全場 | 跑動距離低估 | v1 優先支援固定機位；報表標示覆蓋率 |
| 球小且模糊，常被遮擋 | 事件漏判 | 高解析度輸入、軌跡插值、Action Spotting 交叉驗證 |
| 兩隊球衣顏色相近 | 分隊錯誤 | 以 embedding 取代純顏色；允許手動指定 |
| GPU 成本 | 營運成本高 | 抽幀偵測 + 追蹤補幀；使用 spot instance |

---

## 12. 待決問題

1. v1 是否只支援固定戰術機位？
2. 是否需要與 GPS 背心資料整合以做校準？
3. 使用者規模與預期每日處理場次？（影響 GPU 配置）
4. 部署環境：雲端（AWS/GCP）或地端？
5. 名單資料來源：手動輸入或串接外部賽事資料 API？
6. 是否需要多租戶（多球隊／俱樂部）隔離？

---

## 附錄 A：參考資源

- Ultralytics YOLO
- Roboflow `supervision` 函式庫與 sports 範例專案
- SoccerNet（資料集、Tracking、Action Spotting、Camera Calibration 挑戰）
- ByteTrack、BoT-SORT
- PARSeq（文字辨識）

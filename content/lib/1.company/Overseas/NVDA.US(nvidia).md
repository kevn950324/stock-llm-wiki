---
title: "NVDA.US(nvidia)"
ticker: "NVDA"
market: US
exchange: NASDAQ
sector: AI 晶片 / GPU
tags:
  - 公司/NVIDIA
  - 技術/GPU
  - 技術/CoWoS
  - 供應鏈/先進封裝載板
  - 環節/IC設計
  - 產業/半導體
  - 產業/AI伺服器
updated: 2026-06-25
aliases:
  - NVIDIA
  - 輝達
related_companies:
  - "[[2330_台積電（市）]]"
  - "[[3037_欣興（市）]]"
  - "[[8046_南電（市）]]"
  - "[[AMKR.US(amkor)]]"
---

# NVDA.US(nvidia)

> [!note] 本頁範圍說明
> 本頁僅就本次 ingest 涵蓋的主題 — **CoWoS / Rubin 供應鏈脈絡** — 記錄 NVIDIA 的角色。NVIDIA 的 GPU 路線（Hopper / Blackwell / Rubin / 下一代）、CUDA 軟體 stack、資料中心策略、汽車等其他主題等之後 ingest 對應主題的來源時再補。
>
> **內容單薄警告**：本次來源（[[報告_其他_玻璃基板_20260511]]）對 NVIDIA 的描述為兩個關鍵點（CoWoS/HBM 包攬份額 + Rubin 外溢），故本頁深度有限，不代表 NVIDIA 業務全貌。

## 基本資料
NVIDIA（輝達），全球 AI GPU 龍頭。本次主題範圍內的角色是**全球 CoWoS / HBM 產能主要消耗者**，且其 Rubin 世代已出現 CoWoS **產能外溢**訊號。

主要資料來源：[[報告_其他_玻璃基板_20260511]]（國金證券，2026-05-11）。

## 核心技術／競爭優勢（本次範圍）

- **CoWoS / HBM 雙資源主導**：[[NVDA.US(nvidia)]]、Google、AMD、Amazon 四家共占 [[2330_台積電（市）]] CoWoS / HBM **90% / 92%** 產能（國金引 Epoch AI 2025 數據；claim 類型 estimate、信心中）
- **Rubin 部分 CoWoS 外溢**：Rubin 世代部分 CoWoS 訂單外包给 [[AMKR.US(amkor)]] 與日月光，反映 TSMC CoWoS 產能仍不足以應付需求（claim 類型 fact、信心中）
- **ABF 載板需求驅動**：透過 TSMC CoWoS → 由 [[3037_欣興（市）]]、[[8046_南電（市）]] 等 ABF 載板廠供應

## 產品與應用（本次範圍）

| 產品 / 服務 | 應用 | 上游製造 |
|-------------|------|----------|
| AI GPU（Hopper / Blackwell / Rubin） | 資料中心 / AI 訓練與推論 | [[2330_台積電（市）]] CoWoS + [[3037_欣興（市）]] / [[8046_南電（市）]] ABF 載板 |
| Rubin 部分 CoWoS（外溢部分） | 同上 | [[AMKR.US(amkor)]] + 日月光（OSAT 外包） |

## 圖片 / 架構圖

![[報告_其他_玻璃基板_20260511_005.png]]
> 頭部企業包攬 CoWoS / HBM 產能：NVIDIA、Google、AMD、Amazon 共占 90%/92%（來源：國金證券，原引 Epoch AI）

```mermaid
flowchart LR
    A[3037 欣興 + 8046 南電<br/>ABF 載板] --> B[2330 台積電<br/>CoWoS 主代工]
    B --> C[NVIDIA AI GPU<br/>Hopper / Blackwell / Rubin]
    B -.Rubin 部分外溢.-> D[Amkor + 日月光<br/>OSAT 外包]
    D --> C
    C --> E[AI 資料中心客戶<br/>含 Google / AMD / Amazon<br/>四家共占 90%/92% 產能]

    classDef material fill:#b2f2bb,stroke:#222,color:#000
    classDef core fill:#a5d8ff,stroke:#222,color:#000
    classDef customer fill:#fff3bf,stroke:#222,color:#000
    classDef outsource fill:#ffd8a8,stroke:#222,color:#000

    class A material
    class B core
    class C,E customer
    class D outsource
```

## EPS 記錄
（本次來源未涉及）

| 季度 | EPS (USD) | YoY | 備註 |
|------|-----------|-----|------|
| — | — | — | 本次來源未揭露 |

## EPS 預估
（本次來源未涉及）

## 目標價與評等
（本次來源未涉及）

## 時間軸（本次範圍）

| 時間 | 事件 | 類型 | 重要性 | 備註 |
|------|------|------|--------|------|
| 2025 | 與 Google/AMD/Amazon 共占 TSMC CoWoS/HBM 90%/92% 產能 | 產能分配 | ⭐⭐⭐ | 國金引 Epoch AI 數據 |
| 2026（Rubin 時程） | Rubin 部分 CoWoS 外包给 [[AMKR.US(amkor)]] 與日月光 | 供應鏈外溢 | ⭐⭐⭐ | TSMC CoWoS 產能不足首次公開信號 |

## 供應鏈位置
- **上游晶圓代工**：[[2330_台積電（市）]]（CoWoS 主代工）
- **上游 ABF 載板**：[[3037_欣興（市）]]、[[8046_南電（市）]]、Ibiden（日）、Shinko（日）
- **上游 OSAT（Rubin 外溢）**：[[AMKR.US(amkor)]]、日月光（3711.TW，未建頁）
- **下游 AI 資料中心客戶**：Google、AMD、Amazon 等（與 NVIDIA 共同占用 CoWoS/HBM 產能）
- **所屬供應鏈**：[[供應鏈_先進封裝載板]]

## 相關公司

| 公司 | 關係 | 說明 |
|------|------|------|
| [[2330_台積電（市）]] | 上游主代工 | CoWoS 主代工，Rubin 部分外溢出口 |
| [[3037_欣興（市）]] | 上游 ABF 載板 | 載板供應，Ajinomoto 漲價傳導至此 |
| [[8046_南電（市）]] | 上游 ABF 載板 | 同上 |
| [[AMKR.US(amkor)]] | 上游 OSAT / Rubin 外包 | 接 TSMC CoWoS 外溢的 OSAT 之一 |

> [!warning] 風險與注意事項（本次範圍）
> - **CoWoS 產能瓶頸**：雖然 TSMC 擴產（2024 ~3.5 萬 → 2027 ~17 萬月產能），但 Rubin 已被迫外溢，後續需求增速是否能被吸收待觀察
> - **玻璃基板路線間接影響**：若 [[2330_台積電（市）]] CoPoS 或 [[INTC.US(intel)]] 3DGS 量產順利，NVIDIA 未來世代是否轉用玻璃基板未明（claim 類型 thesis、信心低，本次來源未直接點到 NVIDIA 與玻璃基板的關係）
> - **資料來源限制**：本次只有國金證券二手引述。NVIDIA 自家對 CoWoS / Rubin / HBM 規劃應另查 NVIDIA 法說與 Computex / GTC 發表

## 來源
- [[報告_其他_玻璃基板_20260511]]（國金證券「玻璃基板行業深度」，2026-05-11；分析師李陽 S1130524120003）

## 相關頁面

- [[技術_ABF載板]]
- [[技術_玻璃基板]]

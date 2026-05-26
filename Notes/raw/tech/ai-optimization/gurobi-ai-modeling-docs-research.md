# Raw Research：Gurobi AI Modeling Documentation

**來源：** https://gurobi-ai-modeling.readthedocs.io/en/latest/
**日期：** 2026-05-24

---

## 一、定位與目標

- 面向**沒有 OR 背景的軟體工程師**，用 GenAI 降低數學規劃的門檻
- 目標：讓使用者理解 GenAI 在數學建模上的能力與限制
- 定位不是取代專業，而是「入口」：先用 AI 建模，再慢慢學習自己修改

---

## 二、核心工作流程（4 步驟）

1. **Recognize**：識別問題是否屬於最佳化問題（用「最佳化視角」看日常挑戰）
2. **Identify**：拆解要素（目標函數、決策變數、限制式、資料）
3. **Formulate**：撰寫清晰、明確的 Prompt
4. **Generate → Solve → Interpret**：生成模型 → 執行求解 → 解讀結果

工具分工：
- **Gurobi AI Modeling Prompt Engineer** → 協助步驟 1-3（問題描述）
- **Gurobi AI Modeling Assistant** → 執行步驟 4（建模 + 求解）

---

## 三、A Deeper Look：LLM 建模技術細節

### 三大技術支柱

#### 1. Prompt Engineering（提示詞工程）
- 給 LLM **指派角色（Persona）**：「你是一位資深最佳化專家」比通用 Prompt 效果好
- 不可含糊，需明確說明：目標、變數、限制、資料格式

#### 2. Answer Engineering（輸出格式工程）
- LLM 輸出每次不同 → 用**固定模板結構**提升一致性
- 建議要求 LLM 回應分三段：
  1. Problem Definition（問題定義）
  2. Model Building & Solving（建模與求解）
  3. Results Interpretation（解讀結果）

#### 3. Chain-of-Thought（CoT）分步推理

| 步驟 | 動作 |
|------|------|
| 1 | Question Interpretation（理解輸入資料）|
| 2 | Mathematical Representation（轉換為正式數學符號）|
| 3 | Model Generation（生成可執行程式碼）|
| 4 | Results Analysis（提取並解釋解答）|

### 實作建議
- 要求 LLM **先輸出數學符號，再生成程式碼**（精確度更高）
- 讓 LLM 讀取附件資料檔（CSV 等）而非手動複製貼上
- 開啟 server-side code execution 以獲得即時錯誤回饋
- 引導 LLM 選擇正確變數型態（整數 vs 浮點數）
- 要求 LLM 用業務語言解釋最終結果

---

## 四、Custom GPT 工具

### Gurobi AI Modeling Assistant（主要工具）
- 內建 gurobipy Python wheel，可 server-side 執行
- 引導用戶從問題描述到求解到結果解釋

### Gurobi AI Modeling Prompt Engineer
- 幫助用戶識別問題、拆解要素、生成標準 Prompt

### Gurobot
- 給已有 Gurobi 經驗者的通用問答工具
- **注意：答案可能不正確**，重要問題請走官方支援

### 標準 Prompt 模板格式
```
[角色與背景說明]
目標：最大化/最小化 [xxx]
限制條件：
  1. ...
  2. ...
資料：[CSV 或附件]
```

---

## 五、應用場景（Use Cases）

### 軟體工程領域

| 角色 | 典型優化問題 |
|------|-------------|
| DevOps | 部署排程、雲端工作負載分配、故障響應優先級 |
| Backend | 廣告選擇/收益最大化、A/B 測試、動態定價、microservice 路由 |
| Data Engineer | Spark 作業排程、Kafka partition 分配、Snowflake 儲存分配、ETL 排程 |

### 其他領域
- 健身教練：個人訓練計畫
- 房地產：用地規劃 ROI 最佳化
- 農業：輪作計畫
- 綠能：再生能源系統效率最大化
- 電視排程：廣告時段優化

---

## 六、Tips & Pitfalls

### 常見問題分類（8 大類）
1. Prompt 含糊 → 模型歧義
2. LLM 非預期行為（幻覺）
3. 變數可分性問題（整數 vs 連續）
4. 不必要的複雜性（過度建模）
5. 資料提供不完整
6. 技術性問題（API 呼叫錯誤等）
7. gurobipy 特定問題
8. 其他邊緣情況

### Case Studies（LLM 出錯案例）
- 供需場景建模失敗
- 時序複雜性處理錯誤
- 3D 空間問題
- EC2 雲端配置問題

### 模型進步觀察
- OpenAI o1 / o3-mini 顯著改善，「幾乎能解決所有案例」
- 舊版模型錯誤案例保留作為教學素材

---

## 七、測試與驗證方法論

| 方法 | 說明 |
|------|------|
| Objective Value Review | 目標函數值是否合理？ |
| Solution Visualization | 用圖表（LLM 生成）視覺化確認 |
| Constraint Verification | 要求 LLM 寫驗證程式，確認所有限制式被滿足 |
| Edge Case Testing | 測試全零、邊界值、已知可行解 |

**問題處理原則：**  
發現錯誤時，不要在程式碼層面打補丁 → **重新審視 Prompt 是否符合最佳實踐**

---

## 八、Optimization vs Machine Learning

| 面向 | ML | 數學規劃 |
|------|-----|---------|
| 目的 | 預測（Predictive）| 決策（Prescriptive）|
| 方式 | 命令式（定義模型結構）| 宣告式（定義目標+限制）|
| 資料用途 | 訓練（Pattern Recognition）| 輸入參數（成本、機率等）|
| 適用 | 圖像識別、語言、推薦 | 物流、財務、排程、供應鏈 |

**互補關係：** ML 預測（天氣）→ 優化決策（運輸路徑）

---

## 九、建模基礎

### 問題陳述三要素
1. 做什麼決策？（Decision Variables）
2. 有什麼限制？（Constraints）
3. 如何定義「最好」？（Objective）

### 模型四元素
- **決策變數**：continuous / integer / binary
- **限制式**：關係與邊界
- **目標函數**：min / max
- **參數與資料**：具體數值輸入

**LLM 的角色：** 將 Problem Statement → Mathematical Model → Code  
風險：LLM 可能遺漏「不言而喻」的結構性限制 → 需仔細審查

---

## 十、影片補充：Gurobi Generative AI 實際 Demo（兩段影片）

> 來源：官方示範影片（零件運輸問題案例）  
> 日期補充：2026-05-26

### 10.1 兩階段 Agent 分工（更細節）

| Agent | 職責 | 輸出 |
| --- | --- | --- |
| **Prompt Engineer GPT** | 對話式引導，確認問題是否適合最佳化；識別問題原型 | 結構化 Problem Statement（文字） |
| **Modeling Assistant GPT** | 接收 Problem Statement，轉成數學公式 + gurobipy + 求解 | 最優解 + 洞察說明 |

**關鍵觀察**：兩個 Agent 之間的橋樑是「Problem Statement」文件，這份文件是 Prompt Engineer 的輸出、Modeling Assistant 的輸入。與本研究 5-Stage Pipeline 中 Stage 3（Key Info JSON）作為中間層的概念類似。

---

### 10.2 Prompt Engineer 的具體行為

- **引導四個要素**：透過對話確認 Objective / Constraints / Decisions / Data
- **問題原型識別（Model Prototype）**：影片中將「工廠 → 配送中心」問題自動識別為「Transportation Problem」
- **補全使用者沒說到的條件**：例如生產設施有 Min/Max 產量限制（使用者描述時可能遺漏）
- **輸出格式**：正式的 Problem Statement，包含：
  - 目標函數描述（最小化總運輸成本）
  - 決策變數定義（各工廠→各配送中心的運量）
  - 限制條件清單（需求滿足、產能上下限、路徑可用性）

---

### 10.3 Modeling Assistant 的具體行為

1. **代數建模**：定義 Sets / Parameters / Variables / Objective / Constraints（與本研究 Stage 3 Key Info Extraction 結構相同）
2. **gurobipy 程式碼生成**：自動完整生成，包含數據讀取邏輯
3. **數據整合**：支援使用者直接貼 CSV / 表格數據，助手自動解析並代入模型
4. **求解與解讀**：呼叫 Gurobi Optimizer → 回傳最優解 + 以自然語言說明決策洞察（各工廠配送量）

---

### 10.4 實際案例：零件（Widgets）運輸問題

```text
問題：
  工廠（供給方）→ 配送中心（需求方）
  目標：最小化總運輸成本

決策變數：
  x[i,j] = 從工廠 i 運送到配送中心 j 的數量

約束條件：
  1. 各配送中心需求必須完全滿足
  2. 各工廠有產量上限（Max）與下限（Min）
  3. 某些運輸路徑不可用或有成本限制

建模結果（Modeling Assistant 生成）：
  Min  Σ cost[i,j] * x[i,j]
  s.t. Σ x[i,j] >= demand[j]     ∀j   (需求滿足)
       min_cap[i] <= Σ x[i,j] <= max_cap[i]  ∀i  (產能限制)
       x[i,j] >= 0                            (非負)
```

---

### 10.5 對本研究的啟示

| 面向 | Gurobi Demo 的做法 | 本研究的對應 |
| --- | --- | --- |
| 兩階段分工 | Prompt Engineer → Modeling Assistant | Stage 1-3（語意處理）→ Stage 4-5（建模+程式碼） |
| 中間文件 | Problem Statement（文字） | Stage 3 Key Info JSON（結構化） |
| 問題原型識別 | GPT 自動識別（如 Transportation Problem） | RAG 從 Vector DB 檢索相似 AMPL template |
| 數據整合 | 使用者貼 CSV，GPT 解析 | DBCtrl 直接連 Oracle 讀取（更自動化） |
| 輸出語言 | gurobipy（Python） | C# OptEngine（企業友善） |

**核心差距**：Gurobi 的流程到 gurobipy 就結束。本研究多一層 Stage 4 AMPL 中間層，再到 Stage 5 C# Code，提供 Solver 可移植性與企業 C# 整合。

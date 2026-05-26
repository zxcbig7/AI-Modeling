---
type: concept
domain: tech
tags: [CPLEX, Gurobi, LLM, optimization, AI-modeling, DOcplex, gurobipy, watsonx, ChatGPT]
sources:
  - raw/tech/ai-optimization/gurobi-ai-modeling-docs-research.md
  - https://gurobi-ai-modeling.readthedocs.io
  - https://medium.com/ibm-data-ai/using-watsonx-ai-to-solve-a-decision-optimization-problem-for-telephone-production-c7b8ae71778f
  - https://ibmdecisionoptimization.github.io/docplex-doc/
created: 2026-05-25
updated: 2026-05-25
---

# CPLEX vs Gurobi × AI Modeling

> 兩大商業最佳化 Solver 如何整合 LLM/GenAI，讓非專業人士也能建立數學規劃模型。

---

## 一、定位對比

| 面向 | IBM CPLEX (watsonx DO) | Gurobi AI Modeling |
|------|------------------------|-------------------|
| 品牌定位 | 企業級 AI 決策平台（Cloud + On-Prem）| 學術/工程友善的優化工具 + GenAI 入口 |
| LLM 整合方式 | 透過 **watsonx.ai** 呼叫基礎模型生成 DOcplex 程式碼 | **ChatGPT Custom GPT**（AI Modeling Assistant）內建 gurobipy wheel |
| 主要使用者 | 企業資料科學家、IT 部門、OR 顧問 | 軟體工程師、新手 OR 使用者、學術研究者 |
| 程式庫 | `docplex`（Python） / OPL（專用語言） | `gurobipy`（Python）|
| 執行環境 | watsonx Studio / Watson Machine Learning | ChatGPT server-side（Custom GPT 內部執行）|
| 授權 | 商業授權（Academic / Startup 方案） | 商業授權（Academic / Startup 方案）|

---

## 二、IBM CPLEX × AI Modeling

### 2.1 技術架構

```
自然語言問題描述
        ↓
  [watsonx.ai Prompt Lab]
   LLM（Mixtral / Granite / GPT-4...）
        ↓ 生成 DOcplex Python 程式碼
  [Watson Studio Notebook]
   執行 docplex / OPL 模型
        ↓
  [CPLEX Solver]
   數值求解（LP / MIP / CP）
        ↓
  最佳解 + 視覺化報告
```

### 2.2 核心工具

#### DOcplex（主要 Python API）
```python
from docplex.mp.model import Model

mdl = Model(name='telephone_production')

# 決策變數
desk  = mdl.continuous_var(name='desk',  lb=100)
cell  = mdl.continuous_var(name='cell',  lb=100)

# 限制式
mdl.add_constraint(0.2*desk + 0.4*cell <= 400, 'assembly')
mdl.add_constraint(0.5*desk + 0.4*cell <= 490, 'painting')

# 目標函數
mdl.maximize(12*desk + 20*cell)

solution = mdl.solve()
print(f"Desk: {solution[desk]}, Cell: {solution[cell]}")
print(f"Profit: {mdl.objective_value}")
```

#### watsonx.ai 整合 Prompt 範例
```text
你是一位 Python 最佳化專家，使用 DOcplex 函式庫。
請根據以下問題建立一個線性規劃模型：

問題：電話製造商要最大化利潤
- 決策變數：桌機型（desk）和手機型（cell）的生產數量
- 最少各生產 100 台
- 組裝容量：0.2*desk + 0.4*cell ≤ 400 小時
- 上漆容量：0.5*desk + 0.4*cell ≤ 490 小時
- 利潤：每台桌機 $12，每台手機 $20

請輸出完整可執行的 DOcplex Python 程式碼。
```

### 2.3 操作流程（watsonx 平台）

```
Step 1 · Prompt Lab
  → 選擇 LLM 模型（Mixtral 8x7b / Granite / GPT-4）
  → 輸入問題描述 Prompt
  → 取得 DOcplex 程式碼

Step 2 · Watson Studio Notebook
  → 貼上生成的程式碼
  → 安裝 docplex：pip install docplex
  → 執行並連接 CPLEX Solver

Step 3 · Decision Optimization Experiment（UI 模式）
  → 無需寫程式
  → 介面輸入目標與約束
  → 匯入資料（CSV）
  → 點擊 Solve

Step 4 · 結果視覺化
  → 在 Notebook 或 DO Experiment 查看最佳解
  → 可匯出圖表報告
```

### 2.4 Decision Optimization Experiment（無程式碼介面）

IBM 提供 **DO Experiment UI**（Beta），讓使用者用圖形介面建模：

| 功能 | 說明 |
|------|------|
| 目標定義 | 下拉選單選 Minimize / Maximize + 欄位 |
| 約束輸入 | 表單式輸入，支援 CSV 匯入資料 |
| Solver 選擇 | CPLEX / CP Optimizer |
| 結果呈現 | 互動式圖表、KPI 卡片 |

> 🖼️ **介面截圖參考**：[IBM Decision Optimization Docs](https://dataplatform.cloud.ibm.com/docs/content/DO/DOWS-Cloud_home.html?context=wx)

### 2.5 Hybrid AI：ML 預測 + CPLEX 求解

IBM 的核心賣點是「預測 + 優化」的雙層架構：

```
歷史資料
    ↓
[ML 模型 / watsonx.ai]
 預測需求、風險、價格
    ↓ 預測值作為參數
[CPLEX 最佳化]
 在預測值約束下找最佳決策
    ↓
最佳行動方案
```

**典型應用**：
- 零售：預測需求 → 最佳化庫存補貨計畫
- 金融：預測風險 → 最佳化投資組合配置
- 公用事業：預測負載 → 智慧電網排程

---

## 三、Gurobi × AI Modeling

### 3.1 技術架構

```
自然語言問題描述
        ↓
[ChatGPT Custom GPT · AI Modeling Assistant]
  Prompt Engineering + Answer Engineering + CoT
        ↓ 生成 gurobipy 程式碼
[ChatGPT Server-side Execution]
  內建 gurobipy wheel，直接在 ChatGPT 執行
        ↓
[Gurobi Solver（雲端授權）]
  數值求解
        ↓
最佳解 + 業務語言解讀
```

### 3.2 Custom GPT 工具矩陣

| GPT 工具 | 定位 | 用途 |
|---------|------|------|
| **AI Modeling Prompt Engineer** | 問題識別 | 幫你把模糊想法拆成清晰的最佳化問題 |
| **AI Modeling Assistant** | 主要建模工具 | 完整 Prompt → 數學模型 → 程式碼 → 求解 → 解讀 |
| **Gurobot** | 通用問答 | 針對 Gurobi API/建模的 Q&A（⚠ 答案可能錯誤）|

### 3.3 標準 Prompt 結構

```markdown
## 背景
你是一位資深最佳化專家，使用 Python 和 gurobipy。

## 問題
[角色與業務情境描述]

## 目標
最大化/最小化 [具體量化指標]

## 限制條件
1. [限制一]
2. [限制二]
3. ...

## 資料
[CSV 格式 或 上傳檔案]
```

### 3.4 操作流程（AI Modeling Assistant）

```
Step 1 · 用 Prompt Engineer 澄清問題
  → 開啟 ChatGPT → Gurobi AI Modeling Prompt Engineer
  → 描述業務問題（「我想優化倉庫人力排班」）
  → GPT 提問澄清：目標是什麼？有哪些限制？有什麼資料？
  → 輸出結構化 Prompt

Step 2 · 用 AI Modeling Assistant 建模
  → 開啟 Gurobi AI Modeling Assistant
  → 貼入 Prompt + 上傳資料（CSV）
  → GPT 輸出：數學符號表示 → gurobipy 程式碼 → 執行求解

Step 3 · Server-side 執行（ChatGPT 內部）
  → 無需本地安裝 Gurobi
  → GPT 自動執行程式碼、發現錯誤自動修正
  → 輸出最佳解 + 業務解釋

Step 4 · 迭代優化
  → 「如果預算降低 10% 會怎樣？」
  → 「幫我畫成長條圖」
  → 對話式調整模型
```

### 3.5 gurobipy 程式碼範例

```python
import gurobipy as gp
from gurobipy import GRB

m = gp.Model("diet")

# 食物與資料
foods = ['hamburger', 'chicken', 'hot dog', 'fries', 'macaroni']
cost  = [2.49, 2.89, 1.50, 1.89, 2.09]
protein = [60, 8, 8, 0, 15]
calories = [410, 420, 560, 380, 320]

# 決策變數
x = m.addVars(foods, name="buy", lb=0)

# 目標：最小化費用
m.setObjective(gp.quicksum(cost[i]*x[foods[i]] for i in range(len(foods))), GRB.MINIMIZE)

# 限制：蛋白質、熱量
m.addConstr(gp.quicksum(protein[i]*x[foods[i]] for i in range(len(foods))) >= 91)
m.addConstr(gp.quicksum(calories[i]*x[foods[i]] for i in range(len(foods))) <= 2200)

m.optimize()

for v in m.getVars():
    if v.X > 0:
        print(f"{v.VarName}: {v.X:.2f}")
print(f"Total cost: ${m.ObjVal:.2f}")
```

### 3.6 LLM 三大建模技術（Gurobi 官方推薦）

| 技術 | 說明 | 實作 |
|------|------|------|
| **Prompt Engineering** | 給 LLM 指派專家角色 | `"你是資深最佳化專家..."` |
| **Answer Engineering** | 固定輸出模板結構 | 問題定義 → 建模+求解 → 結果解讀 |
| **Chain-of-Thought** | 強制分步推理 | 先輸出數學符號，再生成程式碼 |

> **關鍵發現**：要求 LLM **先輸出數學符號（LaTeX），再生成程式碼**，準確度顯著高於直接生成程式碼。

---

## 四、功能技術對比

| 技術面向 | IBM CPLEX | Gurobi |
|---------|-----------|--------|
| **LLM 整合層** | watsonx.ai（自選 LLM 模型） | ChatGPT Custom GPT（固定 GPT-4/o1）|
| **LLM 呼叫方式** | API 呼叫（Prompt Lab / SDK）| 對話介面（ChatGPT UI）|
| **模型執行** | Watson Studio / 本地 / WML | ChatGPT server-side（無需本地環境）|
| **程式語言** | Python (docplex) / OPL | Python (gurobipy) |
| **無程式碼選項** | ✅ DO Experiment UI | ❌（目前仍需理解 Prompt）|
| **Hybrid ML+Opt** | ✅ 深度整合（Watson ML）| ⚠ 需要自行整合 |
| **問題偵錯** | Notebook 手動除錯 | GPT 自動偵錯（Self-Correction）|
| **學習資源** | 官方文件 + Watson Academy | gurobi-ai-modeling.readthedocs.io |
| **授權費用** | 高（企業授權）| 中（Academic 免費）|
| **使用門檻** | 中（需了解 watsonx 平台）| 低（只需 ChatGPT Plus）|
| **Solver 類型** | CPLEX（MP）+ CP Optimizer（CP）| Gurobi（MIP/LP/QP）|
| **最新 LLM** | 可自選（Mixtral、Granite、GPT-4）| 依 ChatGPT 版本（o1/o3-mini 最強）|

---

## 五、AI Modeling 操作流程圖示說明

### Gurobi 流程圖（ChatGPT 介面）

```
用戶 ──→ ChatGPT Custom GPT
           │
           ├─ Prompt Engineer GPT
           │   問題識別 → 澄清問答 → 結構化 Prompt
           │
           └─ AI Modeling Assistant GPT
               │
               ├─ [Step 1] 讀取問題 + 資料
               ├─ [Step 2] 輸出數學符號（LaTeX）
               ├─ [Step 3] 生成 gurobipy Python 程式碼
               ├─ [Step 4] Server-side 執行求解
               ├─ [Step 5] 發現錯誤 → 自動修正（Self-Correction）
               └─ [Step 6] 解讀最佳解（業務語言）
```

> 🖼️ **實際介面**：
> - AI Modeling Assistant：https://chatgpt.com/g/g-g69cy3XAp-gurobi-ai-modeling-assistant
> - 操作示範文件：https://gurobi-ai-modeling.readthedocs.io/en/latest/intro-getting-started.html

### IBM CPLEX 流程圖（watsonx 平台）

```
用戶 ──→ watsonx.ai Prompt Lab
           │
           ├─ 選擇 LLM（Mixtral / Granite / GPT-4）
           ├─ 輸入問題描述 Prompt
           └─ 取得 DOcplex Python 程式碼
               │
               ↓
         Watson Studio Notebook
               │
               ├─ 執行 docplex 程式碼
               ├─ 連接 CPLEX Solver
               └─ 取得最佳解
               │
               ↓（可選）
         Decision Optimization Experiment
               │
               └─ UI 模式：無程式碼操作
```

> 🖼️ **實際介面**：
> - watsonx Decision Optimization：https://dataplatform.cloud.ibm.com/docs/content/DO/DOWS-Cloud_home.html?context=wx
> - Medium 操作範例（附截圖說明）：https://medium.com/ibm-data-ai/using-watsonx-ai-to-solve-a-decision-optimization-problem-for-telephone-production-c7b8ae71778f

---

## 六、選型建議

| 場景 | 推薦 |
|------|------|
| 快速驗證想法、個人學習 | **Gurobi** （ChatGPT Plus 即可）|
| 企業大規模部署、多系統整合 | **CPLEX** （watsonx 生態系）|
| 需要 ML 預測 + 最佳化決策 | **CPLEX** （Hybrid AI 深度整合）|
| 需要 CP（排班、約束問題）| **CPLEX** （CP Optimizer）|
| 軟體工程師自學最佳化 | **Gurobi** （文件完善、門檻低）|
| 需要最新 LLM 推理能力（o1）| **Gurobi** （ChatGPT o1/o3-mini）|
| 無程式碼 UI 操作 | **CPLEX** （DO Experiment UI）|

---

## 七、重要限制與警告

### 共同限制
- LLM 可能遺漏「不言而喻」的隱性約束，需人工審查
- LLM 可能發生幻覺（虛構 API 或錯誤數學）
- 複雜問題（時序、3D 空間、供需平衡）仍然容易出錯
- **不要在程式碼層打補丁** → 應該回頭修改 Prompt

### Gurobi 特定
- AI Modeling Assistant 依賴 ChatGPT 服務（資料送到 OpenAI）
- Gurobot 答案可能不正確，重要問題走官方論壇
- Custom GPT 只支援 GPT-4 / o1 系列

### CPLEX 特定
- watsonx 平台學習曲線較陡
- DO Experiment UI 仍是 Beta
- LLM 生成的 DOcplex 程式碼需要手動驗證

---

## 八、關鍵論文 / 資源

| 資源 | 連結 |
|------|------|
| Gurobi AI Modeling 官方文件 | https://gurobi-ai-modeling.readthedocs.io |
| Gurobi AI Modeling Assistant | https://chatgpt.com/g/g-g69cy3XAp |
| IBM DO + watsonx 操作範例 | https://medium.com/ibm-data-ai/using-watsonx-ai... |
| DOcplex 文件 | https://ibmdecisionoptimization.github.io/docplex-doc/ |
| OR-LLM-Agent 論文 | https://arxiv.org/html/2503.10009v1 |
| LLM × Optimization 綜覽 | https://arxiv.org/pdf/2405.10098 |

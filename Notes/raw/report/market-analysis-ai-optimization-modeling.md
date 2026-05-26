# AI × 數學規劃市場分析報告
**報告目的**：梳理主要求解器廠商的 AI 建模應用現況、對比本研究框架的定位、說明公司目標方向  
**日期**：2026-05-25

---

## Part 1｜市場分析：主要廠商 AI 建模應用

### 1.1 市場全景

```
商業廠商
├── Gurobi       → ChatGPT Custom GPT + gurobipy（建模導向）
├── IBM CPLEX    → watsonx DO + Prompt Lab（企業平台導向）
└── NVIDIA cuOpt → cuOpt Agent + NIM（GPU 加速 + 路由/物流導向）

開源工具庫
└── Google OR-Tools → CP-SAT / GLOP / VRP（無官方 LLM 整合，但支援 LLM 生成程式碼）

學術框架
├── OptiMUS      → Modular LLM Agents（MILP，NLP4LP benchmark）
├── OR-LLM-Agent → Reasoning LLM + 三階段分解（GPT-o1/DeepSeek-R1）
└── 本研究       → AMPL + OptEngine C# + RAG（本論文）
```

---

### 1.2 Gurobi AI Modeling

| 項目 | 說明 |
|---|---|
| **定位** | 學術/工程友善，LLM 降低 OR 門檻的入口工具 |
| **LLM** | ChatGPT GPT-4o / o1（Custom GPT） |
| **程式庫** | `gurobipy`（Python） |
| **執行方式** | ChatGPT server-side code execution，無需本地環境 |
| **核心工具** | AI Modeling Assistant、Prompt Engineer、Gurobot（三個 Custom GPT） |
| **主要用戶** | 軟體工程師、新手 OR 使用者 |

**技術流程**：
```
問題描述（NL）
    → Prompt Engineer GPT（問題拆解）
    → AI Modeling Assistant GPT（NL → 數學符號 → gurobipy → Solve → 解讀）
    → ChatGPT server-side 執行 + 自動 Self-Correction
```

**三大 LLM 技術**：Prompt Engineering（角色指派）+ Answer Engineering（輸出模板）+ Chain-of-Thought（先符號再程式碼）

**限制**：
- 資料送到 OpenAI（資安疑慮）
- 僅支援 ChatGPT GPT-4/o1，無法換 LLM
- 無 AML 中間層（直接生成 gurobipy，缺乏通用性）
- 無 RAG（Knowledge Base 外部知識補強）

---

### 1.3 IBM CPLEX × watsonx Decision Optimization

| 項目 | 說明 |
|---|---|
| **定位** | 企業 AI 決策平台，ML 預測 + 最佳化的雙層架構 |
| **LLM** | watsonx.ai 可選（Mixtral / Granite / GPT-4 等） |
| **程式庫** | `docplex`（Python）/ OPL（專用 AML） |
| **執行方式** | Watson Studio Notebook / WML / DO Experiment UI |
| **特點** | 無程式碼 UI（DO Experiment）、Hybrid ML+Opt、CP Optimizer |
| **主要用戶** | 企業資料科學家、IT 部門、OR 顧問 |

**技術流程**：
```
問題描述（NL）
    → watsonx.ai Prompt Lab（自選 LLM 生成 DOcplex 程式碼）
    → Watson Studio Notebook（執行 + CPLEX Solver）
    → 結果視覺化報告
    
（可選）→ DO Experiment UI（無程式碼拖拉介面）
```

**Hybrid AI 核心賣點**：
```
歷史資料 → ML 預測（需求/風險/價格）→ 預測值作為 CPLEX 參數 → 最佳決策
```

**限制**：
- 平台學習曲線陡
- DO Experiment UI 仍在 Beta
- LLM 生成的 DOcplex 需人工驗證，無自動 RAG 補強
- 授權費用高（企業方案）

---

### 1.4 NVIDIA cuOpt

| 項目 | 說明 |
|---|---|
| **定位** | GPU 加速求解引擎，專注物流/供應鏈路由問題 |
| **LLM** | cuOpt AI Agent（NIM LLM agents 作為 NL 前端） |
| **求解技術** | GPU 加速（CUDA），非傳統 MILP Solver |
| **執行方式** | NVIDIA NIM 微服務 + cuOpt API |
| **主要應用** | 路由最佳化（VRP）、供應鏈調度、物流配送 |
| **主要用戶** | 物流業、製造業、供應鏈管理 |

**技術流程**：
```
自然語言供應鏈需求
    → cuOpt AI Agent（多個 LLM agents）
    → NL → cuOpt API Code
    → GPU 加速求解（秒級，處理百萬變數規模）
    → 最佳化路由/配送方案
```

**特點**：
- GPU 加速，秒級求解大規模（百萬變數）問題
- 開源（不同於 Gurobi/CPLEX 商業授權）
- NL → Agent → cuOpt 是完整端對端 pipeline

**限制**：
- **不是通用 MILP**，專注 VRP/Routing/Scheduling 特定問題
- 需要 NVIDIA GPU 基礎設施
- 不適合一般企業 LP/MILP 問題（如資源分配、預算最佳化）

---

### 1.5 Google OR-Tools

| 項目 | 說明 |
|---|---|
| **定位** | Google 開源 OR 工具包，免費，社群廣泛使用 |
| **LLM 整合** | ❌ Google 官方無 LLM 建模整合，但 LLM 可生成 OR-Tools 程式碼 |
| **核心 Solver** | CP-SAT（約束規劃）、GLOP（LP）、PDLP（大規模 LP）、VRP Routing |
| **語言支援** | C++（核心）+ Python / C# / Java wrapper |
| **授權** | Apache 2.0 開源（完全免費） |
| **主要用途** | 排程、路由（VRP/TSP）、指派問題、bin packing、整數規劃 |
| **主要用戶** | 工程師、研究者、新創公司（零成本入門） |

**核心求解器比較**：

| Solver | 類型 | 特點 |
|---|---|---|
| **CP-SAT** | 約束規劃（CP） | 排程、班表、指派問題表現極佳；業界排名 SOTA |
| **GLOP** | 線性規劃（LP） | Google 自研 LP solver，大規模問題穩定 |
| **PDLP** | 大規模 LP | 用 First-Order Method，可處理超大型問題 |
| **VRP Routing** | 路由最佳化 | Vehicle Routing Problem 專用，類似 NVIDIA cuOpt |

**LLM 整合現況**：

- Google **官方未推出** NL → OR-Tools 建模產品
- 但 OR-Tools 有 Python / C# wrapper → LLM（ChatGPT / Claude / Gemini）皆可生成 OR-Tools 程式碼
- 學術研究（OR-LLM-Agent 等）常用 OR-Tools 或 gurobipy 作為 code 輸出目標
- 社群做法：用 LLM 描述問題 → 生成 CP-SAT Python 程式碼 → 直接執行

**技術流程（社群方式，非官方）**：

```
問題描述（NL）
    → LLM（Claude / ChatGPT / Gemini，任選）
    → 生成 OR-Tools CP-SAT / gurobipy 程式碼
    → 本地執行（完全免費，無 Solver 授權費）
```

**CP-SAT 程式碼範例**（LLM 可生成）：

```python
from ortools.sat.python import cp_model

model = cp_model.CpModel()

# 排班問題：3 個員工，3 個班次
num_employees, num_shifts = 3, 3
shifts = {}
for e in range(num_employees):
    for s in range(num_shifts):
        shifts[(e, s)] = model.NewBoolVar(f'shift_e{e}_s{s}')

# 每班至少 1 人
for s in range(num_shifts):
    model.AddAtLeastOne(shifts[(e, s)] for e in range(num_employees))

# 每人最多 1 班
for e in range(num_employees):
    model.AddAtMostOne(shifts[(e, s)] for s in range(num_shifts))

solver = cp_model.CpSolver()
status = solver.Solve(model)
```

**與商業 Solver 的關係**：

- OR-Tools 可以呼叫外部商業 Solver（CPLEX、Gurobi）作為後端
- 也可以純用開源 Solver（CP-SAT、GLOP、SCIP）→ **完全零成本**
- 適合預算有限但需要 OR 能力的場景

**限制**：

- 無內建 LLM 建模介面（需自己串接）
- CP-SAT 是約束規劃，不是 MILP Solver（數學建模方式不同）
- 大型 MILP 問題效能不如 Gurobi/CPLEX
- 無視覺化 UI、無企業支援（社群支援為主）

---

### 1.6 學術 / 開源框架對比

| 框架 | 機構 | LLM | 輸出 | 準確率（NLP4LP） |
|---|---|---|---|---|
| **OptiMUS** | 學術 | GPT-4 | Python (PuLP/Gurobi) | 86.6% |
| **OR-LLM-Agent** | 學術 | GPT-o1 / DeepSeek-R1 | Python | SOTA（ComplexLP）|
| **OptiTree** | 學術 | GPT-4 | Python | 改善複雜問題推理 |
| **本研究** | NYCU | Gemini 2.0 Flash | AMPL + C# OptEngine | **90.7%** |

---

### 1.7 市場定位矩陣

```
                    通用 MILP ←────────────────→ 特定領域
                         │                          │
  企業平台   IBM CPLEX ──┤                          │
                         │    本研究                 │
  工程友善   Gurobi ─────┤    ↗ AMPL + C# API        │
                         │                    NVIDIA cuOpt
  開源/學術  OptiMUS ────┤                    （VRP/物流）
                         │
  ─────────────────────────────────────────────────────
  無 LLM ←       OR-Tools（社群自接）        → 全自動 LLM
```

---

## Part 2｜本研究框架的差異化

### 2.1 本研究 vs 商業產品差異對比

| 面向 | Gurobi AI Modeling | IBM CPLEX | 本研究 |
|---|---|---|---|
| **AML 中間層** | ❌ 直接 gurobipy | ✅ OPL/DOcplex | ✅ **AMPL**（通用標準） |
| **LLM** | ChatGPT（固定） | watsonx 自選 | Gemini 2.0 Flash（可換）|
| **RAG 知識庫** | ❌ | ❌ | ✅ **有（AML templates + API docs）** |
| **Few-Shot CoT** | 基本 CoT | 基本 Prompt | ✅ **結構化 5-stage pipeline** |
| **程式碼語言** | Python | Python | ✅ **C#**（企業友善）|
| **資料庫整合** | ❌ | 需自行整合 | ✅ **Oracle/MySQL 原生支援** |
| **Solver 抽象** | 綁定 Gurobi | 綁定 CPLEX | ✅ **OptEngine（Gurobi/CPLEX 可換）** |
| **準確率** | 未公開（ChatGPT） | 未公開 | ✅ **90.7%（NLP4LP，269 題）** |
| **可本地部署** | ❌（依賴 OpenAI） | 部分（On-Prem） | ✅ **完全可控** |
| **開源** | ❌ | ❌ | ✅ github.com/zxcbig7/OMG-Modeling-Agent |

### 2.2 本研究的核心技術差異

**① AML 作為中間層（唯一採用 AMPL 的框架）**
```
商業產品：NL → LLM → gurobipy/DOcplex（Solver 綁定）
本研究：  NL → LLM → AMPL（通用 AML）→ C# OptEngine（Solver 可換）
```
AMPL 是國際標準 AML，生成的 `.mod` 文件可移植到任何 solver，不被 Gurobi/CPLEX 鎖定。

**② 5-Stage Transformation Pipeline（比商業產品更細粒度）**
```
Stage 1｜Simplification   → 去除冗餘、澄清模糊語義
Stage 2｜Standardization  → 建立 Terminology Mapping Table
Stage 3｜Key Info Extract → JSON 結構（Sets/Params/Variables/Objective/Constraints）
Stage 4｜AML Generation   → AMPL .mod + .dat 文件
Stage 5｜Code Synthesis   → C# OptEngine 完整專案（8 個程式碼模組）
```
商業產品通常是「一步到位」（NL → Code），本研究的分步設計讓每一層可獨立驗證。

**③ RAG + Few-Shot CoT（雙重 LLM 增強）**
- RAG：從 AML model templates 和 API code 文件中動態檢索相關範例
- Few-Shot CoT：每個 stage 都有結構化範例引導推理
- 無 RAG 時：執行率 0%（完全失敗）；加 RAG：96.3% 執行率

**④ OptEngine C# API（最直接的企業整合）**
- 同語言：C# = ASP.NET Core 後端語言，零轉換
- 同資料庫：DBCtrl 原生支援 Oracle，直接讀取公司資料
- Strategy Pattern：Gurobi/CPLEX 可一行切換

### 2.3 本研究的限制（誠實評估）

| 限制 | 說明 | 改善方向 |
|---|---|---|
| 9.7% 錯誤率 | 複雜語義/非標準結構仍失敗 | 擴充 RAG knowledge base |
| 手動錯誤恢復 | 無自動 self-repair 機制 | 加入 OR-LLM-Agent 的 debug sub-agent |
| 不支援 SOS、半連續變數 | 論文明確指出的限制 | 新增 Constraint class |
| 平均 65 秒/題 | LLM API 延遲（網路為主） | 本地部署 LLM 或批次處理 |

---

## Part 3｜公司目前目標

### 3.1 目標一：Claude Code 建模（替換 LLM Backbone）

**現狀**：本研究使用 Gemini 2.0 Flash（20-RAG 設定，90.7% 準確率）

**目標**：改用 **Claude** 作為 LLM Pipeline 核心

**為什麼 Claude？**

| 面向 | Gemini 2.0 Flash | Claude Sonnet 4.6 / Opus 4.7 |
|---|---|---|
| Coding 能力 | 強 | Claude Sonnet 4.6：SWE-bench 72.7%（業界領先） |
| 結構化輸出 | 良好 | **極強**（遵循格式指令的一致性更高） |
| Long context | 1M tokens | 200K tokens |
| API 穩定性 | Google Cloud | Anthropic API（更穩定的 rate limit 管理） |
| Tool Use / CoT | 基本 | **Extended Thinking（claude-opus-4-7）**，深度推理 |
| 本地部署 | ❌ | ❌（但 Anthropic API > OpenAI 的資料政策友善）|

**具體做法**：
```python
# 現行：Gemini
import google.generativeai as genai
model = genai.GenerativeModel("gemini-2.0-flash")

# 改為 Claude
import anthropic
client = anthropic.Anthropic(api_key="...")
response = client.messages.create(
    model="claude-opus-4-7",  # 或 claude-sonnet-4-6
    max_tokens=8192,
    thinking={"type": "enabled", "budget_tokens": 10000},  # Extended Thinking
    messages=[{"role": "user", "content": few_shot_cot_prompt}]
)
```

**5-Stage Pipeline 對應**：

| Stage | 現行 Gemini | Claude 對應優勢 |
|---|---|---|
| Simplification | Gemini 2.0 Flash | Claude 理解模糊語義能力強 |
| Standardization | Gemini 2.0 Flash | Claude JSON 輸出格式遵循更精確 |
| Key Info Extraction | Gemini 2.0 Flash + RAG | Claude Tool Use 可直結構化輸出 |
| AML Generation | Gemini 2.0 Flash + RAG | Claude 更擅長 formal language 生成 |
| Code Synthesis | Gemini 2.0 Flash | Claude：SWE-bench SOTA，C# 程式碼品質↑ |

**預期改善**：
- Code Generation Error（現在 28% of 25 errors）→ Claude coding 能力可降低
- 結構化 JSON 輸出更穩定（目前 Incorrect Parameter Settings 佔 20%）

---

### 3.2 目標二：Solver Parameter Tuning（LLM 驅動的 Gurobi 參數調整）

**問題**：Gurobi 有數十個可調參數，不同業務場景的最佳參數設定差異很大，手動調整耗時。

**現有機制（Gurobi 內建）**：
```
Gurobi Parameter Tuning Tool（grbtune）
→ 自動搜尋參數組合（基於 benchmark 模型集）
→ 輸出推薦參數設定
```

**目標**：用 LLM 分析 Gurobi Solver Log，智能推薦參數調整，縮短調參時間。

**Solver Log 包含的資訊**：
```
- Model statistics（rows/columns/nonzeros）
- Presolve 結果（削減比例）
- LP relaxation 值
- MIP gap 收斂曲線
- Node count、Simplex iterations
- 各 cutting plane 的效果
- 執行時間分布
```

**LLM-Assisted Tuning 流程**：
```
Step 1｜送出 MILP 問題 + Solver Log 給 Claude
Step 2｜Claude 分析：
         - 為什麼這個模型慢？（是 presolve 差？還是 branching 策略不對？）
         - 哪些 cutting planes 有效？
         - MIP gap 收斂速度？
Step 3｜Claude 推薦參數調整：
         engine.EngineConfiguration(
             MIPGAP: 0.01,        // 精度需求
             Presolve: 2,         // 激進 presolve
             MIPFocus: 1,         // 優先找可行解
             Cuts: 2,             // 強化切割
             Method: 2            // 用 Barrier
         )
Step 4｜驗證改善效果，更新 Knowledge Base
```

**參考研究**：近期研究（2024-2025）顯示 Llama2-70b 和 Mixtral 可以分析最佳化 log 並提供有效的 hyperparameter 建議。Claude 的 reasoning 能力預期表現更好。

**與 OptEngine 整合**：
```csharp
// 現有 OptEngine 已支援 EngineConfiguration()
engine.EngineConfiguration(
    MIPGAP: 0.01,
    enableLog: true,    // 開啟 log 輸出
    exportSol: true,
    exportLP: true
);
// LLM 讀取 log → 推薦下一版 configuration
```

---

### 3.3 整體路線圖

```
Phase 1（短期）：LLM Backbone 升級
  現行 Gemini 2.0 Flash
    ↓ A/B test
  Claude Sonnet 4.6（日常建模）
  Claude Opus 4.7 + Extended Thinking（複雜 MILP）
  → 目標：準確率從 90.7% 提升到 93%+

Phase 2（中期）：Solver Parameter Tuning
  Claude 分析 Gurobi Solver Log
    → 推薦 EngineConfiguration 參數
    → 驗證 + 回饋到 Knowledge Base
  → 目標：特定業務模型求解時間降低 30-50%

Phase 3（長期）：公司業務整合
  ASP.NET Core Optimization Service API
  Oracle 資料自動讀入 → OptEngine → 寫回 Oracle
  → 內部決策輔助工具上線
```

---

## 附錄｜資源索引

| 資源 | 連結 |
|---|---|
| Gurobi AI Modeling 文件 | [gurobi-ai-modeling.readthedocs.io](https://gurobi-ai-modeling.readthedocs.io) |
| IBM DO + watsonx 操作範例 | [medium.com/ibm-data-ai](https://medium.com/ibm-data-ai/using-watsonx-ai-to-solve-a-decision-optimization-problem-for-telephone-production-c7b8ae71778f) |
| NVIDIA cuOpt AI Agent | [developer.nvidia.com](https://developer.nvidia.com/blog/optimize-supply-chain-decision-systems-using-nvidia-cuopt-agent-skills/) |
| OR-LLM-Agent 論文 | [arxiv.org/abs/2503.10009](https://arxiv.org/abs/2503.10009) |
| OptiMUS 論文 | [arxiv.org/abs/2402.10172](https://arxiv.org/abs/2402.10172) |
| Gurobi Parameter Tuning | [docs.gurobi.com](https://docs.gurobi.com/projects/optimizer/en/current/features/tuning.html) |
| LLM for Hyperparameter Tuning 研究 | [arxiv.org/abs/2408.02451](https://arxiv.org/abs/2408.02451) |
| 本研究原始碼 | [github.com/zxcbig7/OMG-Modeling-Agent](https://github.com/zxcbig7/OMG-Modeling-Agent) |
| Claude API 文件 | [platform.claude.com/docs](https://platform.claude.com/docs/en/about-claude/models/) |

---
type: concept
domain: tech
tags: [Gurobi, CPLEX, IBM, NVIDIA, cuOpt, FICO, Xpress, AI-modeling, optimization, commercial]
sources:
  - raw/tech/ai-optimization/vendor-ai-modeling-web-research.md
created: 2026-05-24
updated: 2026-05-24
---

# 主要廠商 AI Optimization 產品比較

> IBM、Gurobi、NVIDIA、FICO 在數學規劃 × AI 的商業應用產品總覽。

---

## 快速對照表

| 廠商 | 產品 | AI 整合方式 | 強項 | 授權 |
|------|------|-------------|------|------|
| **Gurobi** | AI Modeling（2025/02） | Custom GPT → Gurobi Python | 入門友善、自然語言建模 | 商業（學術免費） |
| **NVIDIA** | cuOpt | GPU 加速 solver + REST/Python API | 超大規模、速度極快 | 開源（Apache 2.0） |
| **IBM** | CPLEX + watsonx DO | NL Modeling Assistant（Beta）+ ML 整合 | 企業整合、Predict+Optimize | 商業（學術免費） |
| **FICO** | Xpress 9.8 | NVIDIA GPU 加速 + ML solver 配置 | 金融/風控、高精度 | 商業 |

---

## Gurobi AI Modeling

**發布：** 2025 年 2 月  
**定位：** "Problem-first, mathematics-second"，降低數學門檻

### 兩個 Custom GPT

```
Gurobi AI Modeling Assistant
├── 輸入：自然語言問題描述
├── 輸出：數學模型 + Gurobi Python 程式碼
└── 用途：直接建模求解

Gurobi AI Modeling Prompt Engineer
├── 輸入：業務情境對話
├── 輸出：最佳化 prompt + 問題框架
└── 用途：找出適合的優化問題場景
```

### 使用流程
1. 自然語言描述問題（清晰、無歧義）
2. Assistant 生成數學模型
3. 生成 Gurobi Python 可執行程式碼
4. 人工驗證（目標值 + 約束滿足）

### 注意事項
- Prompt 需明確，避免隱含假設（「供給 ≠ 需求」常見誤區）
- 結果**必須**人工驗證，不能盲目信任
- 不適合三維空間或高度隱含假設的問題

**文件：** https://gurobi-ai-modeling.readthedocs.io

---

## NVIDIA cuOpt

**定位：** GPU 加速決策優化引擎，開源，極致效能  
**授權：** Apache 2.0（完全免費）

### 效能
- LP / MIP：比 CPU solver 快 **10x ～ 5,000x**
- VRP：世界紀錄等級（Gehring & Homberger benchmark）
- MIPLIB 開放問題世界紀錄解

### 支援問題類型
| 類型 | 說明 |
|------|------|
| LP | 障礙法求解器 |
| MIP | GPU 加速啟發式 |
| VRP | 車輛路徑（GES + 演化策略） |
| QP | 二次規劃 |

### 整合方式（幾乎不改現有程式碼）
```python
# 原本 PuLP 程式碼
solver = PULP_CBC_CMD()

# 換 cuOpt，其他不動
solver = cuOpt_solver()
```

支援：PuLP、AMPL、CVXPY、GAMSPy、JuMP、GAMS

### 部署選項
| 環境 | 說明 |
|------|------|
| Google Colab | 免費實驗 |
| PyPI / Docker / Conda | 本地安裝 |
| NVIDIA API Catalog | 雲端互動 |
| NVIDIA AI Enterprise | 5 分鐘部署，企業級 |

### 真實案例
- **EY**：供應鏈決策從數小時 → 數秒（搭配 NIM AI Agents）
- **Lowe's / Domino's / Shell**：車隊調度、最後一哩配送

---

## IBM CPLEX + watsonx Decision Optimization

**定位：** 企業級 Predict + Optimize 整合平台

### 產品層次
```
watsonx（雲端 AI 平台）
└── Decision Optimization
    ├── CPLEX Optimizer（LP / MIP / QP）
    ├── CP Optimizer（Constraint Programming）
    └── Modeling Assistant（Beta）← NL 建模，無需寫程式
         ↕
Watson Studio（Notebook + ML 整合）
```

### AI 整合特色
- **NL Modeling Assistant（Beta）**：自然語言定義目標函數與約束，不用寫程式
- **Predict + Optimize**：ML 預測結果 → 輸入 CPLEX 求解（例：預測需求 → 優化庫存）
- **場景比較視覺化**：業務分析師可用 Dashboard 比較不同方案

### 2025 新功能
- **AgentOps**：AI Agent 全生命週期管理
- watsonx.ai 強化推理型 LLM 整合

---

## FICO Xpress

**定位：** 金融 / 風控 / 企業級，強調精度與可稽核性

### NVIDIA 整合（Xpress 9.8）
- 整合 NVIDIA CUDA-X libraries
- 大型問題加速最高 **50x**
- ML 輔助 solver 超參數自動配置

### 對 LLM 求解的立場
> "傳統 solver 在高度非線性、強約束問題上，仍超越 LLM 驅動方法（如 AlphaEvolve）"

→ FICO 定位：傳統 solver 不被 LLM 取代，但透過 GPU 加速維持競爭力

### Mosel 建模語言
FICO 自有語言，適合複雜業務邏輯，支援 Python 橋接。

---

## 選擇建議（報告/簡報用）

```
我想快速試驗 NL → 最佳化
└── Gurobi AI Modeling（最低門檻）

大規模 VRP / 供應鏈，有 GPU
└── NVIDIA cuOpt（免費、最快）

企業已用 IBM Cloud / Watson Studio
└── IBM watsonx Decision Optimization

金融風控、需要可稽核性
└── FICO Xpress（精度第一）

想自己串 LLM + 任意 solver
└── 學術框架：OR-LLM-Agent / OptimAI（見 [[llm-math-optimization]]）
```

---

## 趨勢觀察

1. **GPU 加速成標配**：NVIDIA cuOpt 開源，FICO 整合 CUDA，傳統 solver 全面 GPU 化
2. **NL 入口降低門檻**：Gurobi、IBM 都推出自然語言建模介面
3. **LLM ≠ 取代 Solver**：LLM 負責「理解 + 翻譯」，Solver 負責「數值計算」，分工明確
4. **Multi-agent 架構興起**：Math Agent + Code Agent + Debug Agent 成為主流模式

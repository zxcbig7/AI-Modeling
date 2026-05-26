# 主要廠商 AI Modeling 應用 — Web Research

來源 URL：
- https://gurobi-ai-modeling.readthedocs.io/en/latest/ (Gurobi AI Modeling Docs)
- https://radicaldatascience.wordpress.com/2025/02/13/gurobi-ai-modeling-empowers-users-with-accessible-optimization-resources/
- https://developer.nvidia.com/blog/accelerate-decision-optimization-using-open-source-nvidia-cuopt/
- https://www.nvidia.com/en-us/ai-data-science/products/cuopt/
- https://dataplatform.cloud.ibm.com/docs/content/DO/DOWS-Cloud_home.html?context=wx
- https://www.ibm.com/products/decision-optimization-for-watson-studio
- https://www.fico.com/en/products/fico-xpress-optimization
- https://www.investing.com/news/company-news/fico-xpress-98-speeds-up-optimization-problems-by-50x-with-nvidia-ai-93CH-4435041

---

## Gurobi — AI Modeling（2025 年 2 月發布）

### 定位
"Problem-first, mathematics-second" 方法，降低數學最佳化門檻，讓非專家也能使用。

### 兩個 Custom GPT 工具
| 工具 | 功能 |
|------|------|
| **Gurobi AI Modeling Assistant** | 自然語言 → 數學模型 + Gurobi Python 程式碼（直接求解） |
| **Gurobi AI Modeling Prompt Engineer** | 互動式對話，協助用戶找出適合的最佳化問題場景，優化 prompt 品質 |

### 使用流程
1. 用自然語言描述問題（需盡量無歧義）
2. Modeling Assistant 生成數學模型表示
3. 生成 Gurobi Python 可執行程式碼
4. 驗證結果（目標值合理性 + 約束滿足）

### 限制與注意事項
- Prompt 需清晰，避免模糊假設（如「供給等於需求」）
- 不擅長三維空間思維的問題
- 結果須人工驗證

### 目標用戶
資料科學家、工程師、開發者、分析師（傳統上對數學建模有抵觸的人）

---

## NVIDIA cuOpt — GPU 加速決策優化

### 定位
開源（Apache 2.0）、GPU 加速的決策最佳化引擎，強項在極大規模問題。

### 支援問題類型
- **LP**（Linear Programming）：障礙法求解器
- **MIP**（Mixed-Integer Programming）：GPU 加速啟發式方法
- **VRP**（Vehicle Routing Problem）：世界紀錄等級效能
- **QP**（Quadratic Programming）

### 效能
- 比 CPU LP solver 快 **10x ～ 5,000x**
- VRP 基準測試世界紀錄（Gehring & Homberger、Li & Lim）
- MIPLIB 開放問題驗證世界紀錄解

### 部署方式
| 方式 | 說明 |
|------|------|
| Google Colab | 免費，限制 GPU 資源，適合實驗 |
| NVIDIA API Catalog | 互動範例 |
| PyPI / Docker / Conda / NGC | 開源安裝 |
| NVIDIA AI Enterprise | 企業級部署，5 分鐘內上線 |

### 整合介面
- REST API（伺服器模式）
- Python API（程式控制）
- CLI（MPS 格式 benchmark）
- 與 PuLP、AMPL、CVXPY、GAMSPy、JuMP 無縫切換（僅換 solver，不改模型）

### 第三方整合
- FICO Xpress（整合評估中）
- IBM（整合中）
- HiGHS（開源合作）
- GAMS/cuOpt Link（v0.0.6，2026 年 4 月）
- COPT

### 真實應用案例
- EY 供應鏈優化平台（搭配 NIM AI Agents，決策從數小時縮短到數秒）
- Lowe's、Domino's、Shell：車隊管理、最後一哩配送
- 工作排程、投資組合優化

---

## IBM — CPLEX + watsonx Decision Optimization

### 產品架構
```
IBM ILOG CPLEX Optimization Studio
    ├── CPLEX Optimizer（LP / MIP / QP）
    ├── CP Optimizer（Constraint Programming）
    └── OPL 建模語言 / Python / C++ / Java
         ↕
IBM watsonx（雲端平台）
    ├── Decision Optimization（CPLEX 雲端版）
    ├── Watson Studio（Notebook 整合）
    └── Modeling Assistant（自然語言建模，Beta）
```

### AI 整合特色
- **Natural Language Modeling Assistant**（Beta）：無需寫程式，用自然語言定義目標與約束
- 結合 Watson Studio 的 ML 模型，做 Predict + Optimize 混合應用
- IBM Cloud Pak for Data：多雲資料 + AI 平台整合

### 2025 新功能（TechXchange 2025）
- **AgentOps**：AI Agent 的全生命週期管理（建置 → 測試 → 部署 → 監控）
- watsonx.ai 強化推理型 AI 整合

### 支援問題類型
- 規劃（Planning）
- 排程（Scheduling）
- 路徑規劃（Routing）
- 組合優化（Combinatorial Optimization）

---

## FICO Xpress — 整合 NVIDIA GPU 加速

### 最新動態（2025）
- **Xpress 9.8**：整合 NVIDIA CUDA-X libraries，大型問題加速最高 **50x**
- 採用 Machine Learning 輔助 solver 決策配置
- 對 AlphaEvolve（Google DeepMind LLM 求解框架）的回應：傳統 solver 在高度非線性約束問題上仍優於 LLM

### Mosel 建模語言
FICO 自有建模語言，支援複雜業務邏輯，與 Python 整合。

### 定位
企業級金融、風控、供應鏈領域，強調準確性與可稽核性（不依賴 LLM 黑盒）。

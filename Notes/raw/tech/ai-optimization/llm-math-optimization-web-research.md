# LLM 數學規劃求解應用 — Web Research

來源 URL：
- https://arxiv.org/html/2503.10009v2 (OR-LLM-Agent)
- https://arxiv.org/html/2504.16918v3 (OptimAI)
- https://arxiv.org/html/2410.13213v1 (LLMOPT)
- https://medium.com/operations-research-bit/mip-solvers-unleashed-a-beginners-guide-to-pulp-cplex-gurobi-google-or-tools-and-pyomo-0150d4bd3999
- https://arxiv.org/abs/2411.01679 (Autoformulation with LLMs)
- https://arxiv.org/html/2403.01342 (LM4OPT)
- https://github.com/FeiLiu36/LLM4Opt

---

## 核心流程：NL → Math Model → Solver Code → Result

求解一個最佳化問題的三大階段：
1. **Problem Formulation**：將自然語言描述轉成精確數學模型（目標函數 + 決策變數 + 約束條件）
2. **Code Generation**：將數學模型轉成可執行的 solver 程式碼（Python）
3. **Execution**：呼叫 solver 執行並解析結果

---

## 主要框架比較

### OR-LLM-Agent（2025, arxiv 2503.10009）

**三 Agent 架構：**
- **Math Agent**：自然語言 → LaTeX 數學模型（Markdown 格式輸出）
- **Code Agent**：數學模型 → Gurobi Python 程式碼
- **Debugging Agent**：
  - 層級 1：Code 自修復（執行錯誤，前 4 次）
  - 層級 2：Math Model 自修復（邏輯問題，第 4 次後觸發）
  - 5 次失敗後終止

**支援 Solver：** Gurobi, COPT

**效能（BWOR dataset）：**
- DeepSeek-R1：82.93%
- Gemini 2.5 Pro：80.49%
- GPT-o3：79.27%
- 超越基準方法至少 7%

**亮點：** 不需要複雜 prompt engineering，任務分解讓模型在各階段集中推理

---

### OptimAI（2025, arxiv 2504.16918）

**四階段 Pipeline：**
1. **S1 Optimization Modeling**：提取決策變數、目標函數、約束條件
2. **S2 Planning**：生成多個求解策略（算法見解）
3. **S3 Code Generation**：生成帶驗證和錯誤處理的 Python 程式碼
4. **S4 Reflective Debugging**：UCB-based multi-armed bandit 動態選擇備用方案

**支援 Solver（8 種）：** PuLP, Pyomo, Gekko, OR-Tools, SCIP, MOSEK, IPOPT, Gurobi

**創新點：**
- "Planning before coding" 策略
- UCB-based debug scheduler：3.3× 生產力提升
- Multi-agent 協作：異質 LLM 組合比單一模型更強（77% vs 59%）

**效能：**
- NLP4LP dataset：88.1% 準確率
- Optibench dataset：82.3% 準確率
- 錯誤率比前方法低 52-58%
- 可執行率 >99%
- 平均成本：~$0.1/問題（GPT-4o）

---

### LLMOPT（2024, arxiv 2410.13213）

**核心概念：Five-Element Formulation**
通用中間表示格式：
- **Sets**（集合）
- **Parameters**（參數）
- **Variables**（決策變數）
- **Objective**（目標函數）
- **Constraints**（約束條件）

可覆蓋：線性、非線性、整數、混合整數、組合優化

**訓練方法：**
- Multi-instruction supervised fine-tuning
- 9,828 個優化樣本（7 種 prompt 策略增強）
- KTO (Kahneman-Tversky Optimization) 對齊以減少幻覺
- Auto-Testing + Self-Correction 迭代修正

**效能：**
- 比 SOTA 方法平均高 11.08%
- 在 ~20 個領域測試（醫療、能源、製造、農業等）
- 以 Qwen1.5-14B 超越 GPT-4

**限制：** 高品質自然語言最佳化問題資料稀缺，專家標注為瓶頸

---

## 技術概念詞彙

### LLM 在最佳化中的角色

| 角色 | 說明 | 備註 |
|------|------|------|
| Problem Parser | 自然語言 → 數學模型 | 主要應用 |
| Code Generator | 數學模型 → Solver 程式碼 | 主要應用 |
| Result Interpreter | 求解結果 → 人類可讀建議 | |
| Iterative Optimizer | 直接生成新解（不呼叫 solver） | 效果較差，不推薦 |

### 提示技術（Prompting Techniques）

- **Chain-of-Thought (CoT)**：讓 LLM 逐步推理
- **Tree of Thoughts**：探索多個推理路徑
- **Reflexion**：自我反思與修正
- **Monte Carlo Tree Search (MCTS)**：系統性探索建模選擇空間
- **Symbolic Pruning**：消除等價搜尋路徑，提升效率

---

## Solver 工具比較

| Solver | 授權 | 適用場景 | 特點 |
|--------|------|----------|------|
| **PuLP** | Free/開源 | 教學、小型 LP/MIP | 上手快，適合入門 |
| **OR-Tools** | Free/開源（Google） | 車輛路徑、排程、CSP | 內建 modeling + solving |
| **Pyomo** | Free/開源 | 複雜研究、多目標 | 最靈活，支援多 solver |
| **Gurobi** | 商業（學術免費） | 大型 MIP、金融、排程 | 業界最快，LLM 框架首選 |
| **CPLEX** | 商業（學術免費） | 大型工業問題 | IBM 出品，企業常用 |
| **SCIP** | 學術免費 | 研究用 | 非線性支援 |
| **MOSEK** | 商業（學術免費） | 凸優化、SDP | 半定規劃強項 |

**LLM 框架中最常用：Gurobi**（OR-LLM-Agent 預設）
**最廣泛支援：OptimAI**（支援 8 種 solver）

---

## 問題類型覆蓋

- **LP**（Linear Programming）：線性規劃
- **IP/MIP**（Integer / Mixed-Integer Programming）：整數 / 混合整數規劃
- **NLP**（Nonlinear Programming）：非線性規劃
- **Combinatorial Optimization**：組合優化（TSP、Job Shop 等）
- **CSP**（Constraint Satisfaction Problem）：約束滿足問題

---

## 挑戰與限制

1. **Autoformulation 的三大挑戰**（arxiv 2411.01679）：
   - 問題依賴的假設空間太大
   - 不確定性下的有效多樣探索
   - 對照問題描述驗證建模正確性

2. **資料稀缺**：高品質 NL 描述的最佳化問題資料集少

3. **幻覺問題**：LLM 可能生成數學上錯誤的模型，需要 self-correction 機制

4. **LLM 不能直接求解**：LLM 本身不是數值求解器，需搭配傳統 solver

---

## 資料集（Benchmarks）

| 資料集 | 說明 |
|--------|------|
| **NLP4LP** | 自然語言描述的 LP 問題 |
| **BWOR** | 運籌學問題集 |
| **Optibench** | 最佳化問題基準 |
| **NL4OPT** | NeurIPS 競賽資料集 |

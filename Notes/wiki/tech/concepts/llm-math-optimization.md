---
type: concept
domain: tech
tags: [LLM, optimization, mathematical-programming, solver, OR-Tools, Gurobi, PuLP, AI-agent]
sources:
  - raw/tech/ai-optimization/llm-math-optimization-web-research.md
created: 2026-05-24
updated: 2026-05-24
---

# LLM × 數學規劃求解

> 用大型語言模型自動化「自然語言描述 → 數學模型 → Solver 程式碼 → 最佳解」的完整流程。

---

## 核心流程

```
自然語言描述
     ↓  (LLM: Problem Parser)
數學模型（目標函數 + 決策變數 + 約束條件）
     ↓  (LLM: Code Generator)
Solver Python 程式碼
     ↓  (Solver 執行)
最佳解 + 結果解釋
```

LLM **不做數值求解**，它負責「理解問題」與「翻譯成程式碼」，真正的數值計算交給傳統 solver（Gurobi、OR-Tools 等）。

---

## 主要框架

### OR-LLM-Agent（2025）
> 三 Agent 分工架構，專注推理型 LLM

| Agent | 輸入 | 輸出 |
|-------|------|------|
| Math Agent | 自然語言 | LaTeX 數學模型 |
| Code Agent | 數學模型 | Gurobi Python 程式碼 |
| Debugging Agent | 執行錯誤 | 修正後程式碼 / 模型 |

**Self-correction 策略：**
- 前 4 次：Code 層級修復
- 第 4 次後：回頭修正 Math Model
- 5 次失敗 → 終止

**效能：** BWOR dataset 最高 82.93%（DeepSeek-R1）

---

### OptimAI（2025）
> 四階段 pipeline + UCB 動態調度，支援最多 solver

**Pipeline：**
1. Modeling → 2. Planning（多策略） → 3. Code Gen → 4. Reflective Debug

**亮點：**
- 支援 8 種 solver（PuLP, Pyomo, Gekko, OR-Tools, SCIP, MOSEK, IPOPT, Gurobi）
- UCB-based debug scheduler → 3.3× 效率提升
- Multi-agent 異質 LLM 組合：77% vs 單模型 59%

**效能：** NLP4LP 88.1%、Optibench 82.3%，成本 ~$0.1/問題

---

### LLMOPT（2024）
> 微調 LLM 的學習型方法，通用五元素建模格式

**Five-Element 格式：** Sets, Parameters, Variables, Objective, Constraints

訓練用 KTO 對齊減少幻覺，以 Qwen1.5-14B 超越 GPT-4，平均提升 11.08%。

---

## Solver 選擇指南

| 需求 | 推薦 |
|------|------|
| 快速入門 / 教學 | PuLP |
| 開源 + 排程/路徑規劃 | OR-Tools |
| 研究 + 多 solver 切換 | Pyomo |
| 生產環境大規模 MIP | Gurobi / CPLEX |
| LLM 框架預設 | **Gurobi**（最廣泛使用） |

---

## 關鍵技術概念

### Prompting 技術
- **CoT**（Chain-of-Thought）：逐步推理建模
- **Tree of Thoughts**：多路徑探索
- **MCTS**（Monte Carlo Tree Search）：系統性搜尋建模空間
- **Symbolic Pruning**：剪除等價路徑，提升搜尋效率
- **Reflexion / Self-Correction**：自我修正循環

### 問題類型
- **LP**：線性規劃（最基礎）
- **MIP / IP**：混合整數 / 整數規劃
- **NLP**：非線性規劃
- **Combinatorial**：組合優化（TSP、Job Shop）
- **CSP**：約束滿足問題

---

## 挑戰

1. **建模空間巨大**：同一問題有無數等價表示方式
2. **幻覺**：LLM 可能生成數學上錯誤的模型，必須搭配 self-correction
3. **資料稀缺**：高品質 NL 描述的最佳化資料集少
4. **驗證困難**：難以在不執行 solver 的情況下驗證模型正確性

---

## 評估資料集

| 資料集 | 類型 |
|--------|------|
| NLP4LP | 自然語言 LP 問題 |
| BWOR | 運籌學問題集 |
| Optibench | 通用最佳化基準 |
| NL4OPT | NeurIPS 競賽集 |

---

## 參考論文

- [OR-LLM-Agent (2025)](https://arxiv.org/abs/2503.10009)
- [OptimAI (2025)](https://arxiv.org/abs/2504.16918)
- [LLMOPT (2024)](https://arxiv.org/abs/2410.13213)
- [Autoformulation with LLMs (2024)](https://arxiv.org/abs/2411.01679)
- [LM4OPT (2024)](https://arxiv.org/abs/2403.01342)
- [LLM4Opt GitHub](https://github.com/FeiLiu36/LLM4Opt)

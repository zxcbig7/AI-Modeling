# 論文框架 × 公司落地 · 應用分析

> 基於：賴春伸 NYCU 碩士論文《A Development Framework Using AML and LLMs for Mathematical Programming》  
> GitHub：https://github.com/zxcbig7/OMG-Modeling-Agent  
> 分析日期：2026-05-25

---

## 一、你已經有什麼（資產盤點）

| 元件 | 技術 | 狀態 |
|---|---|---|
| **OptEngine** | C# · Gurobi/CPLEX 抽象層 | ✅ 完整實作 |
| **DBCtrl** | C# · Oracle + MySQL connector | ✅ 完整實作（Oracle 已支援） |
| **CSVCtrl** | C# · CSV I/O | ✅ 完整實作 |
| **LLM 建模 Pipeline** | Python · Gemini 2.0 Flash + RAG + Few-Shot CoT | ✅ 90.7% 準確率 |
| **OMG Opti-LLM Web App** | Web UI · NL→AMPL→C# Code→Solver→Solution | ✅ 完整部署 |
| **AMPL Model Templates** | Knowledge Base（Vector DB） | ✅ 可持續擴充 |

**關鍵事實**：論文實作語言 C#，資料庫支援 Oracle，與你公司 stack（ASP.NET Core + Oracle）**完全重疊**，零語言轉換成本。

---

## 二、公司可以直接做什麼

### 🔴 短期（1-3 個月）· 最低風險，立即可行

#### 2.1 內部決策輔助工具（Decision Support Chatbot）

**場景**：同事描述一個業務問題（文字），系統自動產出最佳解。

```
使用者：「我有 5 個工程師、3 個專案，每個專案截止日不同，
        怎麼分配才能在最短時間完成所有專案？」
→ 系統：AMPL model → OptEngine → 最佳分配方案
```

**做法**：
1. 將 OMG Opti-LLM Web App 包成 Docker container
2. 部署到現有 K8s cluster（加一個 Deployment/Service）
3. Cloudflare Tunnel 暴露內部 URL，限 Google OAuth 存取
4. 員工用公司 Google 帳號登入即可使用

**難度**：⭐ 低（你已有完整程式碼，只需 containerize + K8s manifest）

---

#### 2.2 Oracle 資料驅動的排班最佳化

**場景**：公司人力排班、工單分配、值班表生成。

**Oracle 已有的資料** → DBCtrl 直接查詢 → OptEngine 建模 → 寫回 Oracle

```csharp
// 直接複用論文的 DBCtrl
DBCtrl.ConnectionSetting(host: "公司Oracle", sid: "PROD", ...);

// 讀排班參數
var employees = DBCtrl.ReadStrSet("SELECT EMP_ID FROM EMPLOYEES WHERE DEPT=...");
var shifts    = DBCtrl.ReadStrSet("SELECT SHIFT_ID FROM SHIFTS");

// BuildModel → OptEngine.Solve() → DBCtrl.SaveToDB<ShiftAssignment>()
```

**可解決的問題類型**：
- 最小化加班成本（LP）
- 確保每班最少人力需求（Range Constraint）
- 避免連續夜班（Conjunction/Implication Constraint）
- 假日排班公平性（Balance Constraint）

**難度**：⭐⭐ 中（需定義公司業務的 Constraint class，但 OptEngine 骨架已有）

---

#### 2.3 專案/資源預算分配最佳化

**場景**：年度預算分配、部門資源規劃。

```
輸入（Oracle）：各部門預算申請額、公司總預算上限、ROI 預測值
最佳化目標：在預算約束下最大化總預期 ROI
輸出：各部門分配額 → 寫回 Oracle / 匯出 CSV 報表
```

**論文對應**：Appendix A 的投資問題範例就是這個結構（預算上限 + 最小投資比例 + 最大化收益）。

---

### 🟡 中期（3-6 個月）· 整合到 ASP.NET Core 微服務

#### 2.4 Optimization Service（ASP.NET Core Web API）

將 OptEngine + DBCtrl 包成一個可呼叫的 REST API：

```
POST /api/optimize
Body: { "problem_type": "scheduling", "data_source": "oracle", "query_id": "V1" }

Response: { "status": "optimal", "objective": 1234.5, "variables": {...} }
```

**架構**：

```
React Frontend
     │ HTTP
ASP.NET Core API ──→ OptimizationService (C#)
     │                    │── OptEngine (Gurobi/CPLEX)
     │                    └── DBCtrl (Oracle)
     │
     └─→ LLM Service (Python FastAPI, K8s sidecar)
              └── Gemini API + RAG Vector DB
```

**好處**：
- 其他系統（ERP、MES）可 API 呼叫最佳化功能
- 與 GitHub Actions tag-based deployment 整合（V.X.X.X.X.X）
- ArgoCD 管理 K8s 部署，自動 rollback

---

#### 2.5 NL → 報表 Query 最佳化（LLM Pipeline 延伸應用）

論文的 5-stage pipeline（Simplify → Standardize → Extract → AML → Code）可延伸為：

```
自然語言問題描述
     ↓
LLM Pipeline（已建好）
     ↓
不只生 AMPL model，同時生成：
  - SQL query（從 Oracle 拉資料）
  - OptEngine C# code（建模求解）
  - Report template（格式化輸出）
```

**實際價值**：讓不懂程式的業務人員直接描述問題，系統端對端產出報告。

---

### 🟢 長期（6-12 個月）· 公司核心業務整合

#### 2.6 供應鏈 / 庫存最佳化（依公司實際業務調整）

常見 MILP 應用：

| 問題 | 變數 | 約束 | 目標 |
|---|---|---|---|
| **庫存補貨** | 各倉庫補貨量 | 需求滿足、倉容上限、安全庫存 | 最小庫存成本 |
| **運輸分配** | 各路線運量 | Balance Constraint（流量守恆） | 最小運輸成本 |
| **生產排程** | 各機台/時段生產量 | 產能、物料、截止日 | 最大產量或最小延誤 |
| **雲端資源分配** | VM/Container 分配 | CPU/Memory 上限、SLA 要求 | 最小成本或最大吞吐 |

**雲端資源最佳化**（對 K8s 使用者特別有趣）：
```
每個 Pod 的 CPU/Memory request 是「決策變數」
Node 的容量是「約束」
目標：最小化跨節點通訊延遲 + 最大化資源利用率
```
這本質上是個 Bin Packing MILP，論文框架完全能處理。

---

## 三、整合到現有 Stack 的具體步驟

### Step 1：Containerize（1 週）

```dockerfile
# Python LLM Service
FROM python:3.11-slim
COPY llm_pipeline/ .
RUN pip install google-generativeai chromadb ...
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8001"]
```

```dockerfile
# C# OptEngine Service  
FROM mcr.microsoft.com/dotnet/aspnet:8.0
COPY OptimizationService/ .
CMD ["dotnet", "OptimizationService.dll"]
```

### Step 2：K8s Manifest（3 天）

```yaml
# optimization-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: omg-optimization
spec:
  replicas: 1
  template:
    spec:
      containers:
      - name: llm-service
        image: your-registry/omg-llm:latest
        env:
        - name: GEMINI_API_KEY
          valueFrom: { secretKeyRef: ... }
      - name: opt-engine
        image: your-registry/omg-optengine:latest
        env:
        - name: GUROBI_LICENSE
          valueFrom: { secretKeyRef: ... }
```

### Step 3：Google OAuth 保護（已有機制）

你的 Auth stack（Google OAuth 2.0 + JWT）直接套用到 OMG Web App，公司帳號登入即可，不需額外建 auth 系統。

### Step 4：GitHub Actions CI/CD

```yaml
# .github/workflows/deploy.yml
on:
  push:
    tags: ['V.*']
jobs:
  deploy:
    steps:
    - name: Build & Push Images
      run: |
        docker build -t omg-llm:${{ github.ref_name }} ./llm_pipeline
        docker build -t omg-optengine:${{ github.ref_name }} ./OptimizationService
    - name: ArgoCD Sync
      run: argocd app sync omg-optimization
```

---

## 四、技術風險與應對

| 風險 | 說明 | 應對 |
|---|---|---|
| **Gurobi 授權費** | 商業授權每年數十萬台幣 | 先用學術授權（個人）做 PoC；或評估換 HiGHS（開源，OptEngine 可換後端） |
| **LLM API 費用** | Gemini API 按 token 計費 | 設定 rate limit；Cache 相同問題的 AML 結果；長期考慮 self-hosted Llama/Gemma |
| **論文 9.3% 錯誤率** | 複雜模型仍需人工驗證 | 部署「Human-in-the-Loop」：LLM 產 AML → 使用者確認 → 才執行（原始 Web App 就是這個設計） |
| **RAG Vector DB 維護** | Knowledge Base 需持續更新 | 建立公司專屬 AMPL template library，由你維護更新 |
| **資料安全** | 問題描述含商業機密 | 使用 Gemini Enterprise / 內部 VPN 隔離；不要傳明文 SQL 到外部 LLM |

---

## 五、建議優先順序

```
Week 1-2   → Containerize OMG Opti-LLM，部署到 K8s，開 Google OAuth 入口
Week 3-4   → 找公司內一個真實問題（排班 or 預算分配）寫 Demo
Month 2    → Demo 給主管，爭取 Gurobi 授權預算或探索 HiGHS
Month 3-4  → 建 Optimization Service API，接進現有 ASP.NET Core 系統
Month 6+   → 擴展到更多業務場景（供應鏈、資源規劃）
```

---

## 六、你的競爭優勢

1. **你是這套系統的設計者**：沒有學習曲線，可以快速修改和擴充
2. **C# + Oracle = 公司 native**：OptEngine 和 DBCtrl 不需要任何 port，直接用
3. **Web App 已存在**：不需從零建 UI，Cloudflare Tunnel 幾分鐘可以開放內部存取
4. **RAG Knowledge Base 可定制**：加入公司特有的業務模型 template，LLM 準確率會更高
5. **論文有完整的錯誤分類**（Table 5）：已知 60% 錯誤是 suboptimal solution，可針對性加驗證邏輯

---

## 附：直接可用的論文原始碼資產

| 資產 | 用途 | 複用難度 |
|---|---|---|
| `OptEngine` C# class | 核心 solver wrapper | ✅ 直接用 |
| `DBCtrl.ConnectionSetting()` | Oracle 連線 | ✅ 直接用 |
| `DBCtrl.BuildParameter<T>()` | Oracle → 參數物件 | ✅ 直接用 |
| `DBCtrl.SaveToDB<T>()` | 解結果寫回 Oracle | ✅ 直接用 |
| `BuildModel` / `BuildCVs<T>()` | 建模 skeleton | ✅ 直接用（加業務 class） |
| RAG Vector DB + Prompts | LLM 建模 pipeline | ✅ 直接用（加公司 template） |
| OMG Web App | 使用者介面 | ✅ 直接部署 |

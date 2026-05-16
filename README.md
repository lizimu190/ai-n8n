# 🤖 E-Commerce AI Agent & Order Automation System (電商智能客服與售後自動化系統)

這是一個面向電商領域、達到生產級標準的 AI 智能客服系統。項目採用**前端動態毛玻璃 UI 交互界面 + 後端 n8n AI Agent 智能代理 + 知識庫向量檢索（RAG） + 售後工單自動化流轉（Airtable）**的雙軌閉環架構。

系統不僅能精準回答用戶關於「店鋪政策、退換貨規則、發貨時效」的語義提問，還能**全自動識別、清洗用戶輸入的訂單編號（如 `ORD-XXXX`）**，並秒級觸發後台工單登記與異常通知。

---

## 🧭 系統全局架構圖

整個系統實現了「無狀態前端」向「有狀態複雜人工智能後端」的完美解耦，架構設計如下：
[用户前端 UI （HTML/Markdown）]
│
▼ (REST POST via Axios/Fetch)
[n8n 智能网关 Webhook]
│
├─► 🧠 [链路 A：AI Agent 核心大脑]
│ │
│ ├─► 📑 [Tool： 政策检索] ──► [Vector Store 向量数据库] （消除 AI 幻觉）
│ └─► 📝 [Tool： 客诉登记] ──► 异步触发工单流转
│
└─► 🛠️ [链路 B：售后工单落地] ──► [JS 递归数据清洗沙箱] ──► [Airtable 数据库]
---

## ✨ 核心亮點與產品功能

### 1. 🧠 AI Agent 智能代理（高級 Prompt 規約）
- 後端核心由一個高級 **AI Agent** 驅動。通過嚴格的 System Message 角色設定，使其化身為專業的「官方旗艦店高級客服主管」。
- **工具化調用 (Tooling)**：Agent 具備自我決策與意圖識別能力，會根據用戶對話語境，自動判斷並調用 `search_company_policy`（知識庫）或 `register_service_request`（客訴工單）工具。

### 2. 📚 向量知識庫嵌入（RAG 檢索增強生成）
- 系統集成 **Simple Vector Store** 與 **Embeddings** 節點。
- 將複雜的店鋪政策、退換貨條款文本動態轉化為高維向量。當用戶詢問「幾天能發貨？」或「怎麼退貨？」時，系統進行語義相似度檢索，精準抽取上下文餵給 AI，徹底消滅大模型幻覺。

### 3. 🧹 遞歸式 JavaScript 數據清洗沙箱（防數據污染）
- 用戶輸入的客訴信息往往混雜大量無用文本（例如：「*幫我看看這個訂單 ORD-12345 怎麼還不發貨，氣死我了*」）。
- 後端內置高容錯率的**遞歸解析算法**（`extractRealData`），能夠在多層嵌套的複雜 JSON 數據結構中，精準過濾「幽靈欄位」，完美提取出純淨的 `order_id` 和 `complaint_text`，確保數據庫數據乾淨、規範。

### 4. 🎨 現代毛玻璃交互前端 (UI Dynamic Rendering)
- **視覺美學**：前端採用不飽和高級漸變背景（Linear Gradient）與極簡毛玻璃（CSS Backdrop Filter）組件，打造高質感的商用 UI。
- **流式渲染**：原生集成 `marked.min.js` 解析器。後端 AI 吐出的 Markdown 格式文本（如加粗、列表、程式碼塊）可在前端對話氣泡中進行**秒級無縫流式渲染**。

---

## 🛠️ 後端 n8n 工作流節點解構

項目的後端由 `電商機器人.json` 支撐，包含全套 **Advanced AI 核心組件**，共計 19 個模塊化節點：

| 節點名稱 | 節點類型 (Node Type) | 核心職責 |
| :--- | :--- | :--- |
| **Webhook / Webhook2** | `n8n-nodes-base.webhook` | 分別作為「前端對話入口」與「異步工單觸發」的 RESTful API 網關 |
| **AI Agent** | `n8n-nodes-base.advancedAi` | 系統的最高決策中樞，負責語義理解、上下文記憶與工具調用分發 |
| **Qwen-Plus / OpenAI** | `n8n-nodes-base.lmChat...` | 提供底座大語言模型能力，支持流式或文本輸出 |
| **Simple Vector Store1** | `n8n-nodes-base.vectorStore` | 負責初始化、存儲與檢索本地店鋪政策文檔的向量數據 |
| **JavaScript 數據清洗** | `n8n-nodes-base.code` | 執行自定義遞歸算法，精準抓取並正則匹配 `ORD-\\d+` 訂單號 |
| **Create a record1** | `n8n-nodes-base.airtable` | 售後工單落庫，自動將清洗後的乾淨數據寫入 Airtable 數據表 |

### 🔍 核心數據清洗代碼片段 (JavaScript Node)
工作流中內置的自定義數據提取算法，確保了極高的健壯性：
```javascript
function extractRealData(data) {
  if (!data) return null;
  if (typeof data === 'object' && data !== null) {
    if (data.order_id) return data; // 精準捕獲
    for (let key in data) {
      let result = extractRealData(data[key]); // 深度遞歸
      if (result) return result;
    }
  }
  return null;
}

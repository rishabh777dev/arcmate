<div align="center">

# 🚀 ArcMate (ActionMate)
### **The Autonomous AI Teammate for Indian Merchants & Retail MSMEs**

*Transforming daily UPI transactions, Soundbox audio events, and sales patterns into autonomous customer retention, intelligent store automations, and proactive revenue growth.*

[![Live Demo](https://img.shields.io/badge/Live%20Demo-arcmate--web.vercel.app-7928CA?style=for-the-badge&logo=vercel&logoColor=white)](https://arcmate-web.vercel.app)
[![React](https://img.shields.io/badge/Frontend-React_18_%2B_Vite-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TailwindCSS](https://img.shields.io/badge/UI-Tailwind_CSS_%2B_React_Flow-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Backend](https://img.shields.io/badge/Backend-Node.js_%2B_Express-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Database](https://img.shields.io/badge/Database-Supabase_PostgreSQL_RLS-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![AI Orchestration](https://img.shields.io/badge/AI_Brain-Gemini_Flash--Lite-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Voice Engine](https://img.shields.io/badge/Voice_AI-Sarvam_AI_%2B_Paytm_Chimes-FF6F00?style=for-the-badge)](https://www.sarvam.ai/)
[![Hardware Sync](https://img.shields.io/badge/IoT_Sync-Paytm_Soundbox_3.0_Pro-00BAF2?style=for-the-badge)](https://paytm.com/)

<br />

<p align="center">
  <img src="docs/assets/dashboard-preview.png" alt="ArcMate Merchant Intelligence Dashboard" width="100%" style="border-radius: 12px; box-shadow: 0 12px 36px rgba(0,0,0,0.3);" />
</p>

[**Explore Live Demo (Sharma / Athees Café)**](https://arcmate-web.vercel.app) • [**Architecture**](#-system-architecture) • [**Features**](#-core-capabilities--deep-dive) • [**Local Setup**](#-quickstart--local-setup) • [**API Reference**](#-api--websocket-protocol)

</div>

---

## 📌 The Problem
Over **60 million** micro, small, and medium retail enterprises (MSMEs) in India collect payments through UPI QR codes and soundboxes every day. However:
1. **Dormant Transaction Logs**: Merchant apps log payments as a static ledger, offering zero predictive intelligence.
2. **Invisible Customer Churn**: Store owners cannot detect when high-frequency regulars stop visiting until months later.
3. **Operational Burden**: Small merchants lack marketing teams or technical knowledge to construct promotional campaigns or re-engagement flows.
4. **Language & Dialect Barriers**: Traditional enterprise software is built with English-first complex menus that fail busy kirana, café, and boutique owners.

## 💡 The Solution: ArcMate
**ArcMate** is not another accounting app — it is an **autonomous digital teammate** that lives alongside the merchant:
- **Listens** to real-time UPI collections and Paytm Soundbox events.
- **Identifies** afternoon slumps, margin risks, and slipping customer cohorts through proactive background reasoning loops (*Daily Eyes*).
- **Proposes & Executes** high-ROI retention campaigns and store workflows under **human-in-the-loop guardrails**.
- **Speaks** the merchant's regional dialect (Hindi, Tamil, Telugu, Kannada, English) with native voice synthesis and authentic Paytm audio feedback.

---

## 📸 Interface Showcase

<table align="center" width="100%">
  <tr>
    <td width="50%">
      <h4 align="center">⚡ Visual Store Workflow Studio</h4>
      <img src="docs/assets/workflow-studio.png" alt="Workflow Studio" style="border-radius: 8px;" />
      <p align="center"><i>Drag-and-drop React Flow canvas for trigger-condition-action store automations.</i></p>
    </td>
    <td width="50%">
      <h4 align="center">👥 Customer Cohort & Churn Radar</h4>
      <img src="docs/assets/customer-cohorts.png" alt="Customer Cohorts" style="border-radius: 8px;" />
      <p align="center"><i>RFM-segmented patron tracking: VIPs, Daily Regulars, Slipping Patrons, and Churn Risks.</i></p>
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h4 align="center">🌐 Modern Merchant Landing & Showcase</h4>
      <img src="docs/assets/landing-hero.png" alt="Landing Page" style="border-radius: 8px;" />
      <p align="center"><i>Interactive showcase presenting live capabilities, system architecture, and demo sandboxes.</i></p>
    </td>
  </tr>
</table>

---

## 🌟 Core Capabilities & Deep Dive

### 1. 📊 Real-Time Merchant Intelligence
- **Daily Financial Pulse**: Live tracking of Gross Revenue, Completed Invoices, Average Ticket Size, and UPI vs. Card split.
- **Settlement Monitor**: Tracks pending bank settlement windows (T+0 / T+1 cycles) and alerts the merchant ahead of cutoff times.
- **Slump Radar**: Anomaly-detection engine detecting abnormal revenue dips during peak operating hours compared against 30-day moving baselines.

### 2. 🤖 Autonomous Teammate (*Gemini Flash-Lite*)
- **Proactive Reasoning Loop (*Daily Eyes*)**: Runs background observation cycles on transactional telemetry without waiting for prompts.
- **Action Proposal Queue**: Instead of taking arbitrary risks, the agent synthesizes structured proposals (e.g., *"Re-engage 47 dormant evening regulars with a 10% coupon"*), showing estimated ROI and cost.
- **Human-in-the-Loop Safeguards**: Merchants have 1-click **Approve**, **Reject**, or **Edit** control over all automated decisions.

### 3. 🔊 Paytm Soundbox 3.0 IoT Integration
- **Direct Telemetry Sync**: Real-time status reporting of connected hardware (Battery %, 4G VoLTE signal, firmware state, and speaker volume).
- **Audio Chime Engine**: Native synthesis of Paytm signature dual-tone chimes (`G5: 784 Hz` & `C6: 1046 Hz`) combined with immediate spoken voice confirmations.
- **Hardware-Triggered Actions**: High-value transactions announce personalized audio acknowledgments through the soundbox.

### 4. ⚡ Visual Store Automation Studio
- **No-Code Node Canvas**: Powered by React Flow, allowing merchants or staff to build visual automations:
  - **Triggers**: High-Value Bill (> ₹1,000), Patron Absent (14+ Days), Daily Settlement Completed, Negative Review Logged.
  - **Conditions**: Ticket Size Threshold, Time-of-Day Filter, Margin Cap Checker.
  - **Actions**: WhatsApp VIP Voucher, Paytm Soundbox Chime Alert, SMS Re-engagement, UPI Refund Draft.

### 5. 🗣️ Multilingual Regional Voice Engine (*Sarvam AI*)
- **Conversational Copilot**: Store owners can speak naturally in English, Hindi, Tamil, Telugu, Kannada, Marathi, or Gujarati.
- **Hands-Free POS Queries**: *"Aaj sham ka collection kitna hua?"* (What is this evening's total collection?) triggers instant audio spoken reports and UI navigation.

### 6. 🛡️ Knowledge Graph & Policy Guardrails (*Cognee*)
- **Store Rules Enforcement**: Hard-coded and merchant-defined constraints stored in a semantic policy graph:
  - Maximum promotional discount capped at **15%**.
  - No customer messaging outside operating hours (e.g., 08:00 AM – 10:30 PM).
  - Minimum gross margin safeguards preventing unprofitable offers.

### 7. 🔒 Multi-Tenant Cloud Architecture
- Built on **Supabase PostgreSQL** with strict **Row-Level Security (RLS)** ensuring zero data cross-talk between merchant tenants.
- End-to-end JWT token validation and role-based permissions.

---

## 🏛️ System Architecture

```mermaid
flowchart TD
    subgraph Clients["Merchant Frontends"]
        Web["React 18 + Vite Web App\n(Tailwind CSS + React Flow)"]
        Soundbox["Paytm Soundbox 3.0 IoT\n(Audio Chimes + Telemetry)"]
    end

    subgraph Gateway["API & Communication Layer"]
        APIGateway["Express API Gateway\n(Port 4000)"]
        WSServer["WebSocket Streaming Hub\n(Realtime Agent Steps)"]
    end

    subgraph AgentCore["Autonomous Agent Brain"]
        Orchestrator["ActionMate Orchestrator\n(Gemini 2.0 / Flash-Lite)"]
        DailyEyes["Daily Eyes Observation Loop\n(Slump & Anomaly Detector)"]
        FinancialAdvisor["Financial & Settlement Advisor"]
    end

    subgraph PolicyEngine["Knowledge & Safeguards"]
        Cognee["Knowledge Engine\n(Store Rules & Constraints)"]
        RiskEval["Policy & Margin Risk Evaluator"]
        ApprovalQueue["Human-in-the-Loop Gate\n(Merchant Review Queue)"]
    end

    subgraph Execution["Engines & Services"]
        Workflow["Visual Workflow Dispatcher\n(n8n Integration)"]
        VoiceEngine["Voice Service\n(Sarvam AI + Soundbox Audio)"]
        DataService["Supabase Cloud Database\n(PostgreSQL + RLS)"]
    end

    Web <-->|REST & WebSocket| APIGateway
    Soundbox <-->|Telemetry & Chimes| APIGateway
    APIGateway <--> AgentCore
    AgentCore --> Cognee
    AgentCore --> RiskEval
    RiskEval --> ApprovalQueue
    ApprovalQueue -->|Merchant Approved| Workflow
    Workflow --> VoiceEngine
    Workflow --> DataService
    AgentCore <--> DataService
```

---

## 📁 Monorepo Structure

```
ActionMate/
├── apps/
│   └── web/                         # Production React 18 + Vite frontend
│       ├── src/
│       │   ├── components/
│       │   │   ├── dashboard/       # Lunor real-time merchant cockpit
│       │   │   ├── workflow/        # React Flow visual automation studio
│       │   │   ├── customers/       # RFM cohort intelligence views
│       │   │   ├── copilot/         # Multilingual conversational AI copilot
│       │   │   ├── approvals/       # Human-in-the-loop action authorization
│       │   │   ├── soundbox/        # Paytm Soundbox IoT telemetry widgets
│       │   │   └── landing/         # Brand landing page & demo runner
│       │   ├── services/            # WebSockets, Audio Chimes, API clients
│       │   └── store/               # Global state & local mock fallbacks
├── services/
│   ├── api-gateway/                 # Express API gateway + WebSocket server
│   ├── agent-orchestrator/          # Autonomous teammate brain (Gemini Flash-Lite)
│   ├── knowledge-service/           # Cognee graph & merchant policy engine
│   ├── workflow-engine/             # Automation runner & trigger dispatcher
│   ├── voice-service/               # Sarvam AI regional voice & Soundbox synth
│   └── data-service/                # Supabase PostgreSQL client & sales analytics
├── packages/
│   ├── shared-schema/               # Shared Zod data contracts
│   └── mcp-core/                    # Model Context Protocol declarations
└── docs/
    └── assets/                      # Application screenshots and architectural assets
```

---

## ⚡ Quickstart & Local Setup

### Prerequisites
- **Node.js**: `20.x` or `22.x` (LTS recommended)
- **npm**: `v9+` or `v10+`

### 1. Clone & Install
```bash
git clone https://github.com/rishabh777dev/arcmate.git
cd arcmate
npm install
```

### 2. Configure Environment
Copy the example `.env.example` file:
```bash
cp .env.example .env
```
Fill in your API credentials:
```env
# AI Models (Gemini Flash-Lite)
GEMINI_API_KEY=your_gemini_api_key
GEMINI_REASONING_MODEL=gemini-3.1-flash-lite

# Sarvam AI Voice Engine
SARVAM_API_KEY=your_sarvam_api_key
ENABLE_SOUNDBOX_AUDIO=true

# Supabase (PostgreSQL & Row-Level Security)
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# Gateway Ports
PORT=4000
WEB_PORT=5173
```

### 3. Run Development Environment
You can start both backend and frontend concurrently:
```bash
# Run all workspaces concurrently
npm run dev:all
```
Or run each service individually:
```bash
# Terminal 1: Start API Gateway (Port 4000)
npm run dev --workspace=services/api-gateway

# Terminal 2: Start Web Application (Port 5173)
npm run dev --workspace=apps/web
```
Open **`http://localhost:5173`** in your browser.

---

## 🌐 Deployment Architecture

| Tier | Platform | Build Command | Output / Entrypoint |
| :--- | :--- | :--- | :--- |
| **Frontend** | [Vercel](https://vercel.com) | `npm run build` | `apps/web/dist` |
| **Backend Gateway** | [Render](https://render.com) | `npm install` | `node services/api-gateway/src/server.js` |
| **Database** | [Supabase](https://supabase.com) | Migration scripts | PostgreSQL with RLS |

---

## 📡 API & WebSocket Protocol

### Core HTTP Endpoints
- `POST /api/auth/login` — Authenticate merchant and issue JWT session.
- `GET /api/store/summary` — Returns real-time sales metrics, customer cohorts, and settlement status.
- `POST /api/agent/chat` — Send query to Gemini autonomous copilot.
- `POST /api/approvals/:id/execute` — Authorize a pending AI-suggested campaign.
- `POST /api/soundbox/test-chime` — Synthesize audio chime and test hardware soundbox broadcast.

### WebSocket Events (`/ws`)
- `AUTH` — Authenticate socket with `merchantId` and JWT.
- `STEP_UPDATE` — Real-time stream of agent reasoning steps:
  ```json
  {
    "step": "POLICY_EVALUATION",
    "status": "COMPLETED",
    "details": "10% discount evaluated against store policies. Margin check PASSED."
  }
  ```
- `TRANSACTION_NEW` — Inbound transaction broadcast triggering instant UI and soundbox sync.

---

## 📄 License
This project is licensed under the **MIT License** — feel free to use, modify, and build upon it.

---

<div align="center">
  <b>Built with ❤️ for Indian Merchants & Retail Entrepreneurs</b><br />
  <sub>Powered by Google Gemini • Supabase • Sarvam AI • Paytm Soundbox IoT</sub>
</div>

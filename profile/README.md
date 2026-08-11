<div align="center">

<img src="https://ecodrix.com/logo.png" alt="ECODrIx Logo" height="80" />

<br/>

# ECODrIx

**The CRM India's SMBs text from.**

<sub>Cosmic Eagle Driven Integration Xchange — WhatsApp-first CRM & automation infrastructure</sub>

<p>
  <a href="https://ecodrix.com"><img src="https://img.shields.io/badge/Website-ecodrix.com-2563EB?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <a href="https://linkedin.com/company/ecodrix"><img src="https://img.shields.io/badge/LinkedIn-Follow-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="https://x.com/ecodrix"><img src="https://img.shields.io/badge/Twitter-Follow-000000?style=flat-square&logo=x&logoColor=white" /></a>
  <a href="https://wa.me/919876543210"><img src="https://img.shields.io/badge/WhatsApp-Chat-25D366?style=flat-square&logo=whatsapp&logoColor=white" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/MSME-Registered-DC2626?style=flat-square" />
  <img src="https://img.shields.io/badge/GST-Registered-7C3AED?style=flat-square" />
  <img src="https://img.shields.io/badge/Meta-Tech%20Provider-1877F2?style=flat-square&logo=meta&logoColor=white" />
  <img src="https://img.shields.io/badge/Razorpay-Tech%20Partner-0C2451?style=flat-square" />
  <img src="https://img.shields.io/github/stars/ecodrix?style=flat-square&label=Stars&color=f59e0b" />
</p>

</div>

<br/>

## 🦅 About ECODrIx

We're a bootstrapped SaaS studio and digital agency based in **Tirupati, Andhra Pradesh**, building the infrastructure layer Indian SMBs actually need — WhatsApp-first, AI-powered, built for how India does business.

Started as a services agency. Used that revenue to self-fund our own product line.

> **Services fund freedom. SaaS creates recurring independence.**

<br/>

## 🧩 Our Products

<table>
  <tr>
    <td width="50%" valign="top">
      <p align="center">
        <img src="https://console.ecodrix.com/icons/erix-crm.svg" alt="ERIX CRM" height="48" />
      </p>
      <h3 align="center">ERIX</h3>
      <p align="center">WhatsApp-first CRM built for SMB sales teams.<br/>Leads, conversations, and pipelines — one place.</p>
    </td>
    <td width="50%" valign="top">
      <p align="center">
        <img src="https://console.ecodrix.com/icons/erix-laie.svg" alt="LAIE" height="48" />
      </p>
      <h3 align="center">LAIE</h3>
      <p align="center">Lead AI Intelligence Engine.<br/>AI-driven lead discovery and enrichment.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p align="center">
        <img src="https://console.ecodrix.com/icons/erix-connect.svg" alt="erix-connect" height="48" />
      </p>
      <h3 align="center">erix-connect</h3>
      <p align="center">Meta & multi-channel gateway.<br/>Embedded Signup, template & campaign management.</p>
    </td>
    <td width="50%" valign="top">
      <p align="center">
        <img src="https://console.ecodrix.com/icons/erix-store.svg" alt="ErixStore" height="48" />
      </p>
      <h3 align="center">ErixStore</h3>
      <p align="center">In-house queue & cache engine.<br/>Our own Redis + BullMQ replacement.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p align="center">
        <img src="https://console.ecodrix.com/icons/erix-flow.svg" alt="erix-flow" height="48" />
      </p>
      <h3 align="center">erix-flow</h3>
      <p align="center">Visual automation builder.<br/>No-code workflow orchestration for SMBs.</p>
    </td>
    <td width="50%" valign="top">
      <p align="center">
        <img src="https://console.ecodrix.com/icons/erix-storage.svg" alt="erix-storage" height="48" />
      </p>
      <h3 align="center">erix-storage</h3>
      <p align="center">Managed file & media storage.<br/>Built for CRM attachments at scale.</p>
    </td>
  </tr>
</table>

<br/>

## 🏗️ Architecture

```mermaid
graph LR
    subgraph Client
        A[Next.js 15 SaaS App]
        B[erix-react Components]
    end

    subgraph SDK
        C["@ecodrix/erix-api"]
    end

    subgraph Server
        D[Express / Hono API]
        E[erix-connect Gateway]
        F[ErixStore Queue & Cache]
    end

    subgraph Data
        G[(Google Cloud SQL<br/>PostgreSQL + Drizzle)]
    end

    subgraph Channels
        H[WhatsApp Cloud API]
        I[Email · AWS SES]
        J[SMS · Voice]
    end

    A --> C
    B --> C
    C --> D
    D --> G
    D --> F
    E --> H
    E --> I
    E --> J
    D --> E

    style A fill:#000,color:#fff
    style D fill:#2563EB,color:#fff
    style G fill:#4169E1,color:#fff
    style H fill:#25D366,color:#fff
```

<br/>

## ⚡ Quick Start

```bash
npm install @ecodrix/erix-api
```

```typescript
import { ErixClient } from "@ecodrix/erix-api";

const erix = new ErixClient({
  apiKey: process.env.ERIX_API_KEY,
  orgId: "your-org-id",
});

// Send a WhatsApp template message
await erix.connect.send("whatsapp", {
  to: "+919876543210",
  template: "order_confirmation",
  params: { orderId: "ORD-1234", amount: "₹2,499" },
});

// Fetch CRM leads
const leads = await erix.crm.leads.list({ status: "new", limit: 20 });
```

<br/>

## 🛠️ Tech Stack

<p>
  <img src="https://img.shields.io/badge/Next.js%2015-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Hono-E36002?style=for-the-badge&logo=hono&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Drizzle%20ORM-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
</p>

<br/>

## 🆚 Why ECODrIx?

|                       | **ECODrIx (ERIX)**               | **Interakt**            | **WATI**                      |
| --------------------- | -------------------------------- | ----------------------- | ----------------------------- |
| **Pricing**           | Usage-based, SMB-friendly        | Per-agent pricing       | Per-agent, expensive at scale |
| **CRM Built-in**      | ✅ Native WhatsApp CRM           | ❌ Separate integration | ❌ Basic contacts only        |
| **Multi-channel**     | WhatsApp + Email + SMS           | WhatsApp only           | WhatsApp only                 |
| **API-first**         | ✅ Full SDK (`erix-api`)         | Limited API             | Basic webhooks                |
| **AI Features**       | Lead scoring, auto-replies, LAIE | ❌                      | ❌                            |
| **Self-hostable**     | Planned (enterprise)             | ❌                      | ❌                            |
| **Indian infra**      | GCP Mumbai, Razorpay native      | AWS Singapore           | AWS Singapore                 |
| **Custom automation** | erix-flow (visual builder)       | Shopify-only flows      | Template-based only           |

<br/>

## 🛎️ Services We Offer

| Service                | Description                                              |
| ---------------------- | -------------------------------------------------------- |
| 🌐 Web Development     | Custom sites & web apps for SMBs                         |
| 📈 SEO                 | Local & national search visibility                       |
| 📢 Meta / Google Ads   | Performance marketing campaigns                          |
| 💬 WhatsApp Automation | Meta Cloud API, template flows                           |
| ✉️ Email Marketing     | AWS SES infra, 50K+ emails/day                           |
| 🗂️ CRM Setup           | ERIX implementation & customization                      |
| 🏗️ Custom ERP          | Enterprise builds (manufacturing, healthcare, logistics) |

<br/>

## 📊 Milestones

- ✅ Founded early 2026 — solo, Tirupati, Andhra Pradesh
- ✅ Google for Startups & AWS Activate credits secured
- ✅ Sarvam Startup Program — accepted
- ✅ Meta Tech Provider — approved, Embedded Signup live
- ✅ Razorpay Technology Partner — confirmed
- ✅ npm packages published: `@ecodrix/erix-api`, `@ecodrix/erix-react`
- 🔄 ERIX CRM — beta validation with first paying SMB users
- 🔄 Enterprise ERP rollout — manufacturing sector (Andhra Pradesh)

<br/>

## �️ Roadmap

| Quarter | Feature                                                    | Status         |
| ------- | ---------------------------------------------------------- | -------------- |
| Q3 2026 | AI Inbox Assistant — auto-reply suggestions, smart routing | 🔄 In progress |
| Q3 2026 | erix-flow v2 — visual drag-and-drop automation builder     | 🔄 Building    |
| Q4 2026 | Multi-tenant white-label — resell ERIX under your brand    | 📋 Planned     |
| Q4 2026 | Mobile app (React Native) — full CRM on the go             | 📋 Planned     |
| Q1 2027 | Self-hosted enterprise edition                             | 📋 Planned     |

<br/>

## 📦 Open Source

| Package                                                                    | Description            | License |
| -------------------------------------------------------------------------- | ---------------------- | ------- |
| [`@ecodrix/erix-api`](https://www.npmjs.com/package/@ecodrix/erix-api)     | Core ERIX platform SDK | BSL     |
| [`@ecodrix/erix-react`](https://www.npmjs.com/package/@ecodrix/erix-react) | React component bundle | —       |

<br/>

## 💡 How We Work

- **Ship lean, validate real** — features earn their place after real users ask for them
- **Solo doesn't mean small** — enterprise-grade infrastructure, lean execution
- **Local roots, national reach** — Tier-2 India built, pan-India served
- **Own the stack** — in-house tooling over vendor lock-in wherever it counts

<br/>

## 👤 Founder

<table>
  <tr>
    <td width="80" valign="top">
      <img src="https://avatars.githubusercontent.com/u/75924227?v=4&size=64" width="64" height="64" style="border-radius:50%" alt="Dhanesh" />
    </td>
    <td valign="top">
      <strong>Dhanesh</strong><br/>
      Solo founder & full-stack engineer. Building the WhatsApp infrastructure layer India's SMBs deserve — from Tirupati, one commit at a time.<br/>
      <a href="https://github.com/dhanesh-ecodrix">GitHub</a> · <a href="https://linkedin.com/in/dhanesh-ecodrix">LinkedIn</a>
    </td>
  </tr>
</table>

<br/>

## 🤝 Work With Us

<div align="center">

<a href="https://portfolio.ecodrix.com/">
  <img src="https://img.shields.io/badge/💼_SMB_Owner%3F-Get_ERIX_Access-2563EB?style=for-the-badge" />
</a>
&nbsp;
<a href="https://www.npmjs.com/org/ecodrix">
  <img src="https://img.shields.io/badge/🧩_Developer%3F-Explore_Packages-000000?style=for-the-badge" />
</a>
&nbsp;
<a href="mailto:contact@ecodrix.com">
  <img src="https://img.shields.io/badge/🤝_Partner%3F-Reach_Out-7C3AED?style=for-the-badge" />
</a>

</div>

<br/>

<div align="center">

---

📍 **Tirupati, Andhra Pradesh, India**

Built solo. Growing fast. 🦅

<sub>© 2026 ECODrIx. All rights reserved.</sub>

</div>

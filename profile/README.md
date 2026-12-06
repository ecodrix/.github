<div align="center">

<img src="https://ecodrix.com/logo.png" alt="ECODrIx" height="72" />

# ECODrIx

**CRM, messaging and automation — one platform, one SDK.**

<sub>Cosmic Eagle Driven Integration Xchange</sub>

<br/><br/>

[ecodrix.com](https://ecodrix.com) &nbsp;·&nbsp; [Get ERIX](https://portfolio.ecodrix.com/) &nbsp;·&nbsp; [npm](https://www.npmjs.com/org/ecodrix) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/company/ecodrix) &nbsp;·&nbsp; [X](https://x.com/ecodrix)

</div>

---

## ERIX

The core product. A CRM where every lead, deal and payment sits next to the conversation it came from.

- **Shared WhatsApp inbox** — the whole team works one number, every chat tied to a lead
- **Leads & pipelines** — stages, owners, follow-ups, notes
- **Payments** — connect your Razorpay account, collect inside the chat
- **Appointments** — booking synced with Google Calendar and Meet

## The ERIX platform

| Module | What it does |
| --- | --- |
| **erix-connect** | Messaging gateway. WhatsApp Embedded Signup, template approval, broadcasts and campaigns. Email over AWS SES. |
| **erix-flow** | Drag-and-drop automation builder. Triggers, conditions and actions across CRM, WhatsApp and email. |
| **LAIE** | Lead Acquisition Intelligence Engine. Collects leads and enriches them in a waterfall before they land in ERIX. |
| **ErixStore** | Queue and cache engine built on Postgres. Powers background jobs across the platform. |
| **erix-storage** | File and media storage for chats, documents and CRM attachments. |

All modules share one account, one database and one API.

## Build on ERIX

```bash
npm install @ecodrix/erix-api
```

```ts
import { ErixClient } from "@ecodrix/erix-api";

const erix = new ErixClient({
  apiKey: process.env.ERIX_API_KEY,
  orgId: "your-org-id",
});

// Send a WhatsApp template
await erix.connect.send("whatsapp", {
  to: "+919876543210",
  template: "order_confirmation",
  params: { orderId: "ORD-1234", amount: "₹2,499" },
});

// Pull new leads
const leads = await erix.crm.leads.list({ status: "new", limit: 20 });
```

| Package | What it is | License |
| --- | --- | --- |
| [`@ecodrix/erix-api`](https://www.npmjs.com/package/@ecodrix/erix-api) | Typed SDK for every ERIX module | BSL |
| [`@ecodrix/erix-react`](https://www.npmjs.com/package/@ecodrix/erix-react) | Drop-in React components for ERIX | — |

```mermaid
graph LR
  A[Your app] --> C["@ecodrix/erix-api"]
  B[erix-react] --> C
  C --> D[ERIX API]
  D --> CRM[ERIX CRM]
  D --> F[erix-flow]
  D --> L[LAIE]
  D --> E[erix-connect]
  D --> S[ErixStore]
  E --> H[WhatsApp]
  E --> I[Email]
```

**Under the hood** — Next.js 15 · Express + Hono · PostgreSQL on Cloud SQL · Drizzle · GCP Mumbai · AWS SES · Meta Cloud API · Razorpay

<sub>Meta Tech Provider · Razorpay Technology Partner · Google for Startups · AWS Activate · Sarvam Startup Program</sub>

---

<div align="center">

**[Get ERIX →](https://portfolio.ecodrix.com/)** &nbsp;&nbsp; **[Explore the SDK →](https://www.npmjs.com/org/ecodrix)** &nbsp;&nbsp; **[contact@ecodrix.com](mailto:contact@ecodrix.com)**

</div>

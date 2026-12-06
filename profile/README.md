<div align="center">

<img src="https://ecodrix.com/logo.png" alt="ECODrIx" height="72" />

# ECODrIx

**Business software for Indian SMBs, built around WhatsApp.**

<sub>Cosmic Eagle Driven Integration Xchange · Tirupati, Andhra Pradesh</sub>

<br/><br/>

[ecodrix.com](https://ecodrix.com) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/company/ecodrix) &nbsp;·&nbsp; [X](https://x.com/ecodrix) &nbsp;·&nbsp; [npm](https://www.npmjs.com/org/ecodrix) &nbsp;·&nbsp; [contact@ecodrix.com](mailto:contact@ecodrix.com)

</div>

---

A clinic in Tirupati doesn't run on email. Patients message on WhatsApp. Staff follow up on WhatsApp. Half the leads live in someone's phone. Most CRMs are built for a different way of working.

We build for this one. In **ERIX**, the WhatsApp conversation *is* the record — leads, follow-ups, payments and automations hang off the chat, not a form nobody fills.

We're bootstrapped. Client work — websites, SEO, ads, WhatsApp setups — pays for the product. No investors. No middleware we can't replace.

## What we build

| | |
| --- | --- |
| **ERIX** | CRM with a shared WhatsApp inbox. Leads, pipelines, follow-ups and Razorpay payments, attached to the conversation. |
| **erix-connect** | Our Meta gateway. WhatsApp Embedded Signup, templates and broadcasts. Email through AWS SES. |
| **erix-flow** | Visual automation builder. *"Lead went quiet for 2 days? Send the reminder."* No code. |
| **LAIE** | Lead Acquisition Intelligence Engine. Finds and enriches leads before they reach the CRM. |
| **ErixStore** | Queue and cache on Postgres. Written in-house so we don't need Redis. |
| **erix-storage** | File and media storage for CRM attachments. |

## For developers

Everything in ERIX is reachable through one typed SDK.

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
| [`@ecodrix/erix-api`](https://www.npmjs.com/package/@ecodrix/erix-api) | Core platform SDK | BSL |
| [`@ecodrix/erix-react`](https://www.npmjs.com/package/@ecodrix/erix-react) | React components for ERIX | — |

**Stack** — Next.js 15 · Express + Hono · PostgreSQL on Cloud SQL · Drizzle · GCP Mumbai · AWS SES · Meta Cloud API · Razorpay

```mermaid
graph LR
  A[Next.js app] --> C["@ecodrix/erix-api"]
  B[erix-react] --> C
  C --> D[Express / Hono API]
  D --> G[(Cloud SQL · Postgres)]
  D --> F[ErixStore]
  D --> E[erix-connect]
  E --> H[WhatsApp Cloud API]
  E --> I[AWS SES]
```

## How we work

- **India first, not India later.** INR, GST, +91 numbers, data hosted in Mumbai.
- **Own the hard parts.** Queue, cache, storage, automation engine — built in-house, so our pricing isn't set by someone else's invoice.
- **Users before roadmap.** A feature ships when a paying business asks for it, not when it looks good on a slide.
- **Small team, no shortcuts on infra.** Typed SDK, versioned schema, our own GCP.

<sub>Meta Tech Provider · Razorpay Technology Partner · Google for Startups · AWS Activate · Sarvam Startup Program · MSME (Udyam) registered</sub>

## Work with us

- **Run a business?** [See ERIX →](https://portfolio.ecodrix.com/)
- **Building on ERIX?** [Packages on npm →](https://www.npmjs.com/org/ecodrix)
- **Need a site, SEO or a WhatsApp setup?** [contact@ecodrix.com](mailto:contact@ecodrix.com)

---

<sub>Founded and built by [Dhanesh](https://github.com/dhanesh1232) in Tirupati, Andhra Pradesh.</sub>

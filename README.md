# Vendor onboarding: approve a supplier and download the record

[Vendor onboarding automation](https://noca.ai/solutions/vendor-onboarding/) is the Noca solution this demo belongs to. This repository holds a short prompt for a public page with fictional data. It does not connect to a live system.

## What the demo does

The page shows supplier Harbor Analytics GmbH, a placeholder tax ID, and a document status. It shows an approval status. The Download button saves the vendor record. It does not sign in to an ERP.

Open the live page at https://app.noca.ai/s/DObClgg.

## Flow

```mermaid
flowchart LR
  page[Public page] --> change[Change the approval status]
  change --> file[Download vendor record]
```

## Quick start

1. Open the live demo: https://app.noca.ai/s/DObClgg
2. Change the approval status and download the vendor record.
3. To rebuild it, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=vendor-onboarding-demo).

## The exact prompt

```text
Create a public vendor onboarding page. Prefill supplier Harbor Analytics GmbH, a tax ID placeholder, and a document status. Show an approval status and a Download button for the vendor record. No login and no ERP.
```

## How it works

The prompt asks for the page and the fictional records. Noca builds the page. This repository stores the prompt and the product links. It does not call an outside API. The published view link above is the live demo.

## FAQ

### Where is the live demo?

Open the live page linked in this repo. It shows the fictional supplier and does not connect to a live ERP.

### Does this demo connect to a live ERP?

No. Harbor Analytics GmbH, Northwind Labs, and Maya Cohen are fictional. Do not add a live ERP connection to this sample.

### What should happen when the approval status changes?

The page should download an updated vendor record. A dialog with only Done is not enough for this demo.

### Can I run this from Claude or ChatGPT?

Yes, through the Noca MCP Server, once a real connection exists. Do not paste a workspace URL into this repo.

### Why is there no local script?

A local script would not show the Noca solution. The published page is the demo.

### How is this different from the customer onboarding demo?

The customer demo is a welcome task list. This demo is a supplier record, with a document status and an approval status.

## Related Noca products

- [Vendor onboarding automation](https://noca.ai/solutions/vendor-onboarding/)
- [AI Form Builder](https://noca.ai/ai-form-builder/)
- [Document Generation](https://noca.ai/document-generation/)
- [Approval Workflow](https://noca.ai/approval-workflow/)
- Solution: [Vendor onboarding automation](https://noca.ai/solutions/vendor-onboarding/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.

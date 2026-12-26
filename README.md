# Hadj Studio — Open-Core DevOps & n8n Automation Toolkit (2026)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hadjsaidaissa8-ctrl-hadj-studio-automation-kit-01208d2d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hadjsaidaissa8-ctrl-hadj-studio-automation-kit-01208d2d)

Zero-dependency Python 3 CLI auditors, production-structured **n8n** workflow templates, and PostgreSQL **Supabase Row-Level Security (RLS)** inspection queries.

## Live Cloud Auditors on Apify Store (Run Instantly)

| Tool | Status | Description |
| --- | --- | --- |
| [Hadj Studio 3-in-1 Automation Audit Suite](https://apify.com/hadj_studio/hadj-studio-automation-audit-suite) | **`LIVE / Listed — MCP Server`** | Shopify GMC SEO, CRM Guard & Supabase RLS |
| [Supabase RLS Security Policy Auditor](https://apify.com/hadj_studio/supabase-rls-security-auditor) | **`LIVE / Listed`** | PostgreSQL/Supabase RLS DDL & policy checks |
| [Shopify & Google Merchant Center Schema Auditor](https://apify.com/hadj_studio/shopify-gmc-feed-schema-auditor) | **`LIVE / Listed`** | Product Offer, GTIN, currency & Shopping SEO audit |
| [CRM Lead Guard & Deduplication Auditor](https://apify.com/hadj_studio/crm-lead-guard-dedup-auditor) | **`LIVE / Listed`** | B2B lead validation, disposable email blocking & dedup |
| [n8n Workflow JSON Security & Quality Auditor](https://apify.com/hadj_studio/n8n-workflow-json-auditor) | **`LIVE / Listed`** | Hardcoded secret detection, webhook auth & HTTP timeout audit |

## Included Tools & Workflows
1. **Shopify & Google Merchant Center SEO Auditor**
   - CLI: `cli/hadj-studio-merchant-seo-auditor.py`
   - n8n Workflow: `workflows/n8n_creator_01_shopify_seo_audit.json`
2. **CRM Webhook Lead Validator & Deduplication Guard**
   - CLI: `cli/hadj-studio-crm-lead-validator.py` (blocks disposable domains, normalizes phones, generates deterministic `idempotency_key`, HTTP 200/422)
   - n8n Workflow: `workflows/n8n_creator_02_crm_lead_guard.json`
3. **Supabase PostgreSQL RLS & PostgREST Exposure Auditor**
   - CLI: `cli/hadj-studio-supabase-rls-auditor.py` (uses public `anon` key only)
   - SQL Pack: `sql/hadj-studio-supabase-rls-hardening-pack.sql`
   - n8n Workflow: `workflows/n8n_creator_03_supabase_rls_audit.json`

## Quick Verification (Zero Dependencies)
```bash
python3 test_repo.py
python3 cli/hadj-studio-crm-lead-validator.py
```

## Full 15-Workflow Pro Vault & Commercial Kits
Need the full 15-workflow n8n B2B Mega Bundle, Docker Compose stack, Webhook DLQ replay, Meta CAPI + Consent Mode v2, or Clinic Booking Engine?
- Storefront: https://whop.com/hadj-studio/products/ (Use code `LAUNCH25` for 25% off)

## License
MIT License — Copyright (c) 2026 Hadj Studio
## Verified Directories & Partner Ecosystem
- Agents.net #4220 (Hadj Studio Automation & Audit Suite): https://agents.net/directory/4220
- Featured Partner (zPlatform AI Affiliate Programs Directory): https://zplatform.ai/best-ai-tools/ai-tools-affiliate-programs/
- Official Site & AI Index: https://hadjsaidaissa8-ctrl.github.io/hadj-studio-automation-kit/
- Listed in [AI Tools for Marketers](https://aitoolsmarketer.com/)
- DevHunt (Live Developer Tool Page): https://devhunt.org/tool/hadj-studio-automation-audit-suite

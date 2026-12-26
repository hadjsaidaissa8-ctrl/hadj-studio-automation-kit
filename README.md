# Hadj Studio — Open-Core DevOps & n8n Automation Toolkit (2026)

Zero-dependency Python 3 CLI auditors, production-structured **n8n** workflow templates, and PostgreSQL **Supabase Row-Level Security (RLS)** inspection queries.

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

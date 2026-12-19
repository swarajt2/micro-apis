# ST2 Edge Micro-APIs (Live on RapidAPI)

Fast, globally distributed edge APIs built for AI agents, n8n/Make/Zapier automations, and B2B SaaS apps. Free 100 req/mo tier + Pro plans from $9.99/mo.

## 1. MailGuard — Email & Domain Deliverability Hygiene API
- **Subscribe & Test Live**: https://rapidapi.com/Swaraj--Gx_iIxN-/api/mailguard-email-domain-hygiene
- **Endpoints**:
  - `GET /v1/verify?email=founder@stripe.com` — Syntax, typo suggestion (`gmial.com` → `gmail.com`), disposable & role-account flags, live MX/SPF/DMARC lookup, mail provider fingerprinting, and 0–100 score.
  - `POST /v1/verify-batch` — Verify up to 50 emails in a single request.
  - `GET /v1/domain-health?domain=stripe.com` — Full MX, SPF, DMARC policy & deliverability audit.

## 2. CleanMD — Website-to-LLM Markdown & AI-Readiness API
- **Subscribe & Test Live**: https://rapidapi.com/Swaraj--Gx_iIxN-/api/cleanmd-website-to-llm-markdown
- **Endpoints**:
  - `GET /v1/extract?url=https://example.com` (also `POST /v1/extract`) — Strips nav/footer/scripts and returns clean LLM-ready Markdown, OpenGraph metadata, JSON-LD structured data, links, and estimated token count.
  - `GET /v1/ai-readiness?url=https://example.com` — Checks `llms.txt`, `robots.txt` AI-crawler rules (`GPTBot`, `ClaudeBot`, `PerplexityBot`), and `sitemap.xml`.

## 3. IndiaBiz — GSTIN, PAN, GST Split, IFSC & UPI Utility API
- **Subscribe & Test Live**: https://rapidapi.com/Swaraj--Gx_iIxN-/api/indiabiz-gstin-pan-ifsc-upi-utility
- **Endpoints**:
  - `GET /v1/gstin?gstin=...` — Official Mod-36 checksum verification, Indian state decode, embedded PAN & entity type.
  - `GET /v1/pan?pan=...` — Format validation & holder entity classification.
  - `GET /v1/gst-calc?amount=1000&rate=18&from_state=27&to_state=27` — Exact intra-state CGST/SGST vs inter-state IGST calculation (supports tax-inclusive reverse calculation).
  - `GET /v1/ifsc?code=HDFC0000240` — Live RBI IFSC branch lookup (Bank, Branch, Address, MICR, NEFT/RTGS/IMPS/UPI).
  - `GET /v1/upi-uri?pa=merchant@okhdfcbank&pn=Acme&am=499` — Validates VPA and builds NPCI-compliant `upi://pay` links.
  - `GET /v1/states` — Official Indian GST state & UT codes.

## Ready-to-Import n8n Workflow Templates
- [n8n-cleanmd-workflow.json](examples/n8n-cleanmd-workflow.json) — Extract clean LLM Markdown from any URL inside n8n
- [n8n-mailguard-workflow.json](examples/n8n-mailguard-workflow.json) — Batch-verify up to 50 email leads in n8n

---

Also check out our local-first browser extensions & tools at https://swarajt2.github.io/.

<!-- st2-ecosystem:start -->
## More ST2 Developer Tools

| Type | Tools |
|---|---|
| **Browser extensions** (Edge & Firefox) | PromptDock ([Edge](https://microsoftedge.microsoft.com/addons/detail/nfgkopkjmboiffohpddemnkimbmnpfcb) · [Firefox](https://addons.mozilla.org/addon/promptdock-ai-vault/)) · TableSnap ([Edge](https://microsoftedge.microsoft.com/addons/detail/afjfbdhdcgolnfhimcklifaihhidoofo) · [Firefox](https://addons.mozilla.org/addon/tablesnap-local-exporter/)) |
| **npm packages** | [st2-mcp-server](https://www.npmjs.com/package/st2-mcp-server) · [st2-dev-cli](https://www.npmjs.com/package/st2-dev-cli) |
| **Apify Actors** | [Website → LLM Markdown](https://apify.com/swarajt2/st2-website-to-llm-markdown) · [Email & Domain Enricher](https://apify.com/swarajt2/st2-email-domain-enricher) · [Contact & Tech Enricher](https://apify.com/swarajt2/st2-website-contact-tech-enricher) · [India GSTIN/PAN/IFSC Validator](https://apify.com/swarajt2/st2-indiabiz-bulk-validator) · [SEO Meta & Schema Auditor](https://apify.com/swarajt2/st2-bulk-seo-meta-schema-auditor) |
| **RapidAPI** | [CleanMD](https://rapidapi.com/Swaraj--Gx_iIxN-/api/cleanmd-website-to-llm-markdown) · [IndiaBiz](https://rapidapi.com/Swaraj--Gx_iIxN-/api/indiabiz-gstin-pan-ifsc-upi-utility) · [MailGuard](https://rapidapi.com/Swaraj--Gx_iIxN-/api/mailguard-email-domain-hygiene) |
| **Guides** | [Guides & Solutions](https://swarajt2.github.io/solutions/) · [ST2 Studio Hub](https://swarajt2.github.io/) |
<!-- st2-ecosystem:end -->

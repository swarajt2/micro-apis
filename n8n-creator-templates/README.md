# ST2 – n8n Creator Hub Submission Kit

Three importable workflows (`Workflows → Import from File`). All use RapidAPI headers `X-RapidAPI-Key` (placeholder `REPLACE_WITH_YOUR_RAPIDAPI_KEY`) and `X-RapidAPI-Host`. Each contains a Sticky Note explaining setup, as the Creator Hub requires.

**Creator Bio (use for all):** ST2 builds small, fast, developer-friendly APIs and automation templates. Our workflows are production-minded: validated inputs, clear routing, and documented setup. GitHub: https://github.com/swarajt2 · Articles: https://dev.to/swarajt2

---

## 1. Website to RAG Chunks with CleanMD
File: `01-cleanmd-rag-scraper.json`

**Title:** Scrape Any Website into LLM-Ready RAG Chunks (Clean Markdown)

**Short Summary:** Convert web pages into clean Markdown, check the token budget, and split the result into heading-aware, overlapping chunks ready for embeddings and vector databases. Works from a manual run or a webhook.

**Setup Instructions:**
1. Subscribe to "CleanMD – Website to LLM Markdown" on RapidAPI (free tier available).
2. Paste your key into the `X-RapidAPI-Key` header of the **CleanMD Extract Markdown** node.
3. Edit the URL list in **Set URLs**, or POST `{"urls":["https://..."]}` to the webhook.
4. Run the workflow. Connect the **Chunk Markdown for RAG** output to your Embeddings / Vector Store node.
5. Tune `MAX`/`OVERLAP` in the Code node and the token budget (12000) in the IF node.

**Tags:** RAG, AI, LLM, Web Scraping, Markdown, Vector Database, Embeddings, Content

---

## 2. Signup Email Hygiene with MailGuard
File: `02-mailguard-signup-hygiene.json`

**Title:** Block Fake Signups: Email Verification, Typo Fix & Disposable Detection

**Short Summary:** Verify every new signup or lead in real time. Typos return a suggested correction, disposable addresses trigger a Slack alert and rejection, and high-score emails continue to your CRM.

**Setup Instructions:**
1. Subscribe to "MailGuard – Email & Domain Hygiene" on RapidAPI (free tier available).
2. Paste your key into **MailGuard Verify Email**.
3. Replace `REPLACE_WITH_SLACK_WEBHOOK_URL` in **Slack Alert** (or remove the node).
4. Swap **Push to CRM** for your HubSpot / Pipedrive / Airtable / Google Sheets node.
5. Activate and POST `{"email":"user@example.com"}` to the production webhook URL.

**Tags:** Email Verification, Lead Generation, Signup, CRM, Slack, Data Quality, Marketing

---

## 3. Indian B2B GST Invoice with UPI Link
File: `03-indiabiz-gstin-upi-invoice.json`

**Title:** GSTIN Validation + CGST/SGST/IGST Split + UPI Payment Link

**Short Summary:** Take a B2B order, validate the buyer's GSTIN checksum, calculate the correct CGST/SGST or IGST split, generate an NPCI UPI payment link, and respond with a clean invoice JSON.

**Setup Instructions:**
1. Subscribe to "IndiaBiz – GSTIN, PAN, IFSC & UPI Utility" on RapidAPI (free tier available).
2. Paste your key into all three IndiaBiz HTTP nodes.
3. In **Build Invoice** set your UPI ID and business name.
4. POST `{"gstin":"27AAPFU0939F1ZV","amount":10000,"seller_state":"29","rate":18,"order_id":"A-101"}` to the webhook (optional `buyer_state`).
5. Invalid GSTINs return HTTP 422.

**Tags:** India, GST, GSTIN, UPI, Invoicing, Payments, Finance, E-commerce

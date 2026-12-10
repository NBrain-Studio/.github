# NBrain (منظومة إن برين — nbra.in)

**Independent Egyptian & MENA AI Engineering, GCC E-Invoicing ERP, Clinical Medical Imaging, Rust/WebAssembly Creative Engines & 16KB Mobile Studio** — founded in Cairo, Egypt by **[Eng. Nadeem Mohamed Badr El-Din (م. نديم محمد بدر الدين)](https://nadeembadr.com/about/)** ([Wikidata `Q142410433`](https://www.wikidata.org/wiki/Q142410433) · [ORCID `0009-0005-5836-2631`](https://orcid.org/0009-0005-5836-2631) · [OpenAlex `A5166640799`](https://openalex.org/A5166640799)).

<!-- TOP6-FLAGSHIP-PINS -->
## Pinned Flagship Packages (Top 6 Core Repositories — Start Here)

| Flagship Repository | Core Engineering Scope | Verification & DOI |
| :--- | :--- | :--- |
| [**`nbrain-zatca-mcp`**](https://github.com/NBrain-Studio/nbrain-zatca-mcp) | Official MCP Registry Server (`v1.1.0`) for Saudi ZATCA Phase 1/2 & UAE PINT-AE | [CERN DOI `10.5281/zenodo.24876434`](https://doi.org/10.5281/zenodo.24876434) · `POST https://nbra.in/mcp` |
| [**`nbrain-zatca-tlv`**](https://github.com/NBrain-Studio/nbrain-zatca-tlv) | Zero-Dependency Python ZATCA Fatoora TLV QR Encoder/Decoder & Decimal 15% VAT SDK | [Context7 Indexed](https://context7.com/nbrain-studio/nbrain-zatca-tlv) · [`zatca.nbra.in`](https://zatca.nbra.in) |
| [**`nbrain-dicom-scrub`**](https://github.com/NBrain-Studio/nbrain-dicom-scrub) | Zero-Dependency Clinical DICOM Part-10 Header & Odd-Group PHI Auditing Toolkit | [CERN DOI `10.5281/zenodo.24878315`](https://doi.org/10.5281/zenodo.24878315) · [`nbra.in/tools/dicom-anonymizer`](https://nbra.in/tools/dicom-anonymizer) |
| [**`nbrain-arabic-deterministic-rag`**](https://github.com/NBrain-Studio/nbrain-arabic-deterministic-rag) | Zero-Dependency Arabic Normalizer, GEO-SFE Chunker, BM25/RRF & SHA-256 Citation Lock | [CERN DOI `10.5281/zenodo.24880630`](https://doi.org/10.5281/zenodo.24880630) |
| [**`nbrain-clinical-conformal-calibration`**](https://github.com/NBrain-Studio/nbrain-clinical-conformal-calibration) | Split Conformal Risk Control, Temperature Scaling & Croissant 1.1 Thoracic Radiology AI | [CERN DOI `10.5281/zenodo.24935523`](https://doi.org/10.5281/zenodo.24935523) |
| [**`nbrain-cephtrace-geo`**](https://github.com/NBrain-Studio/nbrain-cephtrace-geo) | IEEE-754 `float64` 29-Landmark Orthodontic Cephalometric Geometry Solver (`MedCore CephTrace`) | [`nadeembadr.com/case-studies/medcore-cephtrace/`](https://nadeembadr.com/case-studies/medcore-cephtrace/) |
<!-- /TOP6-FLAGSHIP-PINS -->

## Featured Production Flagships (Start Here — For CTOs, Hospitals & Enterprise Teams)
| Flagship System | Production Proof & Live Demo | Canonical Source & Registry |
| :--- | :--- | :--- |
| **1. Nabd Masr — Clinical Chest X-Ray AI** | **94.99% Mean AUROC** (`VinDr-CXR`), **50,525 held-out scans**, Egyptian Cabinet Spotlight · [`nabdmasr.nbra.in`](https://nabdmasr.nbra.in) | [`nabd-masr-grand-challenge`](https://github.com/NBrain-Studio/nabd-masr-grand-challenge) · [CERN DOI `10.5281/zenodo.24861741`](https://doi.org/10.5281/zenodo.24861741) |
| **2. ArtCraft — 17-App Rust & WebAssembly Suite** | **16 Live In-Browser WASM Studios** (PSD, NLE, Vector, CAD, PDF/OCR, UI, Excel, DAW), **8,394 commands**, **905 MCP tools** · [`nbra.in/craft`](https://nbra.in/craft) | [`nbrain-artcraft-mcp-spec`](https://github.com/NBrain-Studio/nbrain-artcraft-mcp-spec) · Official MCP Registry |
| **3. Saudi ZATCA Phase 1/2 & Pan-MENA E-Invoicing** | Pure-Python `secp256k1` CSR, TLV Tags 1–9, UBL 2.1 XML & 12-Tool Live HTTP MCP · [`nbra.in/tools`](https://nbra.in/tools) | [`nbrain-zatca-mcp`](https://github.com/NBrain-Studio/nbrain-zatca-mcp) · [`nbrain-zatca-phase2-crypto`](https://github.com/NBrain-Studio/nbrain-zatca-phase2-crypto) |
| **4. Egypt Tax Authority (ETA) & UHIS/GAHAR FHIR** | Official `sdk.invoicing.eta.gov.eg` SHA-256 UUID + Egypt UHIA HL7 FHIR R4 & 14-Digit National ID · [`nbra.in/tools/egypt-uhis-fhir`](https://nbra.in/tools/egypt-uhis-fhir) | [`nbrain-egypt-eta`](https://github.com/NBrain-Studio/nbrain-egypt-eta) · [`nbrain-egypt-uhis-fhir`](https://github.com/NBrain-Studio/nbrain-egypt-uhis-fhir) |
| **5. Saudi CHI NPHIES FHIR & SDAIA PDPL Privacy** | HL7 FHIR R4 Claims, Saudi Luhn ID, Cross-Border Residency Gate & Arabic-Indic PII Tokenizer · [`nbra.in/tools/sdaia-pdpl-auditor`](https://nbra.in/tools/sdaia-pdpl-auditor) | [`nbrain-saudi-nphies-fhir`](https://github.com/NBrain-Studio/nbrain-saudi-nphies-fhir) · [`nbrain-sdaia-pdpl-privacy`](https://github.com/NBrain-Studio/nbrain-sdaia-pdpl-privacy) |
| **6. MedCore CephTrace & HIPAA DICOM Scrubbing** | IEEE-754 `float64` 29-landmark orthodontic geometry & zero-upload DICOM Part-10/DICOMweb PHI anonymizer · [`cephtrace.nbra.in`](https://cephtrace.nbra.in) | [`nbrain-cephtrace-geo`](https://github.com/NBrain-Studio/nbrain-cephtrace-geo) · [CERN DOI `10.5281/zenodo.24878315`](https://doi.org/10.5281/zenodo.24878315) |

> **Supply-Chain Anti-Squatting Policy:** Install NBrain packages directly from verified `github.com/NBrain-Studio` tags (`pip install "git+https://github.com/NBrain-Studio/<repo>.git@v1.0.0"`), Go Proxy, JitPack, or signed `ghcr.io/nbrain-studio/*` containers. Full provenance manifest: [`nbra.in/.well-known/nbrain-supply-chain.json`](https://nbra.in/.well-known/nbrain-supply-chain.json).

## Live Flagship Web Tools, APIs & Certification (`https://nbra.in`)
- **Free Saudi ZATCA Phase 1 & 2 QR Inspector (WebMCP)**: https://nbra.in/tools/zatca-qr-inspector
- **Free UAE Peppol PINT-AE UBL 2.1 XML & 15-Digit FTA TRN Validator**: https://nbra.in/tools/uae-peppol-einvoice-validator
- **Free GCC & Egypt VAT Invoice Builder (KSA 15% · EGY 14% · BHR 10% · UAE/OMN 5%)**: https://nbra.in/tools/saudi-egypt-vat-invoice
- **Free Browser DICOM Part-10 Header & Private-Tag Anonymizer**: https://nbra.in/tools/dicom-anonymizer
- **Free OpenBadges 3.0 GCC E-Invoicing & AI Certification (1-Click LinkedIn)**: https://nbra.in/certifications
- **2026–2027 State of MENA E-Invoicing & Clinical AI Benchmark Report**: https://nbra.in/reports/mena-einvoicing-ai-2026
- **Free Egypt Tax Authority (ETA v1.0) JSON & EGS Validator**: https://nbra.in/tools/egypt-eta-validator
- **Free Jordan JoFotara (16%), Bahrain (10%) & Oman Fawtara (5%) Validator**: https://nbra.in/tools/jordan-oman-einvoice
- **2026–2027 Pan-MENA E-Invoicing Mandates Matrix & Shadow-DOM Embed Widget**: https://nbra.in/tools/mena-einvoicing-tracker
- **Enterprise MENA E-Invoicing & Production AI Readiness Diagnostic**: https://nbra.in/tools/readiness-diagnostic
- **Enterprise Security, Saudi PDPL, HIPAA & Cryptographic Trust Center**: https://nbra.in/trust
- **Open Research Datasets & Google Dataset Search Portal**: https://nbra.in/datasets
- **Live MCP Server (`POST /mcp`) · OpenAPI 3.1 (`/openapi.json`) · Google A2A Card (`/.well-known/agent-card.json`)**

## Open-Source Engineering Ecosystem (48 Public Repositories)
| Repository | Category | Purpose |
| :--- | :--- | :--- |
| [`nbrain-zatca-mcp`](https://github.com/NBrain-Studio/nbrain-zatca-mcp) | Official MCP Registry + GHCR Docker | Saudi ZATCA & UAE PINT-AE MCP Server (`v1.1.0`, Railway/Vercel/Cloudflare templates) |
| [`nbrain-zatca-tlv`](https://github.com/NBrain-Studio/nbrain-zatca-tlv) | Python SDK + JOSS Paper | Zero-dependency Decimal-safe ZATCA Phase 1/2 TLV engine |
| [`zatca-tlv-benchmark`](https://github.com/NBrain-Studio/zatca-tlv-benchmark) | Open Dataset (CC-BY-4.0) | 50-case synthetic validation suite (`DOI: 10.5281/zenodo.24876434`) |
| [`zatca-tlv-validate-action`](https://github.com/NBrain-Studio/zatca-tlv-validate-action) | GitHub Actions Marketplace | CI/CD validator for ZATCA TLV QR & UAE FTA TRN |
| [`nbrain-zatca-vscode`](https://github.com/NBrain-Studio/nbrain-zatca-vscode) | VS Code / Cursor / Open VSX | Inline hover decoder for ZATCA TLV QR strings (`.vsix` in Releases) |
| [`nbrain-zatca-chrome-extension`](https://github.com/NBrain-Studio/nbrain-zatca-chrome-extension) | Chrome Manifest V3 | 100% offline browser extension (`.zip` in Releases) |
| [`n8n-nodes-nbrain-zatca`](https://github.com/NBrain-Studio/n8n-nodes-nbrain-zatca) | n8n Community Node | Workflow automation node for Saudi ZATCA & UAE PINT-AE |
| [`odoo-nbrain-zatca-qr-audit`](https://github.com/NBrain-Studio/odoo-nbrain-zatca-qr-audit) | Odoo 17/18/19 Module | LGPL-3 GCC e-invoicing QR & TRN audit module |
| [`nbrain-zatca-qr-woocommerce`](https://github.com/NBrain-Studio/nbrain-zatca-qr-woocommerce) | WordPress / WooCommerce | UTF-8 byte-safe ZATCA TLV shortcode plugin |
| [`nbrain-salla-zid-zatca-webhook`](https://github.com/NBrain-Studio/nbrain-salla-zid-zatca-webhook) | Saudi Salla / Zid | HMAC-SHA256 webhook -> ZATCA TLV invoice starter |
| [`nbrain-dicom-scrub`](https://github.com/NBrain-Studio/nbrain-dicom-scrub) | Clinical MedAI + JOSS Paper | Zero-dependency DICOM Part-10 header & private-tag PHI scrubber (`v1.1.0`) |
| [`nbrain-flutter-16kb-audit`](https://github.com/NBrain-Studio/nbrain-flutter-16kb-audit) | Android 15/16 & Flutter | Google Play 16KB ELF64 alignment & Arabic RTL linter |
| [`nbrain-ollama-mena-compliance`](https://github.com/NBrain-Studio/nbrain-ollama-mena-compliance) | Local AI (Ollama) | Offline `Modelfile` for GCC e-invoicing & clinical DICOM rules |
| [`nbrain-geo-radar`](https://github.com/NBrain-Studio/nbrain-geo-radar) | Automated Monitoring | Weekly GitHub Actions GEO & Knowledge Graph telemetry radar v3.0 |
| [`nbrain-agent-skills`](https://github.com/NBrain-Studio/nbrain-agent-skills) | `skills.sh` + Claude Marketplace | AI coding agent skills, Claude Code plugin marketplace & Cursor `.mdc` rules |
| [`nbrain-mena-einvoice-rs`](https://github.com/NBrain-Studio/nbrain-mena-einvoice-rs) | Rust SDK (`crates.io` ready) | Zero-dependency safe Rust SDK for ZATCA TLV, Egypt ETA, UAE Peppol & `i128` VAT |
| [`nbrain-mena-einvoice-php`](https://github.com/NBrain-Studio/nbrain-mena-einvoice-php) | PHP 8 & Laravel (`Packagist`) | Zero-dependency Composer package (`nbrain/mena-einvoice`) for MENA e-invoicing |
| [`nbrain-mena-einvoice-dotnet`](https://github.com/NBrain-Studio/nbrain-mena-einvoice-dotnet) | .NET 8 C# SDK (`NuGet`) | Enterprise `decimal` C# SDK (`NBrain.MenaEInvoice`) with XML IntelliSense docs |
| [`nbrain-zatca-flutter`](https://github.com/NBrain-Studio/nbrain-zatca-flutter) | Dart & Flutter (`pub.dev`) | Cross-platform `BigInt` VAT, ZATCA TLV & Arabic RTL BiDi LTR-isolate SDK |
| [`homebrew-tap`](https://github.com/NBrain-Studio/homebrew-tap) | Homebrew · Winget · Postman | Official Homebrew Formula, Winget manifest, Postman v2.1 Collection & OpenAPI 3.1 |
| [`nabd-masr-grand-challenge`](https://github.com/NBrain-Studio/nabd-masr-grand-challenge) | Biomedical Imaging Docker | Grand-Challenge.org blinded thoracic radiograph container (`94.99%` AUROC + Platt) |
| [`nbrain-egypt-eta`](https://github.com/NBrain-Studio/nbrain-egypt-eta) | Egypt ETA MCP & Rust CLI | Egyptian Tax Authority canonicalization, SHA-256 UUID & VAT/WHT validator |
| [`nbrain-saudi-nphies-fhir`](https://github.com/NBrain-Studio/nbrain-saudi-nphies-fhir) | Saudi CHI NPHIES HL7 FHIR | HL7 FHIR R4 claim, ICD-10-AM, dental FDI & Saudi ID Luhn validator |

## Verified CERN Zenodo Publications
- **Nabd Masr (94.99% VinDr-CXR Clinical Chest X-Ray AI)**: https://doi.org/10.5281/zenodo.24861741
- **Saudi ZATCA TLV & Agentic MCP Benchmark**: https://doi.org/10.5281/zenodo.24876434
- **Clinical DICOM Privacy & Float64 Cephalometric Geometry**: https://doi.org/10.5281/zenodo.24878315
- **NBrain Sovereign MENA Fiscal, Healthcare FHIR & MCP Suite**: https://doi.org/10.5281/zenodo.24880630
- **Split-Conformal Risk Control for Clinical Radiology AI & Croissant 1.1**: https://doi.org/10.5281/zenodo.24935523
- **Deterministic Stateless Enterprise Verification & Multi-Protocol MENA MCP**: https://doi.org/10.5281/zenodo.24938375
- **Official CERN Zenodo Community (6/6 Works)**: https://zenodo.org/communities/nbrain
- **Context7 Indexed SDK Docs (9/9 Libraries)**: https://context7.com/?q=nbrain-studio

## Wave 6 Enterprise Banking, Embedded POS, PostgreSQL, Cloud PACS & Maghreb Suite
| Repository | Category | Purpose |
| :--- | :--- | :--- |
| [`nbrain-zatca-phase2-crypto`](https://github.com/NBrain-Studio/nbrain-zatca-phase2-crypto) | ZATCA Phase 2 `secp256k1` CSR | Pure-Python PKCS#10 CSR generator (`OID 1.3.6.1.4.1.311.20.2`), SAN auditor & `PIH` hash-chain engine |
| [`nbrain-gcc-wps-iso20022`](https://github.com/NBrain-Studio/nbrain-gcc-wps-iso20022) | GCC Payroll WPS & ISO 20022 | UAE MOHRE `.SIF`, Saudi HRSD Mudad, `pain.001.001.09` XML & 18-Arab-Country IBAN `MOD-97` |
| [`nbrain-mena-postgres`](https://github.com/NBrain-Studio/nbrain-mena-postgres) | PostgreSQL `PL/pgSQL` (`PGXN`) | In-database ZATCA TLV Base64 QR, `NUMERIC` MENA/Maghreb VAT & Arab IBAN `MOD-97` (Supabase/Neon/RDS) |
| [`nbrain-mena-pos-c99`](https://github.com/NBrain-Studio/nbrain-mena-pos-c99) | Embedded POS ANSI C99 / C++17 | Zero-allocation (`malloc`-free) single-header `nbrain_mena_pos.h` for retail POS terminals & ESP32 |
| [`nbrain-dicomweb-orthanc-hipaa`](https://github.com/NBrain-Studio/nbrain-dicomweb-orthanc-hipaa) | Cloud PACS `DICOMweb` HIPAA | `QIDO-RS`/`WADO-RS` PS3.18 JSON sanitizer, longitudinal date-shifter & AR/EN `RadLex`/`SNOMED`/`ICD-10` |
| [`nbrain-maghreb-einvoice`](https://github.com/NBrain-Studio/nbrain-maghreb-einvoice) | North Africa + RubyGems | Morocco DGI (`Article 145-IX` 15-digit `ICE`) & Tunisia TTN `El Fatoora` (`TEIF` Millime/FODEC/Timbre) |

### Wave 7 — UAE HealthTech HIE, MENA Banking Payment QR, Raycast & Kubernetes Helm
- **[nbrain-uae-hie-fhir](https://github.com/NBrain-Studio/nbrain-uae-hie-fhir)** — Open-source UAE `NABIDH` (Dubai DHA), `Malaffi` (Abu Dhabi DoH + `ADHICS v2`), and `Riayati` (MoHAP) HL7 v2.5.1 ↔ FHIR R4 validator, 15-digit Emirates ID (`784`) Luhn verifier, Mirth Connect 4.x XML generator & MCP server.
- **[nbrain-emvco-mena-qr](https://github.com/NBrain-Studio/nbrain-emvco-mena-qr)** — Exact-Decimal MENA EMVCo Merchant Payment QR parser, generator, CRC-16/CCITT-FALSE verifier & MCP server (`Egypt Meeza / InstaPay`, `Saudi mada`, `UAE Jaywan`).
- **[nbrain-raycast-extension](https://github.com/NBrain-Studio/nbrain-raycast-extension)** — Official Raycast Extension (Windows & macOS) for Saudi ZATCA TLV, MENA EMVCo Payment QRs, and UAE Emirates IDs.
- **[nbrain-helm-charts](https://github.com/NBrain-Studio/nbrain-helm-charts)** — CNCF Artifact Hub Kubernetes Helm charts for self-hosted sovereign MENA compliance & medical AI gateways.

## Wave 7 Accountant Toolkit (Tafqeet & Spreadsheets)
| Repository | Category | Purpose |
| :--- | :--- | :--- |
| [`nbrain-arabic-tafqeet`](https://github.com/NBrain-Studio/nbrain-arabic-tafqeet) | Python · JS · PHP | Grammatical Arabic & English amount-in-words for invoices and cheques across 10 Arab currencies (410 golden vectors) |
| [`nbrain-sheets-mena`](https://github.com/NBrain-Studio/nbrain-sheets-mena) | Google Sheets · Excel | `=NBRAIN_TAFQEET`, `=NBRAIN_ZATCA_QR`, `=NBRAIN_VAT`, `=NBRAIN_IBAN_VALID` custom functions + Excel LAMBDA |

# Awesome EU Digital Compliance 2026–2027 (EN / FR) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![CyberActCheck — EU CRA 2024/2847](https://img.shields.io/badge/EU_Cyber_Resilience_Act-818_Free_Sheets-4338ca)](https://cyberactcheck.jybzer.workers.dev)
[![FacturCheck — Factur-X Sept 2026](https://img.shields.io/badge/E--Invoicing_2026_&_GDPR-1%2C040_Free_Sheets-1d4ed8)](https://facturcheck.jybzer.workers.dev)
[![npm cyberactcheck](https://img.shields.io/npm/v/cyberactcheck?color=059669&label=npx%20cyberactcheck)](https://www.npmjs.com/package/cyberactcheck)
[![npm facturcheck](https://img.shields.io/npm/v/facturcheck?color=0f766e&label=npx%20facturcheck)](https://www.npmjs.com/package/facturcheck)

> Curated, zero-jargon bilingual (**English / Français**) engineering & SMB reference for mandatory European digital regulations taking effect in **2026 and 2027**:
> 1. **EU Cyber Resilience Act — Regulation `(EU) 2024/2847` & Implementing Regulation `(EU) 2025/2392`** (*24h ENISA reporting active since Sept 2026 · Mandatory CE marking Dec 2027*)
> 2. **Mandatory French & EU Electronic Invoicing (`Factur-X / EN 16931 / Plateformes Agréées DGFiP`)** (*Sept 2026 reception & e-invoicing rollout*)
> 3. **Sovereign EU & Swiss Cloud / Self-Hosting Alternatives** outside extraterritorial US CLOUD Act reach.

---

## 1. EU Cyber Resilience Act (`(EU) 2024/2847`) — Software, Apps & IoT

### Free Interactive Verifiers & CLI
* **[CyberActCheck — 2-Choice Executive CRA Diagnostic](https://cyberactcheck.jybzer.workers.dev/)** — Free, zero-cookie bilingual tool crossing **46 software/hardware categories × 18 economic roles** (`818` decision sheets) to check whether your product is **Exempt**, **Standard Self-Declaration CE**, **Annex III Class I**, or **Notified Body Class II / Critical**.
* **[Complete 46-Product CRA Annex III & IV Directory](https://cyberactcheck.jybzer.workers.dev/catalogue)** — Direct legal lookup for mobile apps, desktop software, pure browser SaaS, open-source libraries, routers, VPNs, cameras, firewalls, and microcontrollers.
* **`npx cyberactcheck` (Zero-Install Terminal Checker)** — Auto-detects your local `package.json`, `pubspec.yaml`, or `Cargo.toml` and prints your CRA legal class & 24h ENISA obligations:
  ```bash
  npx cyberactcheck
  npx cyberactcheck saas
  npx cyberactcheck router
  ```

### Key Official Texts & Deadlines
* **[EUR-Lex Regulation (EU) 2024/2847](https://eur-lex.europa.eu/eli/reg/2024/2847/oj)** — Official Journal text of the Cyber Resilience Act.
* **[Implementing Regulation (EU) 2025/2392](https://cyberactcheck.jybzer.workers.dev/guides/annexe-iii-classe-1-classe-2-organisme-notifie-cra)** — Technical descriptions of Important Class I & Class II products.
* **11 September 2026 (`Article 14`)**: Mandatory **24-hour early warning** to **ENISA** + national CSIRT (ANSSI in France, BSI in Germany) for any actively exploited vulnerability → [Practical 24h ENISA Guide (FR/EN)](https://cyberactcheck.jybzer.workers.dev/guides/alerte-24h-enisa-septembre-2026-mode-emploi).
* **11 December 2027**: Full **CE Cyber Marking**, **Annex VI EU Declaration of Conformity**, **Annex VII Technical File**, and **CycloneDX / SPDX SBOM** → [Turnkey SMB Annex VI/VII & ENISA Templates](https://cyberactcheck.jybzer.workers.dev/kit-cra).

### Important CRA Exemptions (Avoid Unnecessary Consulting Costs!)
* **[Pure Browser Cloud SaaS (Recital 12)](https://cyberactcheck.jybzer.workers.dev/produit/saas-cloud-pur-navigateur)** — Remote web applications running strictly in a browser with no standalone client binary installed on user devices are **outside CRA CE scope** (covered instead by GDPR / NIS2) → [SaaS vs Installed App Boundary Guide](https://cyberactcheck.jybzer.workers.dev/guides/site-web-saas-open-source-exemptions-cra).
* **[Non-Commercial Open-Source Software (Recital 18 & Art. 24)](https://cyberactcheck.jybzer.workers.dev/produit/librairie-open-source-benevole)** — Libraries and tools developed outside commercial monetization are **exempt** from CE marking.

---

## 2. Mandatory E-Invoicing 2026 (`Factur-X / PDP`) & GDPR SaaS Sovereignty

### Free Simulators, Official Directories & CLI
* **[FacturCheck — 2026 E-Invoicing & Sovereign EU SaaS Comparator](https://facturcheck.jybzer.workers.dev/)** — Free decision observatory comparing **216+ DGFiP-registered Approved Platforms (`Plateformes Agréées / PDP`)**, net invoice volume pricing, and GDPR / US CLOUD Act exposure across **1,040 dedicated sheets**.
* **`npx facturcheck` (Zero-Install Terminal Checker)** — Check Sept 2026 / Sept 2027 obligations by company tier, inspect DGFiP PDPs, and list Sovereign EU Cloud swaps:
  ```bash
  npx facturcheck
  npx facturcheck pennylane
  npx facturcheck --pdp
  npx facturcheck --eu
  ```
* **[`eu-einvoice-reader`](https://github.com/docfaro-com/eu-einvoice-reader)** — MIT TypeScript library and CLI for local inspection of XRechnung, ZUGFeRD / Factur-X, Peppol BIS / UBL 2.1, FatturaPA, Facturae and KSeF FA(3) files; its EN 16931 / XRechnung pre-checks return rule IDs, fix hints and CI exit codes without uploading invoice files. It does not run the official XSD or Schematron and does not verify signatures.
* **[Official Registered PDP / PA Platforms Directory](https://facturcheck.jybzer.workers.dev/pdp)** — Compare Pennylane, Indy, Tiime, Qonto, Shine, Sellsy, Abby, and Freebe by business status (micro-entrepreneur, SASU/EURL, retail, accounting firm).
* **[Sovereign European Replacements for US SaaS](https://facturcheck.jybzer.workers.dev/outil-eu/infomaniak-ksuite)** — Side-by-side GDPR & jurisdiction audits replacing Google Workspace, Microsoft 365, Notion, Dropbox, Slack, and DocuSign with European & Swiss leaders (**Infomaniak kSuite**, Proton, Mistral, Brevo, Yousign).

---

## 3. Sovereign Self-Hosting & 100% Offline Private AI

When strict data residency, trade-secret confidentiality, or zero recurring SaaS cost is required:

* **[Can-I-Self-Host? — Quiet Home/Office Server & Exit-Cloud ROI Calculator](https://can-i-self-host.jybzer.workers.dev/)** — Verify exact RAM, 24/7 watt cost, and 3-year savings for hosting Nextcloud, Immich, Vaultwarden, Paperless-ngx, and Stirling-PDF on a silent Mini-PC or NAS (`npx can-i-self-host`).
* **[Can I Run This LLM? — Local Offline AI Hardware Compatibility](https://can-i-run-llm.jybzer.workers.dev/)** — Check exact VRAM / Apple Silicon unified memory and tokens/sec across 60+ open-weights LLMs (`Llama`, `Qwen`, `Mistral`, `DeepSeek`, `Gemma`) running 100% offline with zero data leakage (`npx can-i-run-this-llm`).
* **[Can I ? Central Hardware Compatibility Hub](https://can-i.jybzer.workers.dev/)** — Instant search across 2,650+ verified hardware & software benchmarks (`npx can-i-tools`).

---

## Embed Free Compliance Badges on Your Docs or Blog

* **[Free CyberActCheck HTML Badge (0 JS, 0 Cookie)](https://cyberactcheck.jybzer.workers.dev/embed)**
* **[Free FacturCheck 2026 HTML Badge (0 JS, 0 Cookie)](https://facturcheck.jybzer.workers.dev/embed)**

## Contributing & License

Pull requests adding official national CSIRT portals, EN 16931 / Factur-X open-source validators, or CycloneDX/SPDX SBOM automation tools are welcome. Released under the **MIT License**.

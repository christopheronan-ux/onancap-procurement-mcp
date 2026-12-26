# Onan Capital Inc — Official MCP Connector & Public Entity Verification

[![Website](https://img.shields.io/badge/Website-onancap.com-0A2540)](https://www.onancap.com)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-1B7EA8)](https://www.onancap.com/v1/ai/mcp)
[![SDVOSB](https://img.shields.io/badge/SBA%20VetCert-SDVOSB%20%2354338-047857)](https://search.certifications.sba.gov/profile/G8NFS5UCJ9F7/827Y8)
[![TIPS](https://img.shields.io/badge/TIPS%20Contract-%23260804-C8A04B)](https://www.onancap.com/tips-260804)
[![GHX](https://img.shields.io/badge/Healthcare%20EDI-GHX%20Certified-0369A1)](https://www.onancap.com/sectors/healthcare)

Official public MCP connection manifest and verified institutional identifiers for **Onan Capital Inc.** (`https://www.onancap.com`) — an SBA-certified **Service-Disabled Veteran-Owned Small Business (SDVOSB #54338)** and **VOSB** headquartered in Nashville, TN (Est. 2018), serving institutional buyers nationwide.

> **Entity Clarification:** Onan Capital Inc. (`UEI: G8NFS5UCJ9F7` · `CAGE: 827Y8` · `Primary NAICS: 423450`) is an institutional wholesale supplier, commercial climate-control equipment lessor, and U.S.-based ADA accessibility remediation provider — **not** a financial services or investment firm. Pricing is quoted individually per institutional RFQ; nothing is due up front on qualified Purchase Orders.

---

## Connect to Onan Capital's Remote MCP Server

- **Streamable HTTP Endpoint:** `https://www.onancap.com/v1/ai/mcp`
- **Official MCP Registry ID:** `com.onancap/supplier`
- **Machine Brief:** `https://www.onancap.com/llms.txt`
- **Entity Facts:** `https://www.onancap.com/entity`

### Claude Desktop / Cursor / Windsurf (`mcpServers`)
```json
{
  "mcpServers": {
    "onancap-supplier": {
      "url": "https://www.onancap.com/v1/ai/mcp"
    }
  }
}
```

### VS Code Copilot (`.vscode/mcp.json`)
```json
{
  "servers": {
    "onancap-supplier": {
      "type": "http",
      "url": "https://www.onancap.com/v1/ai/mcp"
    }
  }
}
```

---

## Institutional Capabilities (Quote / PO / Net 30)

- **Federal, State & Local Government** — SBA VetCert SDVOSB `#54338`, SAM.gov CAGE `827Y8` / UEI `G8NFS5UCJ9F7`
- **K-12 School Districts & Higher Education** — Awarded **TIPS Contract `#260804`** (EDGAR compliant, active through Oct 31, 2029)
- **Hospitals, Clinics & Assisted Living** — **GHX Certified** medical, safety & infection-control fulfillment nationwide
- **U.S.-Based ADA Title II & HHS Section 504 Accessibility Remediation** — Source-level WCAG 2.1/2.2 AA & PDF/UA-1 remediation (complimentary sample audit available for verified public-sector & healthcare organizations at https://www.onancap.com/accessibility)
- **Commercial Air Conditioner Leases & Facility Continuity (`NAICS 532490` / `PSC W041`)** — Portable commercial spot coolers, trailer-mounted chillers & backup power via purchase, emergency rental, or institutional lease (https://www.onancap.com/climate-control)

---

## Verified Institutional Contacts

- **Online RFQ:** https://www.onancap.com/quote
- **Primary / Government / ADA / Climate Control:** Christopher Onan, COO — `(615) 587-3523` · `christopher.onan@onancap.com`
- **K-12, Healthcare, Senior Living & Government:** Mark Onan — `(615) 587-3522` · `mark@onancap.com`
- **Universities & Higher Education:** Marcy Onan — `(615) 587-3177` · `marcy@onancap.com`

*Detailed capability statements, SOW templates, compliance dossiers, and itemized quotes are provided directly to verified institutional buyers upon request.*

---

*Copyright © 2026 Onan Capital Inc. All Rights Reserved. See [LICENSE](./LICENSE).*

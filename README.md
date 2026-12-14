# platform_msn_business_v5_2_3_rev37_national_international_standards
# Platform MSN Business V5.2.3 (Rev37)

**MAHASEREY NETWORK (MSN) CO., LTD. (ក្រុមហ៊ុន មហាសិរីណេតវើក (អឹមអេសអិន) ឯ.ក)**  
*National & International Standards • ISO 9001 & ISO/IEC 27001*

A single-file web application built with HTML, Tailwind CSS, and vanilla JavaScript for **Mahaserey Network (MSN) Co., Ltd.**, supporting multi-language UI switching, live share valuation and anti-dilution parity modeling, governance pledges, and a 5-tier organizational structure.

## Key Features

- **Multi-Language Interface (`km`, `en`, `ko`, `zh`)**: Switch between Khmer (`ខ្មែរ`), English (`EN`), Korean (`한국어`), and Chinese (`中文`).
- **Live Share Valuation & 65% Intellectual Capital Parity Engine**:
  - Models **2,000,000 total shares** (starting at **$20.00/share** / **$40,000,000.00** total valuation).
  - Tracks **65% Founder Intellectual Capital** (`1,300,000` shares) alongside cash investments and economic activity adjustments, including a preset simulation for a **$50,000,000** investment by **KIM CHANG GILL** and custom investment entries.
- **Official Shareable Invite & Social Post Modal**:
  - Generate direct registration links with referrer selection, copy links or promotional posts, and launch share intents for **Telegram**, **WhatsApp**, **Messenger**, and **Facebook**.
- **Governance Charter & Pledge Tracker**:
  - Covers vision/mission, management policy, corporate articles/share capital, and internal rules/automated warning policies, with a **បាទ (Yes - Male) / ចា៎ស (Yes - Female)** pledge form.
- **5-Tier Organizational Structure & Printable View**:
  - Displays Tier 1 (Founders, Honorary Board, Shareholders) through Tier 5 (District/Commune/Village committees), including print/PDF styling (`@media print`).
- **7-Tab Module Navigation**:
  - Navigation tabs for:
    1. Governance & Official Org Chart
    2. 5-Segment Participation & 4 Stakeholders
    3. MSN Marketplace
    4. KPIs & Promotion Evaluation
    5. Registration & MSN-Coins System (`+100` / `+10` Coins)
    6. Board of Directors & Automated Warnings
    7. SOP & Job Descriptions (20 Roles, 4 Languages)

## Project Structure

```text
.
├── index.html   # Self-contained application markup, styles, and client-side logic
└── README.md    # Project documentation
```

---

## Getting Started

Because the application is contained in a single HTML file and loads Tailwind CSS and Google Fonts via CDN, no build step is required:

1. Clone or download the repository:
   ```bash
   git clone <your-repository-url>.git
   cd <your-repository-folder>
   ```
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari), or serve it with a local static server:
   ```bash
   npx serve .
   # or
   python3 -m http.server 8080
   ```
## Official Contact Information

- **Official MSN Hotline:** `0883 683 999` / `0883 689 689`
- **General Director Hotline:** `096 352 6656`
- **Headquarters:** Phnom Penh, Kingdom of Cambodia

## Notes & Implementation Status

- This repository currently includes the client-side HTML/CSS shell (`index.html`) with interactive UI controls, modals, and print styles. Supporting JavaScript handlers (such as `setGlobalLanguage`, `switchTab`, `simulateKimChangGillInvestment`, `submitGovernancePledge`, and invite link generation) and interactive content for Tabs 2–7 can be wired directly into `index.html` or extracted into modular scripts as the codebase evolves.
- Ensure real backend APIs, authentication, and database persistence are added before deploying any live financial, coin balance, or registration workflows to production.

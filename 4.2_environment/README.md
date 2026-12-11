
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

- **One data‑centre operator** (Azure/Microsoft)
- **One digital platform** (generative‑AI service ChatGPT).
---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
a) creating “heat islands,” warming the land around them by up to 16 degrees Fahrenheit, and making life hotter for more than 340 million people. - Relocate more deep in the ocean to not disturb people around
b)  Digital platforms consume significant energy through data centers and devices, generate electronic waste, and influence consumption patterns, contributing to long-term environmental strain on resources and climate. - Organize utilization with another way to not destroying a planet 

---

## 2) Case A — Data‑centre operator: <Azure/Microsoft>
![Project Screenshot](https://fiverr-res.cloudinary.com/images/t_main1,q_auto,f_auto,q_auto,f_auto/gigs/243575921/original/96d7a9deb81db8ff46c1ff39b4fb60b073b3ebf3/support-microsoft-azure-cloud.jpg)

### 2.1 What they report (energy, carbon by scope, water)
Scope 1, 2, and 3 Emissions: Microsoft has committed to disclosing its greenhouse gas emissions in accordance with the GHG Protocol, including direct (Scope 1), indirect (Scope 2), and value chain emissions (Scope 3).
https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2025-Microsoft-Environmental-Data-Fact-Sheet-PDF.pdf

Water Management Initiatives: Microsoft has developed Water Copilot, an AI-powered tool that helps water managers in Johannesburg and across the Limpopo River Basin make informed decisions regarding water use and management.
https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2024-Environmental-Sustainability-Report-Data-Fact.pdf

Renewable Energy Procurement: Microsoft has achieved a milestone by matching 100% of its annual global electricity consumption with renewable energy by 2025, contracting 40 gigawatts of new renewable energy supply across 26 countries.
https://www.microsoft.com/en-us/corporate-responsibility/topics/sustainability/report/


### 2.2 LB vs MB in practice (2–4 sentences)

![Project Screenshot](https://images.weserv.nl/?url=emissionsintelligence.com/wp-content/uploads/2024/12/location-based-vs-market-based-emissions-image.png)

Location-based (LB) vs Market-based (MB) electricity emissions
The key difference is what the emissions calculation represents:

Location-based (LB): Measures the average emissions intensity of the electricity grid in the physical region where electricity is consumed.

Market-based (MB): Measures emissions based on the electricity purchasing arrangements and contractual instruments used by the organisation (e.g. renewable electricity tariffs, Power Purchase Agreements (PPAs), and Energy Attribute Certificates).

Cloud carbon management tools, such as AWS Customer Carbon Footprint Tool (CCFT), can complement this approach by providing visibility into cloud-related emissions, but physical grid decarbonisation and engineering optimisation should still be assessed using location-based, region- and time-specific electricity emissions factors
https://aws.amazon.com/about-aws/whats-new/2026/03/aws-launches-sustainability-console

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Microsoft Azure's data centre strategy needs to balance three interconnected factors: where computing capacity is located, the carbon intensity of the electricity supplying it, and the water and energy required to cool it.
Latency and proximity: Locating Azure infrastructure close to customers reduces network distance and can improve response times. This is particularly important for real-time applications, financial services, industrial systems and AI inference.
Electricity carbon intensity: Different Azure regions operate on different electricity grids. Regions with greater renewable and low-carbon generation can have lower location-based emissions.
Grid capacity and reliability: Access to sufficient electricity, transmission infrastructure and reliable connections is essential for large-scale AI and cloud infrastructure.
Workload flexibility: Training, batch processing and other non-time-critical workloads can potentially be scheduled or located in regions with lower-carbon electricity.

https://committees.parliament.uk/writtenevidence/164856/html/
https://datacenters.microsoft.com/sustainability/efficiency/
![Project Screenshot](https://tse3.mm.bing.net/th/id/OIP.Kkl0ESE8Exc1L2zYLhd6swHaGQ?r=0&rs=1&pid=ImgDetMain&o=7&rm=3)
---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.

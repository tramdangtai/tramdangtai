# TRAM DANG TAI

**🇬🇧 English** | [🇻🇳 Đọc bản tiếng Việt](README.vi.md)

**Analytics Engineer / Data Operations** in retail and FMCG. I build the data systems that reports sit on, not just the reports.

👤 **Profile and contact: [tramdangtai.damhoanhien.workers.dev](https://tramdangtai.damhoanhien.workers.dev/?lang=en)** (experience, skills, certificates)

📊 **Live portfolio: [tramdangtai.github.io/data-analyst-portfolio](https://tramdangtai.github.io/data-analyst-portfolio/)** (19 projects, full descriptions)

Most of my work starts the same way: a team is doing something by hand, by memory, or by asking one person who happens to know. I find where the data actually flows, put it somewhere it can be reused, and make the thing run on a schedule instead of on a request.

I look at how the data flows, not at how the process is drawn.

---

## Selected work

Every number below comes from a system I built and operated myself. Where a result was not measured, it says so.

| Project | Problem it solved | Measured result |
| --- | --- | --- |
| [lightweight-data-platform-sharepoint](https://github.com/tramdangtai/lightweight-data-platform-sharepoint) | A 6-store retail chain with no data warehouse. Team data lived in personal OneDrive, tied to local paths. | Four-layer platform (raw, curated, aggregated, reference) on SharePoint. Report refresh **over 45 min to under 5 min**. Nobody asked for it. |
| [local-replenishment-system](https://github.com/tramdangtai/local-replenishment-system) | Merchandise only learned a store was out of stock when the store called. POs were raised below vendor MOQ and MOA. | Daily replenishment system for **6 stores and 40+ vendors**. Ran **14 months**, survived **3 different Buyers**, refresh over 30 min to under 5 min. |
| [stock-value-automation](https://github.com/tramdangtai/stock-value-automation) | The company had no stock value report at all. Cost, inventory, item type, category and vendor sat in separate files. | Built the company's **first** Stock Value report. After tuning: **40 MB to under 16 MB**, load **over 15 min to under 2 min**. Still in the daily 9:15 refresh list 15 months later. |
| [barcode-inventory-audit-app](https://github.com/tramdangtai/barcode-inventory-audit-app) | Barcodes in Business Central did not match what was physically on the shelf, and had not been audited in over 2 years. | No-code scanning app. Audited **44,573 SKUs across 5 stores**, corrected around **200 barcodes**. Approved company-wide by the board off a single demo. |
| [sales-report-optimization](https://github.com/tramdangtai/sales-report-optimization) | Sales reporting was copy-paste plus basic formulas over hundreds of thousands of rows. | Rebuilt as a parameterised Power Query pipeline. File size **over 150 MB to under 26 MB (-83%)**. Still running 20 months later. |
| [import-data-repository](https://github.com/tramdangtai/import-data-repository) | Customs data (HS code, tax, material, CBM, MSDS) was stored nowhere. Every shipment, even for a repeat SKU, was researched from scratch. | First centralised import repository. Turnaround for a previously imported SKU went from **hours to minutes**. |
| [internal-web-data-automation](https://github.com/tramdangtai/internal-web-data-automation) | ~1,000 SKUs had to be opened one at a time on a third-party web system that regularly went down. | Python and Selenium collector, batched with per-SKU writes. Manual equivalent was **50 to 83 hours**. |
| [3pl-inventory-optimization](https://github.com/tramdangtai/3pl-inventory-optimization) | No central view of what was sitting in the 3PL warehouse, or which store needed it. | Weekly report over **14,441 imported SKUs** for 6 stores, with a stock status and 4 named actions per SKU. Cost saving was never measured. |

More: [local-data-repository](https://github.com/tramdangtai/local-data-repository) (got vendor status and commission out of one person's memory), [collaborative-import-workflow](https://github.com/tramdangtai/collaborative-import-workflow) (~3x throughput on shared import data), [international-purchasing-report](https://github.com/tramdangtai/international-purchasing-report), [data-entry-automation](https://github.com/tramdangtai/data-entry-automation) (SKU template filling, over 20 min to under 2 min, used across 2,900+ new SKUs), [onedrive-to-sharepoint-migration](https://github.com/tramdangtai/onedrive-to-sharepoint-migration).

---

## Case studies and technique

| Repo | What is in it |
| --- | --- |
| [data-analyst-portfolio](https://tramdangtai.github.io/data-analyst-portfolio/) | The full portfolio site. 19 projects with complete descriptions and writing. Static, JSON-driven, no backend. |
| [real-world-data-problems](https://github.com/tramdangtai/real-world-data-problems) | Excel and Power Query problems taken from real work, written as Overview / Problem / Constraints / Thinking / Solution / Optimization. Includes correctness vs performance tradeoffs, dynamic file filtering, and latest-value-by-group. |
| [planogram-demo](https://github.com/tramdangtai/planogram-demo) | Supermarket shelf layouts stored as data, rebuilt as a public demo with made-up data. Live at [planogram-demo](https://planogram-demo.damhoanhien.workers.dev/?lang=en). The original three-role app covered a 300+ store, 20 retailer footprint. Honest status: it had not gone into production when I left; one Trade Marketing user picked it up on their own 12 days later. |
| [powerbi_projects](https://github.com/tramdangtai/powerbi_projects) | Power BI dashboards: customer churn analysis, failed order analysis. |
| [webscraping_projects](https://github.com/tramdangtai/webscraping_projects) | Python scrapers for Vietnamese financial statement and e-document sources. |

---

## Tools

**Data:** Power Query (M), Power Pivot, DAX, Power BI, SQL, SharePoint Lists, Dynamics 365 Business Central
**Automation:** VBA, Python (pandas, Selenium), AppSheet
**Modelling:** star schema, grain design, slowly changing reference data, ETL layering

---

## About the archived repos

Repositories marked `Public archive` on this profile are tutorial and course work from 2024, when I was learning web development. I keep them public because they are part of how I got here, but they are not examples of my professional work. Everything in the tables above is.

---

📫 tramdangtai.work@gmail.com

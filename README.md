# Amazon FBA vs Shopify DTC Unit Economics Calculator — UnitLens

**What does one unit really earn — on Amazon or on your own store?** A free 2027 unit-economics calculator for US Amazon FBA and Shopify DTC sellers: net profit per unit, net margin, ROI on landed cost, break-even ACoS, break-even ROAS and maximum CAC — live as you type.

**▶ Live tool: https://94cube-sys.github.io/fba-unit-economics-calculator/**

A free, single-file, zero-dependency web tool. No signup, no cookies, no tracking, no server — it runs entirely in your browser and works offline.

## What it does

Enter one SKU and the tool calculates both channels side by side:

| Metric | Formula |
|---|---|
| **Net revenue per unit** | list price × (1 − average discount %) |
| **Duty / tariff** | FOB × tariff % (duty is assessed on the FOB customs value) |
| **Landed cost** | FOB + freight, brokerage & prep + duty |
| **Return loss (Amazon)** | return rate × price × (1 − restock recovery %) |
| **Return loss (Shopify DTC)** | return rate × (price × (1 − restock recovery %) + shipping per order) |
| **Amazon referral fee** | max($0.30, list price × referral fee %) |
| **FBA fulfillment fee** | 2027 rate-card fee × (1 + fuel & logistics surcharge %) |
| **Amazon CM1** | net revenue − landed cost − referral fee − FBA fee − storage − return loss |
| **Amazon ad spend** | net revenue × ACoS % |
| **Amazon break-even ACoS** | CM1 ÷ net revenue |
| **Amazon break-even ROAS** | net revenue ÷ CM1 (= 1 ÷ break-even ACoS) |
| **Shopify payment processing** | net revenue × payment % + fixed fee per order |
| **Shopify DTC contribution before CAC** | net revenue − landed cost − return loss − payment − shipping − pick & pack |
| **Shopify DTC break-even ROAS** | net revenue ÷ contribution before CAC |
| **Max CAC (DTC break-even CAC)** | contribution before CAC |
| **Allocated fixed cost per unit** | monthly fixed costs ÷ monthly units sold |
| **Net profit per unit** | CM1 (or DTC contribution) − ad spend / CAC − allocated fixed cost |
| **Net margin** | net profit per unit ÷ net revenue |
| **ROI on landed cost** | net profit per unit ÷ landed cost |
| **Monthly profit** | net profit per unit × monthly units sold |

## Inputs

- **Product & landed cost** — list price, average discount %, FOB factory cost, freight / brokerage / prep per unit, tariff % on FOB, return rate %, restock recovery %
- **Amazon FBA** — referral fee %, FBA fulfillment fee (2027 rate card, pre-surcharge), fuel & logistics surcharge % (default 3.5%), storage per unit per month, ACoS % of net revenue
- **Shopify DTC** — payment processing % (2.9%), payment fixed fee ($0.30), shipping per order, pick & pack per order, CAC per order
- **Fixed costs & volume** — monthly fixed costs, monthly units sold (all SKUs)

## Sample default (fictional private-label coffee set, imported from China)

List price $42.99 · 8% discount · FOB $6.20 · freight & prep $2.40 · tariff 40.9% (3.4% MFN + 25% Section 301 + 12.5% forced-labor) · return rate 4.5% · restock 60% · referral 15% · FBA fee $7.24 (× 1.035 = $7.49) · storage $0.30 · ACoS 13% · payment 2.9% + $0.30 · shipping $6.50 · pick & pack $1.20 · CAC $22 · fixed $9,000/mo over 1,890 units ($4.76/unit)

- **Amazon FBA**: net revenue $39.55 · landed $11.14 (duty $2.54) · referral $6.45 · FBA $7.49 · storage $0.30 · returns $0.77 · **CM1 $13.40** · ads $5.14 · **CM2 $8.26** · fixed $4.76 → **net profit $3.49/unit (8.8% margin, ROI 31.4%)** · break-even ACoS 33.9% · break-even ROAS 2.95x · $6,603/month
- **Shopify DTC**: return loss $1.07 · payment $1.45 · shipping $6.50 · pick & pack $1.20 → **contribution before CAC $18.20** · CAC $22.00 · **CM2 −$3.80** · fixed $4.76 → **net profit −$8.56/unit (−21.6% margin)** · max CAC $18.20 · break-even ROAS 2.17x · −$16,179/month

2027 rules referenced: US FBA rate card effective Jan 15, 2027 (non-peak, standard size, non-apparel) with the 3.5% fuel & logistics surcharge; unified monthly storage from Feb 1, 2027 ($0.78 / $2.78 / $6.68 / $7.68 / $8.68 per cu ft by age, plus Oct–Dec $1.62); Shopify Payments Basic 2.9% + $0.30 and Basic plan $39/mo ($29 yearly); December 2026 China tariff stack (MFN duty + Section 301 + 12.5% forced-labor duty since Jul 24, 2026; the proposed 20% excess-capacity tariff is not included; IEEPA tariffs ended Feb 24, 2026).

## Features

- Instant recalculation on every keystroke, with an Amazon FBA vs Shopify DTC verdict banner and an "Ad check" that compares current ACoS / CAC against their break-even ceilings
- KPI cards, per-channel ledgers, "where the net revenue goes" bars, and a head-to-head comparison table
- Shareable link (`#s=…`) — your inputs are encoded in the URL, nothing is sent to a server
- Light / dark theme, responsive down to 390 px, print-friendly
- SEO: canonical, Open Graph / Twitter cards, WebApplication + FAQPage JSON-LD (12 questions), `sitemap.xml`, `robots.txt`, Google Search Console verification meta tag

## Files

- `index.html` — the whole tool (single file, no external requests)
- `preview.png` — 1440×1000 screenshot used as the Open Graph image
- `robots.txt`, `sitemap.xml`, `.nojekyll`

## Pro workbook

The paid companion — **2027 Amazon FBA & Shopify Unit Economics, Tariff & Inventory Cash Flow Model (Excel + Google Sheets)** — is $29 on Gumroad; launch code `FBA2027` takes 25% off ($21.75): https://cube941.gumroad.com/l/2027-amazon-fba-shopify-unit-economics-model/FBA2027

It adds 8 SKUs side by side, the full 2027 FBA fee card (20 weight bands × 3 price bands), 31 referral-fee categories, the tariff stack by origin, age-based storage, reorder points & PO cash, a 24-month cash forecast and a 9×9 price × landed-cost sensitivity matrix.

## Disclaimer

Estimates only — not tax, accounting, legal or financial advice. Confirm HTS classification with a licensed customs broker and your own numbers with a qualified professional.

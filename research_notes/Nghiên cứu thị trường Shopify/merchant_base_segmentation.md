# Shopify Merchant Base Segmentation (as of December 2026)

Research date: 2026-12-13. All figures carry a date and a source URL.

**How to read the two families of numbers used throughout**

- **Official Shopify disclosures** (10-K, press releases, earnings calls, shopify.com pages): Shopify counts *merchants* (paying businesses; one merchant may run several stores/domains) and no longer publishes an exact merchant count, only "millions". Money metrics are GMV (value of orders, net of refunds, incl. shipping/duties/taxes), MRR, GPV.
- **Third-party crawler estimates** (Store Leads, BuiltWith, Demandsage, Koala): count *live storefront domains* detected as running Shopify by crawling the web. One merchant with 5 country stores = 5 "stores"; password-protected/dev stores and stores with no sales may or may not be counted; country = inferred from address/TLD/currency signals; category = machine classification; Plus = detected from storefront signals. These are not comparable 1:1 with Shopify's merchant count.
- Store Leads is the main crawler source used here because its public report pages were directly fetched (page stamped "Updated Dec 4 2026"). BuiltWith's page could not be fetched (bot check).

---

## 1. Number of live Shopify stores vs merchants Shopify cites; growth 2022–2026; new stores vs closures

### Takeaway
Store Leads counts about 3.44M live Shopify store domains (Dec 4, 2026), roughly 2.1x its Q1 2022 count, while Shopify officially says only "millions of merchants in more than 175 countries" (no exact number). Shopify says 1.2M stores made a first sale in 2025, yet the crawled live-store count grew by only a few hundred thousand per year, which implies very large gross turnover underneath a modest net gain.

### Cited Findings
**Third-party (crawler) counts**
- 3,438,154 live Shopify stores worldwide, page updated Dec 4, 2026 (Store Leads; live domains detected as Shopify) — [Store Leads](https://storeleads.app/reports/shopify)
- Store Leads quarterly active-store history ("based on actual historical store counts"): 2019 Q1 753,977; 2020 Q1 1,062,232; 2021 Q1 1,484,871; 2022 Q1 1,646,398; 2023 Q1 2,092,927; 2024 Q1 2,376,721; 2025 Q1 2,527,881; 2025 Q4 2,859,828; 2026 Q1 2,804,211; 2026 Q2 2,867,778; 2026 Q3 3,108,808; 2026 Q4 (to date) 3,438,156 — [Store Leads](https://storeleads.app/reports/shopify)
- Store Leads states growth of 10.6% quarter-over-quarter and 15% year-over-year for 2026 Q3. Note: its own table implies about 8.4% QoQ (3,108,808 vs 2,867,778), so the page is internally inconsistent — [Store Leads](https://storeleads.app/reports/shopify)
- Platform switching, last 90 days to about Dec 4, 2026: 37,984 merchants switched TO Shopify (WooCommerce 9,786; Threadless 9,385; Wix 4,558; Squarespace 3,607; Custom Cart 3,381; Square Online 675; GoDaddy 583; PrestaShop 572; Magento 563; Tiendanube 329) and 20,965 LEFT Shopify (Custom Cart 10,406; WooCommerce 5,458; Wix 483; Impultienda 402; Square Online 370; Squarespace 351; Tiendanube 299; SHOPLINE 256; Shoplazza 240; Odoo 237). This measures platform migration only, not brand-new stores or outright closures — [Store Leads](https://storeleads.app/reports/shopify)
- Earlier 2026 Store Leads snapshot cited by a secondary blog: 2,829,730 stores (Feb 13, 2026) — [LinkMyBooks](https://linkmybooks.com/blog/how-many-sellers-are-on-shopify)
- A different article claims a "Storeleads panel, May 2026 snapshot" of 3,593,277 active Shopify stores, which conflicts with Store Leads' own 2026 Q2 figure of 2,867,778 — [Eightx](https://eightx.co/blog/average-ecommerce-shopify-app-spend-by-revenue-band-2026); contradicted by [Store Leads](https://storeleads.app/reports/shopify)
- Store Leads says creation dates are only estimated "with a heuristic that uses historical DNS data", so it does not publish a reliable new-stores-per-quarter series — [Store Leads](https://storeleads.app/reports/shopify)

**Official Shopify**
- "millions of merchants from more than 175 countries using our platform" (FY2025 Form 10-K, as of Dec 31, 2025). No exact merchant count is disclosed — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)
- "Millions of businesses in 175+ countries use Shopify" (Q3 2026 press release, Nov 3, 2026) — [Shopify Q3 2026 release](https://www.shopify.com/news/shopify-q3-2026-financial-results)
- "1.2 million stores made their first sale on Shopify in 2025—that's one every 26 seconds"; "Since 2018, the number of first-time sellers on Shopify has increased 7x"; "Half of new sellers reach their first sale within about three weeks"; "43% more stores make their first sale within a single day of signing up, compared to 2022" — [Shopify entrepreneurship page](https://www.shopify.com/entrepreneur)
- 25,500+ entrepreneurs made their very first sale during BFCM weekend 2026 (published Dec 1, 2026) — [Shopify BFCM 2026](https://shopify.com/news/bfcm-data-2026)
- GMV (scale of the base): 2023 $235.9B; 2024 $292.3B; 2025 $378.4B (+29%) — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)
- 2026 quarterly GMV: Q1 $100.74B (vs $74.75B a year earlier) — [Yahoo Finance](https://finance.yahoo.com/markets/stocks/articles/shopify-q1-revenue-rises-34-093101628.html); Q3 $119.15B, +29.5% (vs $92.01B), revenue $3.74B +32% (article dated Nov 4, 2026) — [Digital Commerce 360](https://www.digitalcommerce360.com/article/shopify-revenue-gmv/)
- MRR $205M at Dec 31, 2025 vs $178M a year earlier — [Shopify Q4 2025 release](https://www.shopify.com/news/shopify-q4-2025-financial-results)

### Inferences
- Net growth on the Store Leads series, Q1 2022 to Dec 4, 2026: 1,646,398 to 3,438,154, about +109% (2.09x). Year-on-year at Q1: 2022→2023 +27%; 2023→2024 +14%; 2024→2025 +6%; 2025→2026 +11% (own arithmetic from Store Leads table).
- Net quarterly change in live stores (own arithmetic): 2025 Q4→2026 Q1 −55,617; Q1→Q2 +63,567; Q2→Q3 +241,030; Q3→Q4-to-date +329,348. The count therefore falls in some quarters (post-holiday) and the +570k jump in H2 2026 is far above the 2023–2025 trend; it may reflect real acceleration, seasonality, or a change in Store Leads' detection coverage. Treat H2 2026 growth with caution.
- Gap between "stores created" and "stores active": Shopify says 1.2M stores made a first sale in 2025, while Store Leads' live count rose only about 276k between 2025 Q1 and 2026 Q1 (2,527,881 → 2,804,211). If both are roughly right, on the order of 0.9M stores dropped out of the live set over a comparable 12 months, i.e. gross annual attrition equivalent to roughly a third of the live base. This is a rough inference across mismatched definitions (Shopify "stores with a first sale" vs crawled live domains).
- Platform-switch flow (about 422/day in, 233/day out over the last 90 days; own arithmetic) is small relative to total turnover, so most churn is new-store creation and outright shutdown rather than migration.
- For segment sizing, use the Store Leads count as "addressable storefronts" and remember that the number of paying merchant businesses is lower (multi-store merchants) and the number of commercially active ones much lower again (see sections 4 and 5).

### Gaps
- Exact official merchant count: not disclosed by Shopify since it moved to "millions" (not found for 2025/2026).
- New stores created per quarter and stores closed per quarter: no reliable primary series found. Store Leads does not publish it publicly; only net change and 90-day platform switching are available.
- Unverified claims circulating in compiled-statistics blogs (seen only in search snippets, not traced to a primary source): "7,246,165 Shopify stores created since launch" and "nearly 12 million all-time including about 5.09M inactive"; "about 5.6M live stores" (different method, counts myshopify subdomains). Do not rely on these without checking.
- BuiltWith totals (live vs historical sites) could not be fetched ([BuiltWith](https://trends.builtwith.com/shop/Shopify) returns a bot check).

---

## 2. Geographic distribution, incl. Southeast Asia / Vietnam

### Takeaway
The US is about 40–44% of the merchant base on both crawler and official measures and over half of the economic activity; English-speaking markets plus Western Europe dominate. The six main Southeast Asian markets together hold only about 53.6k live stores (about 1.6% of the global total), with Vietnam at about 6.9k stores that are overwhelmingly on .com domains; Shopify Payments is available in Singapore only among the six, although the admin is available in Vietnamese, Thai, Indonesian and Malay.

### Cited Findings
**Official Shopify**
- Merchant geographic distribution as of Dec 31, 2025: "44% in the United States, 31% in Europe, the Middle East and Africa, 16% in Asia Pacific, Australia and China, 5% in Canada and 5% in Latin America" — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)
- Economic activity supported by Shopify merchants, year ending June 30, 2026 (US$ billions; an economic-impact measure, not GMV): USA 687.6; UK 94.3; Australia 69.9; Germany 49.3; Canada 42.7; France 24.6; Japan 20.7; Spain 13.1; Italy 12.9; rest of world 221.1 — [Shopify entrepreneurship page](https://www.shopify.com/entrepreneur)
- BFCM 2026 top-selling countries: US, UK, Australia, Germany, Canada; top cities: Los Angeles, New York, London, San Francisco, Philadelphia — [Shopify BFCM 2026](https://shopify.com/news/bfcm-data-2026)
- Q3 2026: international GMV +32% YoY; European GMV +33% and North American GMV +28% (constant currency) — [Digital Commerce 360](https://www.digitalcommerce360.com/article/shopify-revenue-gmv/)

**Third-party: Store Leads live stores by country (updated Dec 4, 2026)**
- Top 10: United States 1,377,389 (40.1%); United Kingdom 255,964 (7.4%); Canada 154,143 (4.5%); Australia 146,591 (4.3%); India 132,139; France 124,491; Germany 108,600; Spain 73,894; Netherlands 69,702; Italy 64,042 — [Store Leads](https://storeleads.app/reports/shopify)
- Japan: 53,853 live stores; +10.9% QoQ and +19% YoY (2026 Q3); 1,250 Shopify Plus; top categories Apparel 17.9%, Home & Garden 12.1%, Food & Drink 10.8% — [Store Leads Japan](https://storeleads.app/reports/shopify/JP/top-stores)
- Brazil: 31,400 live stores; +4.5% QoQ but −7% YoY (2026 Q3); 491 Shopify Plus; Apparel 29.8%, Beauty & Fitness 11.6%, Home & Garden 11.6% — [Store Leads Brazil](https://storeleads.app/reports/shopify/BR/top-stores)
- Top-level domains (global): .com 2,344,890 (68.2%); .shop 127,193 (3.7%); .store 90,445 (2.6%); .co.uk 83,711; .com.au 69,669; .de 58,208; .co 48,132; .ca 42,696; .fr 40,046; .in 36,917 — [Store Leads](https://storeleads.app/reports/shopify)

**Southeast Asia (Store Leads, all updated Dec 4, 2026)**

| Country | Live stores | QoQ (2026 Q3) | YoY (2026 Q3) | Shopify Plus | Top categories |
|---|---|---|---|---|---|
| Singapore | 17,759 | −0.0% | +12% | 528 | Apparel 21.4%, Food & Drink 12.7%, Home & Garden 12.4% |
| Philippines | 10,342 | +1.2% | +3% | 316 | Apparel 24.3%, Food & Drink 12.0%, Home & Garden 11.6%, Beauty & Fitness 11.4% |
| Malaysia | 9,401 | +6.0% | +15% | 219 | Apparel 24.0%, Beauty & Fitness 12.8%, Home & Garden 11.1% |
| Vietnam | 6,931 | −1.1% | +4% | 73 | Apparel 31.7%, Home & Garden 10.3%, Beauty & Fitness 5.3% |
| Indonesia | 4,645 | −11.9% | +27% | 127 | Apparel 38.5%, Home & Garden 8.8%, Beauty & Fitness 8.1% |
| Thailand | 4,509 | +2.1% | +30% | 130 | Apparel 31.5%, Home & Garden 9.7%, Beauty & Fitness 9.2% |

- Sources for the table — [Singapore](https://storeleads.app/reports/shopify/SG/top-stores); [Philippines](https://storeleads.app/reports/shopify/PH/top-stores); [Malaysia](https://storeleads.app/reports/shopify/MY/top-stores); [Vietnam](https://storeleads.app/reports/shopify/VN/top-stores); [Indonesia](https://storeleads.app/reports/shopify/ID/top-stores); [Thailand](https://storeleads.app/reports/shopify/TH/top-stores)
- Singapore history: 2019 Q1 6,849; 2020 Q4 13,138; 2022 Q4 12,971; 2024 Q4 15,010; 2025 Q4 16,513; 2026 Q3 17,767. Top apps: Judge.me 3,888; Klaviyo 2,891; Shopify Inbox 2,178; Instafeed 1,852. Top stores: Moon Magic, Reebelo, Gardens of the Sun, Andi Bagus, Paul Frank — [Store Leads Singapore](https://storeleads.app/reports/shopify/SG/top-stores)
- Indonesia top stores: Minuman.com, MYKONOS, Apotek Mandjur 1918, stationary.co.id, ALO Indonesia — [Store Leads Indonesia](https://storeleads.app/reports/shopify/ID/top-stores)

**Vietnam detail (Store Leads, updated Dec 4, 2026)**
- 6,931 live stores; 73 on Shopify Plus. Quarterly history: about 2,000–2,400 from 2019 to 2021; 2022 Q1 1,207; 2023 Q1 2,229; 2023 Q4 3,155; 2024 Q1 3,191; 2024 Q2 5,835 (step change in a single quarter); 2025 Q1 6,091; 2025 Q4 6,779; 2026 Q1 6,404; 2026 Q3 7,010; 2026 Q4 to date 6,931 — [Store Leads Vietnam](https://storeleads.app/reports/shopify/VN/top-stores)
- Categories: Apparel 2,194 (31.7%); Home & Garden 712 (10.3%); Beauty & Fitness 367 (5.3%); Computers 326; Consumer Electronics 277; Food & Drink 246; Pets & Animals 211; Toys & Hobbies 184; Gifts & Special Events 167; People & Society 163; Sports 144; Arts & Entertainment 143; Health 136 — [Store Leads Vietnam](https://storeleads.app/reports/shopify/VN/top-stores)
- Location: Hanoi region 2,768; Ho Chi Minh City 2,307; Da Nang 186; Thai Nguyen 117; Hai Duong 95; Haiphong 71 — [Store Leads Vietnam](https://storeleads.app/reports/shopify/VN/top-stores)
- Domains: .com 5,923; .vn 328; .store 155; .com.vn 98; .co 73; .shop 67 — [Store Leads Vietnam](https://storeleads.app/reports/shopify/VN/top-stores)
- Top apps on Vietnam stores: Product Reviews (Shopify's legacy app) 1,403; Judge.me 1,035; Shopify Inbox 468; Klaviyo 460; Loox 357; PageFly 325; Oberlo dropshipping app 282; 17TRACK Order Tracking 232; Ali Reviews 183; Shopify Forms 179 — [Store Leads Vietnam](https://storeleads.app/reports/shopify/VN/top-stores)
- Top Vietnam stores by rank: cocowyo.com; PackLove (mypacklove.com); MYKINGDOM (mykingdom.com.vn); Crocs Việt Nam (crocs.com.vn); HUONG Boutique — [Store Leads Vietnam](https://storeleads.app/reports/shopify/VN/top-stores)
- A WorldFirst Vietnam blog reports about 6,741 active Shopify stores in Vietnam, +5% QoQ in Q2 2026, 73 on Plus (third-party, appears to restate Store Leads) — [WorldFirst Vietnam](https://www.worldfirst.com/vn/blogs/international-e-commerce/shopify-viet-nam/)
- BuiltWith figures seen in a search snippet (date and method not verified because the page blocks automated fetches): about 3,974 Shopify sites in Indonesia and 2,478 in Vietnam — [BuiltWith](https://trends.builtwith.com/shop/Shopify)

**Shopify Payments and language support in SEA (official help pages, fetched 2026-12-13)**
- Shopify Payments is listed for 41 countries/regions. Listed: Singapore, Japan, Hong Kong SAR, China, Australia, New Zealand, UAE, US, Canada, Mexico, UK and most of the EU. NOT listed: Vietnam, Indonesia, Thailand, Philippines, Malaysia, India, Brazil. Merchants elsewhere must use a third-party payment provider — [Shopify Help: supported countries](https://help.shopify.com/en/manual/payments/shopify-payments/supported-countries)
- The Shopify admin is available in 49 languages including Vietnamese, Thai, Indonesian and Malay (some languages are flagged Beta in the admin); Filipino/Tagalog is not included — [Shopify Help: languages](https://help.shopify.com/en/manual/your-account/languages)
- An Airwallex Vietnam guide (a payments vendor with an interest) states Shopify Payments is not available in Vietnam — [Airwallex](https://www.airwallex.com/en-vn/blog/cong-thanh-toan-shopify)
- Local gateway options for Vietnam listed by a third-party guide: 9Pay, MoMo, ZaloPay, bank transfer — [CartDNA](https://cartdna.com/shopify-payment-guide/asia-southeast/vietnam); a Shopify Community thread suggests 2Checkout (Verifone), Payoneer and Wise for unregistered Vietnamese sellers — [Shopify Community](https://community.shopify.com/t/payment-gateways-for-unregistered-businesses-in-vietnam/334855)

**Market context (e-Conomy SEA 2026, Google/Temasek/Bain)**
- Southeast Asia digital economy about US$368B GMV in 2026 (+17%), of which e-commerce about US$226B — [CRN Asia](https://www.crnasia.com/news/2026/artificial-intelligence/e-conomy-sea-2026-southeast-asia-s-digital-economy-to-hit-us)
- Vietnam digital economy about US$49B in 2026, +20% from US$41B in 2025, described as the fastest-growing in SEA — [Vietnam Briefing](https://www.vietnam-briefing.com/news/vietnam-digital-economy-2026.html/); [Việt Nam News](https://vietnamnews.vn/economy/1803704/viet-nam-s-digital-economy-to-reach-49-billion-in-2026-fastest-growing-in-southeast-asia.html)
- Vietnam e-commerce GMV about US$32B in 2026 (+22%), forecast about US$61B by 2030 (search-snippet summary of press coverage of the report; not verified against the report PDF) — [VietnamNet](https://vietnamnet.vn/en/vietnam-s-digital-economy-to-reach-49-billion-usd-in-2026-2572203.html)

### Inferences
- Shares of the global Store Leads total (own arithmetic, base 3,438,154): India 3.8%; France 3.6%; Germany 3.2%; Spain 2.1%; Netherlands 2.0%; Italy 1.9%; Japan 1.6%; Brazil 0.9%. Official (44% US, 5% Canada) and crawler (40.1% US, 4.5% Canada) shares agree closely, which supports using Store Leads country counts as a proxy for merchant distribution.
- By economic activity the US is about 56% (687.6 of about 1,236.2 total; own arithmetic) versus about 40–44% of merchants, so the average US merchant is larger; UK about 7.6%, Australia about 5.7%, Germany about 4.0%, Canada about 3.5%.
- SEA-6 total = 53,587 live stores (about 1.56% of global) and 1,393 Plus stores (about 1.6% of global Plus); own arithmetic. Singapore alone is one third of the SEA-6 stores and 38% of its Plus stores.
- Vietnam: 85% of stores use .com and only about 6% use .vn/.com.vn; the app mix includes legacy dropshipping tooling (Oberlo, which was shut down, 17TRACK, Ali Reviews). This pattern suggests a large share of Vietnam-based stores are cross-border sellers (dropshipping / print-on-demand aimed at US/EU buyers) and/or old dormant stores, rather than domestic-facing retailers. Domestic Vietnamese e-commerce (about US$32B) is therefore barely represented on Shopify: about 6.9k stores.
- The doubling of Vietnam's count in 2024 Q2 (3,191 → 5,835) looks like a Store Leads detection/geolocation change rather than organic growth; the 2022–2026 "growth" for Vietnam should not be read as a market trend.
- Lack of Shopify Payments in VN/ID/TH/PH/MY means no native Shop Pay/Shopify Payments economics for locally domiciled merchants; cross-border Vietnamese sellers typically need a foreign entity or third-party gateway, which is a segment-defining constraint.

### Gaps
- Store Leads counts for the US, UK, etc. are from the global page; per-country growth rates for those markets were not fetched.
- No official Shopify figure for merchants or GMV in Vietnam or any single SEA country: not found.
- No reliable count of Vietnam-based cross-border (POD/dropshipping) sellers on Shopify: not found (local-press search returned only vendor blogs).
- Whether Shopify offers Vietnamese-language human support (as opposed to a translated admin and help center) was not confirmed.
- The e-Conomy SEA 2026 report itself was not opened; figures are from press coverage.

---

## 3. Vertical distribution: share of stores by category and which verticals drive GMV

### Takeaway
By store count, Apparel is clearly the largest vertical (about 27% of live stores), followed by Home & Garden (about 13%) and Beauty & Fitness (about 11%); the top three hold about half of classified stores. Official data confirms apparel dominance in peak-season sales (four of the top five BFCM 2026 categories are clothing) but Shopify also stresses a long tail: the majority of sales come from products outside the top 100 categories.

### Cited Findings
**Third-party (Store Leads machine-classified categories, updated Dec 4, 2026)**
- Apparel 939,207 (27.3%); Home & Garden 449,185 (13.1%); Beauty & Fitness 364,844 (10.6%); Food & Drink 225,252; Health 146,639; People & Society 136,096; Sports 125,337; Arts & Entertainment 113,836; Pets & Animals 94,040; Toys & Hobbies 90,954; Autos & Vehicles 80,316; Business & Industrial 74,261; Consumer Electronics 66,291; Gifts & Special Events 65,189; Computers 52,728; Games 36,018; Books & Literature 30,170; Travel 23,014; Jobs & Education 21,228 — [Store Leads](https://storeleads.app/reports/shopify)
- Country variation in apparel share: Indonesia 38.5%; Vietnam 31.7%; Thailand 31.5%; Brazil 29.8%; Philippines 24.3%; Malaysia 24.0%; Singapore 21.4%; Japan 17.9% — [Indonesia](https://storeleads.app/reports/shopify/ID/top-stores); [Vietnam](https://storeleads.app/reports/shopify/VN/top-stores); [Thailand](https://storeleads.app/reports/shopify/TH/top-stores); [Brazil](https://storeleads.app/reports/shopify/BR/top-stores); [Philippines](https://storeleads.app/reports/shopify/PH/top-stores); [Malaysia](https://storeleads.app/reports/shopify/MY/top-stores); [Singapore](https://storeleads.app/reports/shopify/SG/top-stores); [Japan](https://storeleads.app/reports/shopify/JP/top-stores)
- Koala's 300 highest-traffic stores in its own tracked pool (snapshot Aug 1, 2026): Apparel 56 stores, Home & Garden 55, Beauty & Fitness 28, Food & Drink 25, Sports 17, Health 13. Beauty & Fitness had the highest median modeled monthly sales ($901,337 vs about $380–410k for Apparel, Home & Garden, Food & Drink) — [Koala](https://koala-apps.io/blog/shopify-store-benchmarks/)

**Official Shopify**
- BFCM 2026 top product categories by sales: T-shirts & tanks; Hoodies & sweatshirts; Books; Coats & jackets; Blouses & tops (published Dec 1, 2026) — [Shopify BFCM 2026](https://shopify.com/news/bfcm-data-2026)
- "Nearly 54% of new stores sell products outside the top 100 categories"; the majority of Shopify sales come from products outside the top 100 categories; "41% of stores launch with a single product" — [Shopify entrepreneurship page](https://www.shopify.com/entrepreneur)
- Q3 2026: nearly three-quarters of AI-attributed purchases came from categories outside Shopify's top 100; fastest-growing B2B categories were home improvement and hardware, electronics, and business supplies — [Digital Commerce 360](https://www.digitalcommerce360.com/article/shopify-revenue-gmv/)
- BFCM 2026: in AI channels, Electronics, Home & Garden and Sporting Goods outperformed relative to other online channels — [Shopify BFCM 2026](https://shopify.com/news/bfcm-data-2026)
- The FY2025 10-K Business section says only that "Our merchants represent a wide array of retail verticals and business sizes" and gives no vertical split — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)

### Inferences
- Remaining category shares of the global total (own arithmetic, base 3,438,154): Food & Drink 6.6%; Health 4.3%; People & Society 4.0%; Sports 3.6%; Arts & Entertainment 3.3%; Pets & Animals 2.7%; Toys & Hobbies 2.6%; Autos & Vehicles 2.3%; Business & Industrial 2.2%; Consumer Electronics 1.9%; Gifts 1.9%; Computers 1.5%; Games 1.0%; Books 0.9%.
- Rough addressable counts for a fashion-focused offering: about 939k apparel stores globally; about 2.2k in Vietnam, 1.8k in Indonesia, 3.8k in Singapore, 2.5k in the Philippines, 2.3k in Malaysia, 1.4k in Thailand (Store Leads classification; includes inactive/low-revenue stores).
- Store-count share is not GMV share: Koala's high-traffic sample suggests Beauty stores punch above their store count in sales per store, while apparel leads by count.

### Gaps
- An official, dated Shopify statement that "apparel and accessories is the largest category by GMV" (with a percentage) was NOT found in the sources retrieved for this research (10-K Business section, Q3 2026 coverage, BFCM release, targeted search). Management has discussed category mix on past earnings calls, but no citable transcript passage was retrieved, so this remains unverified here.
- Shopify does not publish GMV by vertical: not found.
- Store Leads categories are machine-assigned to the whole store and a sizeable share of stores is unclassified (category counts sum to well under 3.44M).

---

## 4. Size distribution: Plus, plans, revenue, AOV, conversion, GMV concentration

### Takeaway
The base is extremely top-heavy: Shopify says most merchants are on Basic and Grow plans, while the majority of GMV comes from Plus and enterprise merchants, and Plus was 34% of MRR in Q4 2025. Crawlers detect about 86k Plus store domains (about 2.5% of live stores); benchmark medians for established stores are about 1.4% conversion and an average cart near US$118.

### Cited Findings
**Official Shopify**
- "most merchants subscribe to our Basic and Grow plans"; "the majority of our gross merchandise volume ('GMV') has been generated from merchants subscribing to our Shopify Plus plan and enterprise offerings"; Plus is "offered at a starting rate that is several times that of our Advanced plan" (FY2025 10-K) — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)
- "no single merchant has ever represented more than five percent of our total revenues in a single reporting period" — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)
- Q4 2025 call: MRR up 15%, with the Plus plan representing 34% of MRR (third-party transcript) — [AOL / Motley Fool transcript](https://www.aol.com/finance/shopify-shop-q4-2025-earnings-194037489.html)
- BFCM 2026 average cart price: US$118.11 (US$119.60 constant currency); 94M+ shoppers; US$18.1B sales, +24% YoY; 127,600+ merchants had their best sales day ever — [Shopify BFCM 2026](https://shopify.com/news/bfcm-data-2026)
- BFCM 2025 total: US$14.6B — [Shopify BFCM 2025](https://www.shopify.com/news/bfcm-data-2025)

**Third-party: Shopify Plus counts (all are detected store domains unless stated)**
- 85,798 Shopify domains run Shopify Plus (updated Dec 4, 2026) — [Store Leads](https://storeleads.app/reports/shopify)
- 55,964 Plus domains as of Feb 13, 2026 (Store Leads figure as cited by a secondary blog) — [LinkMyBooks](https://linkmybooks.com/blog/how-many-sellers-are-on-shopify)
- 85,334 live Shopify Plus stores, of which 45,262 in the United States (2026) — [Demandsage](https://www.demandsage.com/shopify-statistics/)
- "More than 13,000 merchants use Shopify Plus" (Charle agency figure, counts merchants not domains, as cited by ColorWhistle, which also shows an inconsistent 52,757 figure attributed to Demandsage) — [ColorWhistle](https://colorwhistle.com/shopifyplus-statistics/)
- Plus merchants are "0.22% of all Shopify stores" (Uptek figure cited by Ringly; conflicts with the about 2.5% implied by Store Leads) — [Ringly](https://www.ringly.io/nl/blog/shopify-store-statistics-2026); contradicted by [Store Leads](https://storeleads.app/reports/shopify)
- Plus stores by country (Store Leads, Dec 4, 2026): Japan 1,250; Singapore 528; Brazil 491; Philippines 316; Malaysia 219; Thailand 130; Indonesia 127; Vietnam 73 — [Japan](https://storeleads.app/reports/shopify/JP/top-stores); [Singapore](https://storeleads.app/reports/shopify/SG/top-stores); [Brazil](https://storeleads.app/reports/shopify/BR/top-stores); [Philippines](https://storeleads.app/reports/shopify/PH/top-stores); [Malaysia](https://storeleads.app/reports/shopify/MY/top-stores); [Thailand](https://storeleads.app/reports/shopify/TH/top-stores); [Indonesia](https://storeleads.app/reports/shopify/ID/top-stores); [Vietnam](https://storeleads.app/reports/shopify/VN/top-stores)

**Third-party: size proxies (Store Leads, Dec 4, 2026)**
- Products sold per store: 1–9: 948,488 (27.6%); 10–24: 582,121 (16.9%); 25–49: 414,262 (12.0%); 50–99: 367,114; 100–249: 368,869; 250–999: 324,173; 1,000–4,999: 156,246; 5,000–9,999: 27,224; 10,000–24,999: 17,624; 25,000–99,999: 13,720 — [Store Leads](https://storeleads.app/reports/shopify)
- Employees: Unknown 3,304,184 (96.1%); 1–9: 69,334 (2.0%); 10–24: 24,330 (0.7%); 25–49: 13,848; 50–99: 9,510; 100–249: 8,187; 250–999: 5,759; 1,000–4,999: 2,104; 5,000+: 898 — [Store Leads](https://storeleads.app/reports/shopify)
- Koala's 300 highest-traffic stores in its tracked pool (Aug 1, 2026; modeled estimates): monthly visits median 59,472 (p10 30,297; p90 273,477; max 3,763,535); modeled monthly gross sales median US$396,317 (p10 US$227,777; p90 US$1,418,105; max US$16,263,030) — [Koala](https://koala-apps.io/blog/shopify-store-benchmarks/)

**Conversion benchmarks (Littledata; primary page, generated Dec 9, 2026)**
- Sample: 457 Shopify stores using Littledata with GA4, 90 days Sept 7–Dec 5, 2026; inclusion requires at least 1,000 sessions and 90 purchases. Conversion rate (sessions with a purchase / all sessions): median 1.4%; mean 2.0%; top 20% 2.9%; top 10% 4.2%; bottom 20% 0.6%; bottom 10% 0.3% — [Littledata](https://www.littledata.io/ecommerce-conversion-rate)
- By device: mobile median 1.7% (top 20% 3.4%; 451 stores); desktop median 1.3% (top 20% 3.3%; 448 stores) — [Littledata](https://www.littledata.io/ecommerce-conversion-rate)
- By industry (median / top 20% / stores): Fashion & Apparel 1.2% / 2.1% / 86; Home & Furniture 1.0% / 1.9% / 79; Beauty & Skincare 2.6% / 4.4% / 45; Health & Supplements 2.7% / 4.2% / 40; Food & Beverage 2.0% / 4.6% / 40; Jewelry & Accessories 0.9% / 1.4% / 32 — [Littledata](https://www.littledata.io/ecommerce-conversion-rate)

### Inferences
- Plus share of live store domains is about 2.5% (85,798 / 3,438,154; own arithmetic). The 13,000-merchant figure and the about 86k-domain figure can both be roughly true because Plus merchants typically run multiple storefront domains (expansion/regional stores); this multi-store explanation is an inference, not a sourced fact. The jump from 55,964 (Feb 2026) to 85,798 (Dec 2026) is +53% in under 10 months, which is too fast to be organic and probably reflects a detection change; do not quote it as Plus growth.
- Plus penetration by country (own arithmetic): Philippines 3.1%; Singapore 3.0%; Thailand 2.9%; Indonesia 2.7%; Malaysia 2.3%; Japan 2.3%; Brazil 1.6%; Vietnam 1.1%. Vietnam has the thinnest enterprise layer among the SEA-6.
- Catalogue size as a size proxy: 44.5% of stores list fewer than 25 products and 56.6% fewer than 50; only about 6.2% list 1,000+ (own arithmetic). Combined with Shopify's "41% of stores launch with a single product", the typical store is a very small catalogue business.
- Stores with a known headcount of 10+ employees: about 64,600 (1.9% of stores); 50+: about 26,500 (0.8%); own arithmetic from Store Leads. This is a workable floor for "established business" segment size, of similar magnitude to the Plus domain count.
- The 1.4% median conversion is biased upward relative to the whole base because Littledata's sample requires 90+ purchases in 90 days; most stores would not qualify.

### Gaps
- Share of stores by plan (Basic / Grow / Advanced / Plus): no quantified split found. Only Shopify's qualitative "most merchants subscribe to our Basic and Grow plans" and crawler Plus counts exist.
- Official Plus merchant count and its growth: not disclosed (not found).
- Revenue distribution among stores: no reliable source. Search snippets from compiled-stat blogs conflict by orders of magnitude (e.g. "0.016% of stores exceed US$1M monthly revenue, about 1,148 stores" attributed to BuiltWith, versus an unsourced "3% exceed US$1M annually and 90% are under US$100K"). Neither was traceable to a primary source; treat as unverified.
- Exact share of GMV from Plus/enterprise: only "the majority" is stated officially; no percentage found.
- Littledata AOV, add-to-cart and checkout-completion medians are on separate Littledata pages that were not fetched; a search snippet reported a Littledata median AOV of about US$112 (Nov 2026), unverified.
- The 10-K MD&A section (MRR detail, Payments penetration) could not be read past the Risk Factors because of page length.

---

## 5. Merchant survival / churn

### Takeaway
Shopify publishes no merchant failure rate; it tells investors that revenue from each historical cohort grows over time and that larger merchants are very sticky (92% retention at US$1M annual GMV and 97% at US$10M over five years, per the CFO on the Q2 2026 call as reported by secondary sources). The popular "90% of Shopify stores fail" figure is not backed by any primary data.

### Cited Findings
- 10-K FY2025: "Over time, revenue from these historical cohorts has increased" and "the total annual revenue generated by each of our previous cohorts has grown on a generally consistent basis" — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)
- FY2023 40-F: "any declines in revenue we experienced from merchants leaving our platform were more than offset by increases in revenue from remaining merchants" — [Shopify 40-F FY2023](https://www.sec.gov/Archives/edgar/data/1594805/000159480524000007/exhibit11annualinformation.htm)
- Shopify's investor deck includes a single-cohort chart (the Q1 2015 merchant cohort's quarterly revenue, excluding Logistics; growth computed as the last four quarters ending Q2 2026 divided by the first four full quarters); the multiple itself was not retrievable — [Shopify investor presentations](https://www.shopify.com/investors/presentation)
- CFO Jeff Hoffmeister (Q2 2026 earnings call, as reported by a secondary blog): merchants reaching US$1M in annual GMV showed 92% retention over the last five years, rising to 97% at US$10M — [TIKR blog](https://www.tikr.com/blog/shopifys-10-million-merchants-have-a-97-retention-rate-heres-why-it-matters)
- Shopify's own blog on general business survival: about 20.6% of new businesses fail within their first year, with the cumulative rate reaching about 48% by year five (general small-business data, not Shopify stores) — [Shopify blog](https://www.shopify.com/ae/blog/percentage-of-businesses-that-fail)
- Platform switching (Store Leads, 90 days to about Dec 4, 2026): 20,965 merchants left Shopify for another platform versus 37,984 arriving — [Store Leads](https://storeleads.app/reports/shopify)
- Live-store count fell between 2025 Q4 (2,859,828) and 2026 Q1 (2,804,211), showing that closures can exceed openings in a post-holiday quarter — [Store Leads](https://storeleads.app/reports/shopify)
- 1.2M stores made their first sale in 2025 (official), against a live-store base of about 2.5–2.9M that year — [Shopify entrepreneurship page](https://www.shopify.com/entrepreneur); [Store Leads](https://storeleads.app/reports/shopify)

### Inferences
- The combination "1.2M first-sale stores per year" and "net live-store growth of about 0.15–0.33M per year" implies that most new stores do not persist: gross exits are on the order of 0.9M stores per year (see section 1). So survival of a new store past roughly a year is clearly a minority-to-coin-flip outcome, but the widely repeated "90% fail" claim cannot be confirmed from these numbers.
- Retention is strongly size-dependent: low among new/tiny stores, 92%+ once a merchant reaches US$1M GMV. For a vendor, customer lifetime depends mostly on which size tier is targeted; apps sold to brand-new stores inherit the high store-level churn.
- Cohort *revenue* retention being above 100% (survivors growing more than leavers subtract) is compatible with high *logo* churn; investors are shown the former, not the latter.

### Gaps
- No official or rigorous third-party logo-churn or survival curve for Shopify stores: not found.
- Claims seen only in vendor blogs via search snippets and not verifiable: "90% of Shopify stores fail within 120 days/first year"; "34% of Shopify stores survive their first year"; "only 10% of new stores remain active after 90 days"; "5–10% reach long-term profitability". None had a traceable methodology.
- The Q4 2025 / August 2026 investor deck PDFs could not be fetched (404), so the cohort growth multiple is not captured.
- The 92% / 97% retention figures were not verified against a primary transcript.

---

## 6. Business-model mix and notable brands

### Takeaway
There is no authoritative split of Shopify stores by business model; the best available signals put print-on-demand and dropshipping each at roughly a low-teens percentage of stores (vendor estimates), while B2B and offline (POS) are the fastest-growing official segments (B2B GMV +74% and POS GMV +30% in Q3 2026). Enterprise brand migration onto Shopify continued through 2026 (Lululemon, Skims, Canada Goose, Estée Lauder brands, LVMH houses, Barnes & Noble).

### Cited Findings
**Dropshipping / print-on-demand (third-party, weak quality)**
- "11.4% of all Shopify stores do print on demand", from a crawl of 200k+ POD stores dated Sept 28, 2023 (older data) — [Do Dropshipping](https://dodropshipping.com/print-on-demand-statistics/)
- About 13% of Shopify stores use POD apps (2026 vendor guide) — [LaunchTip](https://www.launchtip.com/blog/shopify-print-on-demand-statistics-2026-revenue-benchmarks-margins-and-growth-data)
- Share of Shopify stores running dropshipping reported to have grown from 5.16% (2020) to 12.82% (2024); origin of the figure unclear — [Podbase](https://www.podbase.com/blogs/dropshipping-statistics); years as given by [WorldFirst Vietnam](https://www.worldfirst.com/vn/blogs/international-e-commerce/dropshipping-shopify/)
- Hard lower bound from app detection: Printful (POD) is installed on 153,406 stores, about 4.5% of live stores (Dec 4, 2026) — [Store Leads](https://storeleads.app/reports/shopify)
- Among stores a theme/app tracker classifies as dropshipping, Printful is the most-installed app (56.5%), i.e. the "dropshipping" and "POD" categories overlap heavily — [Shop Theme Detector](https://shopthemedetector.com/shopify-statistics/dropshipping)

**B2B, offline/POS, omnichannel (official figures via earnings coverage)**
- Q3 2026: B2B GMV +74% YoY (after +76% in Q2); POS/offline GMV +30%, with cumulative offline GMV past US$200B; 55% of merchants that added POS during Q3 were new to Shopify — [Digital Commerce 360](https://www.digitalcommerce360.com/article/shopify-revenue-gmv/)
- Q2 2026: B2B GMV +76% YoY versus overall GMV growth of about 32% — [Zacks via TradingView](https://www.tradingview.com/news/zacks:6b13a6654094b:0-shopify-s-b2b-gmv-surges-76-in-q2-2026-is-the-growth-sustainable/)
- 10-K FY2025 describes the base as ranging "from aspirational entrepreneurs to companies with large-scale, direct-to-consumer or business to business ('B2B') operations" — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)

**Solo founders / creators (official)**
- 2026 Merchant Pulse Survey (6,535 merchants, 106 markets, fielded May 2026): average entrepreneur age about 42; age bands 18–24 5%, 25–34 23%, 35–44 31%, 45–54 24%, 55–64 12%, 65+ 5%; 42% women, 52% men (of those who shared); "78% of surveyed merchants built their own Shopify store" — [Shopify entrepreneurship page](https://www.shopify.com/entrepreneur)

**Notable large brands on Shopify**
- Brands that joined, selected or expanded on Shopify in Q3 2026: Acne Studios, Alice + Olivia, Balmain, Givenchy, Jacquemus, Chaumet (luxury fashion/jewellery); Canada Goose, Lululemon, Skims (apparel); Clinique, MAC Cosmetics (Estée Lauder; beauty); The Body Shop (beauty); BevMo! (Gopuff; alcohol retail); Omaha Steaks (food) — [Digital Commerce 360](https://www.digitalcommerce360.com/article/shopify-revenue-gmv/)
- Top Shopify stores by worldwide rank (Store Leads, Dec 4, 2026): Barnes & Noble (books; rank 97), EA official site (games; 121), Levi's (apparel; 122), The Wendy's Company (restaurants; 123), QVC (TV retail; 157). Recent switchers to Shopify: Barnes & Noble, Ring, CORSAIR, Clinique Online, Edible Arrangements. Recent leavers: DIOR (to Magento), FragranceNet, Brilliant Earth, NZXT — [Store Leads](https://storeleads.app/reports/shopify)
- Agency list of biggest brands (2026; reputation-led, not strict revenue ranking): Gymshark (US$500M+ annual revenue; fitness apparel), Fashion Nova (fast fashion), SKIMS (apparel), Allbirds (footwear), Kylie Cosmetics (beauty) — [Charle Agency](https://www.charleagency.com/articles/biggest-brands-on-shopify/)
- Traffic-ranked index dated Oct 12, 2026: Fashion Nova first at about 41M visits/month, then JB Hi-Fi (consumer electronics retail; about 24M) — [Koala](https://koala-apps.io/blog/top-shopify-stores/best-100/)

### Inferences
- A defensible planning range is "roughly 10–15% of stores are POD and a similar, overlapping share are dropshipping", with the caveat that all sources are vendors with a commercial interest and one hard data point (Printful alone on 4.5% of stores).
- B2B and POS growing faster than total GMV, and more than half of new POS merchants being new to Shopify, indicate that the merchant mix is shifting toward established omnichannel retailers and wholesalers, not just online-first DTC.
- The enterprise wins in 2026 skew to fashion, luxury and beauty, consistent with apparel/beauty being the platform's strongest verticals.

### Gaps
- No authoritative share of stores by business model (DTC brand vs dropshipping vs POD vs B2B vs omnichannel vs creator): not found.
- Number of merchants using Shopify POS or number of POS locations: not found. Number of B2B merchants: not found. B2B and offline share of total GMV (as opposed to growth rates): not found.
- Creator-led store counts (e.g. Shopify Collabs users): not found.

---

## 7. Technology adoption among merchants

### Takeaway
Shop Pay is the most clearly quantified adoption story: 46% of BFCM 2026 orders, detected on about 58% of live stores, and Shopify Payments carries about two-thirds of GMV. App usage is thin for the typical store (a handful of apps) but rises to about 11 for high-traffic and Plus stores; no usable data was found for headless/Hydrogen adoption or mobile share.

### Cited Findings
**Payments / Shop Pay**
- Shop Pay was used for 46% of orders over BFCM 2026 and sales through Shop Pay grew 44% YoY; on the same (restated) basis it was 39% of online orders in BFCM 2025 — [Shopify BFCM 2026](https://shopify.com/news/bfcm-data-2026)
- Q3 2026: GMV processed through Shop Pay rose more than 50% YoY — [Digital Commerce 360](https://www.digitalcommerce360.com/article/shopify-revenue-gmv/)
- Q1 2026: Shop Pay GMV US$35B (+59%), international Shop Pay GMV +70%; cross-border activity 16% of total GMV — [Motley Fool Q1 2026 transcript](https://www.fool.com/earnings/call-transcripts/2026/05/05/shopify-shop-q1-2026-earnings-transcript)
- Q1 2026: Shopify Payments processed US$67B, 67% of total GMV — [Nasdaq / Zacks](https://www.nasdaq.com/articles/can-shopifys-67b-payments-volume-deepen-its-monetization-runway)
- Q3 2026 (secondary earnings summary, not verified against Shopify's table): Payments penetration above 68% of GMV, GPV about US$81B — [Pulse 2.0](https://pulse2.com/shopify-3-74-billion-q3-revenue-reflects-32-growth-as-merchant-volume-reaches-119-billion/)
- More than 400 million Shop Pay accounts as of Sept 30, 2026, per Shopify's Fall '26 Edition (Oct 28, 2026) as reported by a secondary blog — [Taylor Sicard blog](https://taylorsicard.com/blog/shopify-q3-2026-earnings)
- Store-level detection (Dec 4, 2026): Shop Pay on 1,987,533 stores; Apple Pay 1,523,902; Google Pay 1,476,663; PayPal Express Checkout 1,264,112; Google Ads Pixel 1,149,306 — [Store Leads](https://storeleads.app/reports/shopify)

**Cross-border**
- Cross-border orders were 17% of global orders over BFCM 2026 — [Shopify BFCM 2026](https://shopify.com/news/bfcm-data-2026)
- Cross-border GMV was 15% of total GMV in Q3 2025 (older) — [Motley Fool Q3 2025 transcript](https://fool.com/earnings/call-transcripts/2025/11/27/shopify-shop-q3-2025-earnings-call-transcript)

**Apps**
- Official: more than 21,000 apps in the Shopify App Store as of Dec 31, 2025 — [Shopify 10-K FY2025](https://www.sec.gov/Archives/edgar/data/1594805/000159480526000007/shop-20251231.htm)
- Store Leads tracks 28,266 apps from 17,023 vendors and 12,309,477 detected installs across 9,520 apps (only a subset of installs is detectable from the storefront). Most-detected apps: Judge.me Product Reviews 677,982 stores (19.7%); Klaviyo 476,859 (13.9%); Klarna Promotional Messaging 381,991 (11.1%); Shopify Inbox 352,024; Shopify Forms 241,727; Instafeed 241,110; Product Reviews 225,341; PageFly 182,315; Mailchimp 157,084; Printful 153,406 — [Store Leads](https://storeleads.app/reports/shopify)
- Koala, 300 highest-traffic stores in its tracked pool (Aug 1, 2026): median 11 installed apps (p10 4; p25 6; p75 16; p90 21; max 39); correlation between app count and traffic 0.09 — [Koala](https://koala-apps.io/blog/shopify-store-benchmarks/)
- Typical app counts by revenue band (author's triangulation, not panel data): under US$1M 3–5; US$1–5M 6–9; US$5–20M 10–12; US$20–100M 12–18; US$100M+ 15–25+; Plus merchants average 11.4 apps — [Eightx](https://eightx.co/blog/average-ecommerce-shopify-app-spend-by-revenue-band-2026)
- "6 to 8 apps are installed by the average Shopify merchant" (Craftberry figure, 2026, cited by a vendor blog) — [Branvas](https://branvas.com/blogs/news/shopify-ecosystem-statistics)

**Themes (proxy for Online Store 2.0)**
- Store Leads tracks 7,500+ themes. Top themes by store count (Dec 4, 2026): trademark 469,015 (13.6%); horizon 416,348 (12.1%); dawn 279,885 (8.1%); savor 153,260; tinker 141,661; rise 130,532; debut 111,392; origin 85,118; unknown 65,636; spotlight 65,589 — [Store Leads](https://storeleads.app/reports/shopify)
- Koala tracked-pool theme ranking (Aug 2026): Trademark 1,239; Dawn 994; Horizon 599; Impulse 367; Rise 363; Savor 345; Prestige 326; Tinker 311; Refresh 305; Publisher 281 — [Koala](https://koala-apps.io/blog/shopify-store-benchmarks/)

**Mobile / conversion by device**
- Mobile median conversion 1.7% versus desktop 1.3% (Littledata, 90 days to Dec 5, 2026) — [Littledata](https://www.littledata.io/ecommerce-conversion-rate)

**Social / contact footprint (Store Leads, Dec 4, 2026)**
- Instagram linked on 1,509,045 stores (43.9%); Facebook 823,910 (24.0%); TikTok 450,328 (13.1%); YouTube 367,936; Pinterest 219,873; Twitter 190,688; LinkedIn 166,249; WhatsApp 51,543. Email found for 2,024,248 stores (59%); phone for 1,188,714 (35%) — [Store Leads](https://storeleads.app/reports/shopify)

**AI channels (official, BFCM 2026)**
- AI-driven traffic to Shopify storefronts up 5.8x and orders from AI channels up 6.6x versus 2025 — [Shopify BFCM 2026](https://shopify.com/news/bfcm-data-2026)

### Inferences
- Shop Pay is detectable on about 57.8% of live stores, Apple Pay 44.3%, PayPal Express 36.8% (own arithmetic). The roughly 42% of stores without Shop Pay are a mix of stores in countries without Shopify Payments (e.g. Vietnam, Indonesia, Thailand, Philippines, Malaysia, India, Brazil) and inactive/unfinished stores.
- Detected installs per live store average about 3.6 (12,309,477 / 3,438,154; own arithmetic), a lower bound because back-office apps are invisible to crawlers. Together with the "6–8" vendor figure and 11 for high-traffic stores, a reasonable ladder is: long-tail store about 3–6 apps, established store about 6–11, Plus about 11+.
- Review, email and page-builder apps are the most widespread categories; Judge.me alone is on roughly one in five stores, which shows how concentrated category winners are.
- Theme mix: the legacy pre-Online-Store-2.0 default theme Debut is still on about 3.2% of stores, while the leading themes are current-generation Shopify themes (Dawn and the Horizon family). That the listed leaders are OS 2.0 / Horizon-generation themes is background knowledge, not something the fetched sources state; an explicit OS 2.0 share was not found.

### Gaps
- Share of stores on Online Store 2.0 themes: no explicit figure found (only theme-name counts).
- Headless / Hydrogen adoption (store count or share): not found; only unsourced vendor opinions (e.g. "80% of merchants don't need headless").
- Share of merchants using Shopify Markets or selling cross-border: not found (only the 15–17% cross-border share of GMV/orders).
- Share of traffic and orders from mobile: no current primary figure found. Vendor blogs quote 60–79% of traffic from mobile without traceable sources; Shopify's BFCM 2026 release gives no mobile split.
- Shop Pay share of GMV for a normal quarter (outside BFCM): not found.

---

## 8. Merchant acquisition channels and typical spend on apps/tools

### Takeaway
App spend is tiny for the vast majority of stores: a Store Leads-based model puts only about 1.8% of stores above US$100/month in app spend, and even high-traffic stores have a median near US$52/month. Evidence on how merchants are acquired is thin; the usable signals are that 78% of surveyed merchants built their own store, that replatforming inflow comes mainly from WooCommerce, Wix and Squarespace, and that most stores are publicly reachable by email or Instagram.

### Cited Findings
**App / tool spend**
- Store Leads-modeled app spend (May 2026 snapshot; modeled from installed apps' list-price tiers, "directional within roughly ±25%"): 65,441 stores (1.82%) spend over US$100/month on apps; 7,966 (0.22%) over US$500/month; 1,602 (0.04%) over US$1,000/month; 98.2% are under US$100/month; site-wide average cited as US$42–58/month — [Eightx](https://eightx.co/blog/average-ecommerce-shopify-app-spend-by-revenue-band-2026)
- Koala, 300 highest-traffic stores in its tracked pool (Aug 1, 2026; 233 with a spend figure): median monthly app spend US$51.99 (about US$4.20 per installed app); p10 US$9.98; p25 US$19.98; p75 US$111.98; p90 US$361.17; max US$1,099.96. By category median: Beauty & Fitness US$80.25; Health US$74.00; Sports US$63.99; Food & Drink US$59.50; Apparel US$55.00; Home & Garden US$38.48 — [Koala](https://koala-apps.io/blog/shopify-store-benchmarks/)
- Band-level total tool spend (author's triangulation of Store Leads data, agency benchmarks and vendor pricing; not panel data): stores under US$1M revenue run 3–5 apps and pay about US$50–300/month — [Eightx](https://eightx.co/blog/average-ecommerce-shopify-app-spend-by-revenue-band-2026)

**Acquisition-relevant signals**
- "78% of surveyed merchants built their own Shopify store" (2026 Merchant Pulse Survey, 6,535 merchants, May 2026) — [Shopify entrepreneurship page](https://www.shopify.com/entrepreneur)
- Replatforming inflow, last 90 days to about Dec 4, 2026: 37,984 merchants moved to Shopify, led by WooCommerce (9,786), Threadless (9,385), Wix (4,558), Squarespace (3,607), custom carts (3,381) — [Store Leads](https://storeleads.app/reports/shopify)
- 55% of merchants that added Shopify POS in Q3 2026 were new to Shopify (POS is an acquisition channel for the platform) — [Digital Commerce 360](https://www.digitalcommerce360.com/article/shopify-revenue-gmv/)
- FY2021 annual filing (older source; not re-confirmed in a 2025/2026 filing): "our marketing efforts primarily focus on selling to SMBs and entrepreneurs while our direct sales team primarily addresses the needs of large merchants" — [Shopify 40-F FY2021](https://www.sec.gov/Archives/edgar/data/1594805/000159480522000011/exhibit11annualinformation.htm)
- Reachability of stores for outbound: email found for 59% of stores, phone for 35%, Instagram for 43.9% (Dec 4, 2026) — [Store Leads](https://storeleads.app/reports/shopify)
- Stores with detected ad pixels: Google Ads Pixel on 1,149,306 stores (Dec 4, 2026) — [Store Leads](https://storeleads.app/reports/shopify)

### Inferences
- Sizing the paying-app market: about 65k stores above US$100/month and about 8k above US$500/month (modeled) is the realistic "serious buyer" pool for premium apps, versus 3.4M storefronts. This is the same order of magnitude as the Plus domain count (about 86k) and the stores with 10+ known employees (about 65k).
- Because 78% of merchants built their store themselves, agency/build services address at most roughly a fifth of merchants by count, skewed to the larger ones; the natural agency entry points are replatforming (about 38k merchants per quarter moving in) and Plus/enterprise.
- About one third of stores (33%; own arithmetic) carry a Google Ads pixel, a rough proxy for the share actively buying traffic and therefore more likely to pay for growth tools.
- The weak correlation (0.09) between app count and traffic in Koala's sample suggests app count is not a good predictor of store size among already-large stores; spend per store is a better qualifier.

### Gaps
- Survey data on how merchants discover apps, agencies or services (App Store search vs referrals vs ads): not found.
- Merchants' own customer-acquisition channel mix (paid social / search / email / organic share of traffic or revenue) for Shopify stores specifically: not found in a primary, dated source.
- Actual billed app spend: Shopify does not publish it; all figures are modeled from list prices.
- Typical total SaaS/tool spend (apps plus off-platform tools such as email, ads tooling, 3PL software) per merchant: no survey found.

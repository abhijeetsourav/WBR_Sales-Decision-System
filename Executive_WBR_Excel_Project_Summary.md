**Executive WBR & Scenario-Based Sales Performance Analytics (Advanced Excel)**

Built an executive-grade analytics solution in Excel using ~**9.8K order-level transactions**, analyzing **USD 2.26M total revenue** across regions, product categories, customer segments, and time. The project combines **descriptive business performance analysis** (via pivots and dashboards) with a **driver-based Weekly/Monthly Business Review (WBR)** and **scenario-based decision modeling**, transforming Excel from a reporting tool into a decision support system.

From a performance standpoint, revenue is **geographically concentrated**, with the **West region leading at USD 710K (~31%)**, followed by **East at USD 670K (~30%)**, indicating a bi-coastal revenue dependency. At the product level, **Technology (USD 827K, ~37%)** is the single largest revenue driver, outperforming Furniture (USD 729K) and Office Supplies (USD 705K). Within Technology, **Phones (USD 328K)** and **Machines (USD 189K)** dominate, signaling high-ticket SKU dependence. Customer segmentation shows a **Consumer-led revenue model**, with **Consumers contributing USD 1.15M (~51%)**, while Corporate (USD 688K) and Home Office (USD 425K) remain under-penetrated relative to total volume.

Temporal analysis shows steady revenue growth across periods, with **annual revenue increasing from ~USD 460K to ~USD 722K in later years**, indicating sustained demand expansion rather than one-off spikes. However, static pivots alone could not explain *why* revenue changed month over month, motivating the introduction of a WBR framework.

The WBR decomposes revenue into **Orders and Average Order Value (AOV)** drivers, revealing that **most revenue growth was volume-led**, with several high-revenue periods driven by order expansion even when AOV softened. Profitability was modeled explicitly using discount assumptions (base ~10%), resulting in an estimated **~90% modeled gross margin**, and enabling profit tracking alongside growth.

To support forward-looking decisions, a **scenario and profit sensitivity layer** was added. Two-variable What-If analysis (Discount × Volume) showed that a **10% discount requires approximately 8–10% volume growth to remain profit-neutral**, while discounts beyond **12–15% rapidly erode profit unless paired with double-digit demand growth**. This surfaced clear **growth-vs-margin decision boundaries**, allowing leadership to evaluate pricing and demand strategies before execution.

---

# Executive Business Insights & Decisions Enabled

### 1️⃣ Geographic Strategy

* **West (USD 710K)** and **East (USD 670K)** together contribute ~**61% of total revenue**
* **Decision:**
  Focus supply chain reliability, inventory depth, and premium SKUs in these regions; test targeted expansion strategies in underperforming regions (South, Central) rather than broad national scaling.

---

### 2️⃣ Product & Mix Strategy

* **Technology (USD 827K)** is the dominant category (~37%)
* **Phones + Machines ≈ 62% of Technology revenue**
* **Decision:**
  Protect margin and availability in Technology SKUs; cautiously test discount elasticity here, as margin loss has outsized impact on total profit.

---

### 3️⃣ Customer Segment Strategy

* **Consumer segment = USD 1.15M (~51%)**
* Corporate + Home Office combined ≈ **USD 1.11M**
* **Decision:**
  Revenue is overly consumer-dependent; pursue B2B-oriented pricing, bundles, or contracts to rebalance growth and stabilize demand.

---

### 4️⃣ Growth vs Profit Trade-offs (WBR + Sensitivity)

* Volume is the **primary historical growth driver**
* **10% discount → needs ~8–10% volume uplift to preserve profit**
* **≥12% discount → profit declines sharply without strong demand response**
* **Decision:**
  Avoid blanket discounting; restrict aggressive discounts to scenarios with clear, validated volume upside.



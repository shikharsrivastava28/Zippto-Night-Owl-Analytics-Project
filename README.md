# Zippto Night Owl Analytics

**Night Delivery Performance, Unit Economics & A/B Experiment Readout**  
*Python (Pandas, NumPy, SciPy) • Data Cleaning • Power BI (DAX) • A/B Testing*

<img width="258" height="145" alt="image" src="https://github.com/user-attachments/assets/ba060c16-2553-4d5c-abfc-ea40f61f6437" />

---

## Executive Summary
Zippto Night Owl Analytics evaluates the performance and financial viability of late-night grocery delivery (**00:00 – 04:00 IST**) across **Bengaluru, Mumbai, Gurugram, and Hyderabad**. Analyzing **175,041 post-launch delivered orders** (from **319,394 cleaned delivered orders** across 16 weeks) and a free-delivery A/B experiment across **42,000 assigned users**, the analysis settles the core business debate:

- **Operational Strength:** Night orders capture **16.89%** of post-launch volume (**29,565 orders**) with superior on-time delivery (**80.30%** vs. **66.57%** Day) and strong stickiness (**85.81%** repeat rate).
- **Financial Reality:** Lower AOV (**₹475.10** vs. **₹575.36** Day), higher refund rates (**2.73%** vs. **1.83%** Day), and fixed store costs (**₹20,60,800** across 16 stores × 56 nights) leave night orders at **₹-20.99 net contribution margin per order** (vs. **₹97.19** Day). Only the **00:00–01:00 IST** band is net margin-positive (**+₹7.18/order**).
- **Experiment Verdict:** Free delivery drove a **+14.87% lift** in night orders per user (**0.7524** vs. **0.6550**), with balanced randomisation (`SRM p = 0.3389`, `City balance p = 0.4925`). However, weekly lift faded from **+12.59% (Week 6)** to **+0.47% (Week 8)**, pointing to a novelty effect rather than permanent habit formation.

**Recommendation:** Do **not** scale nationally as-is. Trim night hours to **00:00–02:00 IST** in **Bengaluru** and **Mumbai**, consolidate **Gurugram** and **Hyderabad** from 4 to 2 night-enabled stores each, and replace blanket free delivery with a **₹500+ minimum order threshold**.

---

## Project Links & Deliverables
| File / Resource | Description |
| :--- | :--- |
| **[Zippto Night Owl Analytics Report (PDF)](https://drive.google.com/file/d/1krdhC8Stsa1HrxkTg_udC5CizHsImrDz/view?usp=sharing)** | Full final report covering M1–M7, hour-band margins, CFO memo, and AI judgment |
| **[Power BI Dashboard (Google Drive Folder)](https://drive.google.com/drive/folders/1KOQkq40hDvp2ReGNRhRX98HOIJIazt_u?usp=sharing)** | Contains `dashboard.pbix` (Power BI Desktop) and `dashboard.pdf` (instant browser preview) |
| **`01_data_exploration.ipynb`** | End-to-end Python (Pandas, NumPy, SciPy) cleaning, Q1–Q12 analysis, and M1/M2/M4 checks |
| **`orders_cleaned.csv`** | Post-launch cleaned dataset (**175,041 rows × 27 columns**) powering Power BI |
| **`dashboard_preview.png`** | High-resolution preview of the purple-themed executive Power BI dashboard |

---

## Data Cleaning Summary (M1)
| Issue / Step | Before | After | Fix Applied |
| :--- | :---: | :---: | :--- |
| Raw `orders.csv` rows | 340,249 | 340,249 | Initial load |
| Exact duplicate rows | 340,249 | 339,116 | Removed 1,133 duplicates (Q10) |
| Test orders (`is_test = True`) | 339,116 | 338,205 | Removed 911 test rows |
| Cancelled orders | 338,205 | 329,480 | Excluded 8,725 `CANCELLED` rows |
| Refunded rows (`-R` suffix) | 10,086 | 0 | Stripped `-R`; mapped `refund_gmv` to parent orders |
| UTC timestamps (ending in `Z`) | 102,224 | 0 | Converted UTC → Asia/Kolkata (IST) (Q11) |
| Inconsistent city names | 102,281 | 0 | Standardized to 4 city names |
| Missing `promo_code` | 280,899 | 0 | Filled NaN with `NO_PROMO` |
| **Final cleaned `DELIVERED` (16 wks)** | **340,249** | **319,394** | **Matches Q1** |

---

## Unit Economics by Hour Band (M2 — Post-Launch)
*Fixed night store cost = ₹2,300/store-night × 16 stores × 56 nights = ₹20,60,800 (including zero-order store-nights), allocated evenly across the 4 night bands.*

| Hour Band | Orders | Avg GMV (₹) | Net Rev (₹) | Rider Cost (₹) | CM Pre-Store (₹) | CM Net (₹) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **00:00–01:00** | 12,373 | 475.50 | 113.82 | 58.00 | 48.82 | **+7.18** |
| **01:00–02:00** | 8,866 | 473.85 | 113.28 | 58.00 | 48.28 | **-9.83** |
| **02:00–03:00** | 5,341 | 474.94 | 113.91 | 58.00 | 48.91 | **-47.55** |
| **03:00–04:00** | 2,985 | 477.46 | 114.24 | 58.00 | 49.24 | **-123.36** |
| **04:00–12:00** | 30,774 | 573.73 | 138.66 | 34.00 | 97.66 | **+97.66** |
| **12:00–18:00** | 50,004 | 577.20 | 139.41 | 34.00 | 98.41 | **+98.41** |
| **18:00–24:00** | 64,698 | 574.71 | 138.84 | 35.83 | 96.02 | **+96.02** |

---

## The 12 Business Questions (Q1–Q12)
| Question / Metric | Validated Result |
| :--- | :--- |
| **Q1.** Delivered orders (all 16 weeks, cleaned) | **319,394** |
| **Q2.** Net GMV by city since launch (ranked) | 1. Bengaluru `₹3,23,64,767.80` · 2. Mumbai `₹2,93,67,619.12` · 3. Gurugram `₹1,71,52,544.42` · 4. Hyderabad `₹1,69,45,219.39` |
| **Q3.** Night order share since launch | **16.89%** (29,565 / 175,041) |
| **Q4.** Average Order Value (GMV) | Day: **₹575.36** · Night: **₹475.10** |
| **Q5.** On-Time Delivery % | Day: **66.57%** · Night: **80.30%** |
| **Q6.** Contribution Margin per order | Day: **₹97.19** · Night: **₹-20.99** (net of ₹20,60,800 fixed store cost) |
| **Q7.** Most negative city (Night CM/order) | **Hyderabad (`₹-51.38`)** · Gurugram `₹-49.70` · Mumbai `₹-9.03` · Bengaluru `₹-1.40` |
| **Q8.** Night repeat rate (2+ orders) | **85.81%** (7,695 / 8,968 customers) |
| **Q9.** Refund rate (% of GMV) | Day: **1.83%** (`₹15,32,612.17`) · Night: **2.73%** (`₹3,84,163.36`) |
| **Q10.** Duplicate order rows removed | **1,133** |
| **Q11.** Raw rows with UTC timestamps | **102,224** |
| **Q12.** Free-delivery A/B lift | Control: **0.6550** orders/user · Free Delivery: **0.7524** orders/user → **+14.87% Lift** |

### City Break-Even & Store Utilization
| City | Night Orders | Orders / Store-Night | Gap to Break-Even (47.2) | Refund Rate (Night) |
| :--- | :---: | :---: | :---: | :---: |
| Bengaluru | 10,147 | 45.30 | -1.91 | 2.80% |
| Mumbai | 9,033 | 40.33 | -6.88 | 2.83% |
| Gurugram | 5,286 | 23.60 | -23.61 | 2.76% |
| Hyderabad | 5,099 | 22.76 | -24.45 | 2.40% |

---

## Free-Delivery Experiment Readout (M4)
- **Sample Ratio Mismatch (SRM):** Control `20,902` vs. Free Delivery `21,098` (`Chi² = 0.9147, p = 0.3389`) — balanced.
- **City Balance Check:** `p = 0.4925` — no city-level assignment bias.
- **Novelty Effect (Post-Launch Weeks 5–8):**

| Week | Control Orders | Free Delivery Orders | Ctrl / User | Treat / User | Lift % |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Week 5 | 1,690 | 1,878 | 0.0809 | 0.0890 | +10.09% |
| Week 6 | 1,715 | 1,949 | 0.0820 | 0.0924 | +12.59% |
| Week 7 | 1,728 | 1,867 | 0.0827 | 0.0885 | +7.04% |
| Week 8 | 1,770 | 1,795 | 0.0847 | 0.0851 | +0.47% |

---

## How to Run Locally
1. Clone this repository.
2. Open `01_data_exploration.ipynb` in Jupyter / VS Code (requires `pandas`, `numpy`, `scipy`).
3. Open `dashboard.pbix` in **Power BI Desktop** (Windows) to explore the interactive slicers and DAX measures.

*Source dataset: Zippto Night Owl Analytics (AI Open Round 2 release).*

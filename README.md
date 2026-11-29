# 🧸 Toy Store E-Commerce | Power BI Sales & Customer Journey Dashboard

![Dashboard Cover](screenshots/01-cover.png.jpeg)

> End-to-end Power BI analysis of a toy store e-commerce business: $1.94M in revenue tracked from 473K site visits down to 32K buyers, covering sales, products, refunds, marketing channels, and every step of the customer journey.

---

## 📌 Project Overview

An end-to-end business intelligence project built on a toy store e-commerce database
(website sessions, pageviews, orders, order items, products, and refunds, covering 2012 to 2015).

The goal was to turn raw web-traffic and order data into clear answers for a business owner:
how the store is performing, which products actually drive profit, and exactly where potential buyers are lost.

The dashboard has a custom toy-store design identity: a gradient background, 3D product imagery, and a branded cover with page navigation, proving that BI design and storytelling are part of the analysis, not decoration.

---

## 🎯 Business Questions

Every page of the dashboard answers one specific business question:

| Page | Question it answers |
|------|--------------------|
| Overview | How is the store performing overall? |
| Sales & Orders | How do revenue and orders change over time? |
| Customer Journey | Where do visitors drop off before buying? |
| Product Analysis | Which products drive profit, and which ones get refunded most? |

---

## 🗂️ Dataset

- **Source:** _[add the dataset source link here]_
- **Tables:** `website_sessions`, `website_pageviews`, `orders`, `order_items`, `products`, `refunds`
- **Period covered:** 2012 to 2015
- **Data model:** DAX calendar table (`DimDate`) with an active relationship to `orders`, marketing channel and device attribution handled with `TREATAS` from `website_sessions`, products related through `order_items`

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| Power BI Desktop | Dashboard design & data modeling |
| DAX | KPIs, funnel & attribution measures |
| Power Query | Data cleaning & transformation |
| SQL Server | Source database |

---

## 📊 Dashboard Tour

### Cover
![Cover](screenshots/01-cover.png.jpeg)

A branded landing page ("Toy Store: Sales Performance Dashboard") with navigation buttons to all four report pages.

### Page 1: Overview
![Overview](screenshots/02-overview.png.jpeg)

- **KPI cards:** Total Revenue **$1.94M**, Total Buyers **32K**, Total Visits **473K**, Refund Rate **5.36%**
- Revenue by product with a Top Seller crown: **The Original Mr. Fuzzy $1.21M**, The Forever Love Bear $347.70K, The Birthday Sugar Panda $229.26K, The Hudson River Mini Bear $150.49K
- Revenue by marketing channel (Google Ads dominates, ahead of Direct/Organic, Bing Ads, and Social Media Ads)
- Monthly revenue trend across the full 2012-2015 period

### Page 2: Sales & Orders
![Sales & Orders](screenshots/03-sales-orders.png.jpeg)

- **KPI cards:** Average Order Value **$60**, Items per Order **1.24**, Gross Margin **62.7%**, Conversion Rate **6.83%**
- Total orders by month, with clear seasonality (holiday peak in November-December)
- Orders by basket size (1 item vs 2 items)
- Gross profit by month, with a year slicer (2012-2015)

### Page 3: Customer Journey
![Customer Journey](screenshots/04-customer-journey.png.jpeg)

- **KPI cards:** Bounce Rate **44.76%**, Cart Abandonment Rate **65.97%**, Pages per Session **2.51**, Repeat Visitors **16.61%**
- Full conversion funnel: **Landing 473K → Products 261K → Cart 95K → Shipping 64K → Billing 52K → Thank You 32K (6.83%)**
- Drop-off % by step: the biggest single leak is **Products → Cart at 63.7%**
- Device breakdowns: mobile bounces at **53%** vs desktop **41%**, and mobile visitors view fewer pages per session (2.10 vs 2.70)
- Cart abandonment by marketing channel (roughly 64-66% across all channels)

### Page 4: Product Analysis
![Product Analysis](screenshots/05-product-analysis.png.jpeg)

- **KPI cards:** Units Sold **40K**, Cross-Sell Units **8K**, Cross-Sell Share **19.3%**, Refunded Items **2K**
- Profit by product: **The Original Mr. Fuzzy** leads with **$738.89K**
- Refund rate by product: **The Birthday Sugar Panda** highest at **6.04%**, The Hudson River Mini Bear lowest at **1.28%**
- Product mix by month (%) showing a stable catalog split all year

---

## 🧮 DAX Highlights

A dedicated measures table holds all explicit measures. Representative examples:

```dax
Total Revenue = SUM ( orders[price_usd] )

Conversion Rate = DIVIDE ( [Total Orders], [Total Sessions] )

Revenue by Channel =
CALCULATE (
    [Total Revenue],
    TREATAS ( VALUES ( website_sessions[website_session_id] ), orders[website_session_id] )
)
```

---

## 💡 Key Insights

- 📉 **The funnel is leaky:** only **6.83%** of 473K visits become buyers. The biggest single drop is **Products → Cart (63.7%)**, and **65.97%** of carts are abandoned overall.
- 📱 **Mobile underperforms:** mobile bounces at **53%** vs **41%** on desktop, with fewer pages per session (2.10 vs 2.70), pointing to a mobile experience problem.
- 🏆 **One product carries the business:** The Original Mr. Fuzzy generated **$1.21M** of the **$1.94M** total revenue and **$738.89K** in profit.
- ⚠️ **Refund red flag:** The Birthday Sugar Panda's **6.04%** refund rate is nearly 5x The Hudson River Mini Bear's **1.28%**.
- 🎯 **Google Ads drives the majority of revenue**, far ahead of Bing Ads and Social Media Ads.
- 🔗 **Cross-selling works:** **8K** of **40K** units sold (**19.3%**) come from cross-sell products.

---

## 📋 Recommendations

1. **Fix the mobile experience first**: it combines the highest bounce rate with the shallowest sessions.
2. **Reduce Products → Cart friction** (better product pages, pricing, reviews): a 63.7% drop-off at this step is the biggest recoverable revenue leak.
3. **Review The Birthday Sugar Panda**: investigate product quality, listing images, and description to explain its 6.04% refund rate.
4. **Expand cross-sell placements** around The Original Mr. Fuzzy, given the proven 19.3% cross-sell share.
5. **Invest in retention**: repeat visitors are only 16.61% of traffic, so email/loyalty campaigns have clear headroom.

---

## 📂 Project Structure

```text
Toy-Store-Ecommerce-PowerBI/
│
├── README.md
├── LICENSE
├── toy-store-dashboard.pbix        # open in Power BI Desktop
└── screenshots/
    ├── 01-cover.png
    ├── 02-overview.png
    ├── 03-sales-orders.png
    ├── 04-customer-journey.png
    └── 05-product-analysis.png
```

---

## 🚀 How to View

1. Download `toy-store-dashboard.pbix` from this repository.
2. Open it with **Power BI Desktop** (free from Microsoft).
3. Use the navigation buttons on the cover to move between pages.

---

## 👤 Author

**Youssef Amir**
- 💼 LinkedIn: [linkedin.com/in/youssefamir123](https://www.linkedin.com/in/youssefamir123)
- 🌐 Portfolio: [youssefamir2212.github.io](https://youssefamir2212.github.io/)

---

⭐ If you found this project useful, please give it a star!

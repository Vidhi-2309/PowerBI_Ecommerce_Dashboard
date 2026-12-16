# Indian E-commerce Sales Analysis Report

A Power BI analysis of 100,000 orders from January 2023 to August 2026.

## 1. Project overview

**Goal:** Build a five-page Power BI dashboard that shows how an Indian e-commerce business performs across customers, products, time and regions.

**Tools:** Power BI Desktop, Power Query, DAX.

**Dashboard pages:** Executive Overview, Customer Analysis, Product Analysis, Time Analysis, Regional Analysis.

## 2. Data

| Table | Rows | Description |
| --- | --- | --- |
| Orders | 100,000 | Sales, profit, status, payment method, channel, delivery and returns |
| Customers | 12,000 | Gender, age, state, city, segment, region |
| Products | 500 | Category, subcategory, brand, price segment |
| Date | 1,339 | Calendar table |
| Targets | 220 | Monthly sales target per region |

**Rules used in the analysis**
- Net Sales and Profit count **delivered orders only** (85,888 orders).
- Return Rate and Cancel Rate use all 100,000 orders.
- Age groups: 18-25, 26-35, 36-45, 46-55, 56-100.
- Region was rebuilt from State in Power Query, because the original Region column did not match the states.

## 3. Method

**Data model:** a star schema with Orders in the centre, linked to Date (by order date), Customers (by customer ID) and Products (by product ID). A Region table links Customers and Targets. All relationships are one-to-many with single-direction filtering.

**Core measures (DAX)**

```
Net Sales = CALCULATE(SUM(FACTOrders[NetSales]), FACTOrders[OrderStatus] = "Delivered")
Profit = CALCULATE(SUM(FACTOrders[Profit]), FACTOrders[OrderStatus] = "Delivered")
Profit Margin % = DIVIDE([Profit], [Net Sales])
Return Rate % = DIVIDE(CALCULATE(COUNTROWS(FACTOrders), FACTOrders[OrderStatus] = "Returned"), COUNTROWS(FACTOrders))
Sales LY = CALCULATE([Net Sales], SAMEPERIODLASTYEAR(DIMDate[Date]))
YoY Growth % = IF(HASONEVALUE(DIMDate[Year]), DIVIDE([Net Sales] - [Sales LY], [Sales LY]), BLANK())
Target Achievement % = DIVIDE([Net Sales], SUM(Targets[SalesTarget]))
```

## 4. Data quality notes

1. **Region did not match State.** The same state appeared under several regions, so Region was rebuilt from State.
2. **About 30% of orders are dated before the customer's signup date.** New customers were therefore counted from the first order date, not SignupDate.
3. **Targets are far below actual sales.** Total target is ₹400.9M against ₹811.75M of delivered sales, so achievement is above 200%. Treat target comparisons as illustrative.
4. **2026 stops at 31 August.** Year-on-year comparisons use the same months, not the full prior year.

## 5. Executive overview

| Metric | Value |
| --- | --- |
| Net Sales | ₹811.75M |
| Profit | ₹231.11M |
| Profit Margin | 28.5% |
| Total Orders | 100,000 |
| Delivered Orders | 85,888 |
| Customers (with a delivered order) | 11,986 |
| Average Order Value | ₹9,451 |
| Return Rate | 7.0% |
| Cancel Rate | 5.1% |

**Order status:** Delivered 85.9%, Returned 7.0%, Cancelled 5.1%, Pending 2.0%.

**Findings**
- Profit margin is almost the same everywhere, between 27.8% and 28.9% across categories, channels, regions and payment methods. Growth in sales will lift profit in proportion, but no segment is clearly more profitable than another.
- Average discount is 8.5% of gross sales.

## 6. Time analysis

| Year | Net Sales | Profit | Growth |
| --- | --- | --- | --- |
| 2023 | ₹217.7M | ₹62.5M | n/a |
| 2024 | ₹222.2M | ₹62.6M | +2.1% |
| 2025 | ₹218.6M | ₹62.2M | -1.6% |
| 2026 (Jan to Aug) | ₹153.3M | ₹43.8M | +4.6% vs Jan to Aug 2025 |

**Findings**
- Sales are flat over three full years, at about ₹218M to ₹222M a year.
- The 2026 total looks like a drop only because it covers eight months. Against the same eight months of 2025 (₹146.6M), 2026 is up 4.6%.
- Quarterly sales (all years combined): Q1 ₹217.7M, Q2 ₹219.2M, Q3 ₹207.9M, Q4 ₹167.0M. Q4 is lower because 2026 has no Q4 yet.
- Weekday sales are even. Saturday is highest (₹120.6M) and Wednesday lowest (₹108.9M), about 10% apart.
- There is no strong seasonality. Monthly sales across 2023 to 2025 stay between ₹50M and ₹59M, and October is the highest at ₹59.0M.

## 7. Product analysis

| Category | Net Sales | Share |
| --- | --- | --- |
| Electronics | ₹382.3M | 47.1% |
| Home & Kitchen | ₹141.4M | 17.4% |
| Sports | ₹105.0M | 12.9% |
| Fashion | ₹96.9M | 11.9% |
| Beauty | ₹43.3M | 5.3% |
| Books | ₹27.5M | 3.4% |
| Grocery | ₹15.4M | 1.9% |

**Top subcategories:** Tablet ₹79.1M, Mobile ₹75.6M, Laptop ₹75.4M, Monitor ₹67.0M, Headphones ₹60.0M.

**Top brands:** Dell ₹118.4M (14.6%), boAt ₹63.6M, Acer ₹58.7M, Samsung ₹57.8M, OnePlus ₹45.4M.

**Top products:** Dell Mobile 473 (₹29.1M), Samsung Tablet 288 (₹27.5M), Acer Laptop 300 (₹22.2M).

**Price segment:** Mid-Range 44.5%, Budget 37.8%, Premium 17.7%.

**Returns**
- Return rate is similar in every category, from 6.7% to 7.4%.
- Reasons are evenly split at about 20% each: Changed Mind, Quality Issue, Wrong Product, Late Delivery, Damaged.

**Findings**
- Electronics generates nearly half of all sales, so the business depends heavily on one category.
- Quality Issue, Wrong Product, Late Delivery and Damaged together make up about 80% of returns. These are operational causes the business can fix.

## 8. Customer analysis

| Age group | Net Sales | Customers |
| --- | --- | --- |
| 18-25 | ₹216.2M | 3,179 |
| 26-35 | ₹310.8M | 4,598 |
| 36-45 | ₹214.6M | 3,198 |
| 46-55 | ₹62.6M | 897 |
| 56-100 | ₹7.5M | 114 |

| Segment | Net Sales | Share |
| --- | --- | --- |
| Consumer | ₹445.3M | 54.9% |
| Small Business | ₹164.8M | 20.3% |
| Corporate | ₹121.4M | 14.9% |
| Student | ₹80.3M | 9.9% |

**Other measures**
- Gender split: Male 49%, Female 49%, Other 2%.
- Sales per customer: about ₹67.7K.
- Orders per customer: 7.2 on average.
- Repeat customers: 99.4% (97.7% placed 3 or more orders).

**Findings**
- The 26-35 group is the biggest, with 38% of sales. Ages 18 to 45 together account for about 91% of sales.
- Customers over 45 are few, at 8.4% of sales.
- The repeat rate is near 100%, which is unusually high for real e-commerce data. It reflects how this practice dataset was generated, so it is not a useful signal here.

## 9. Channel and payment

| Channel | Net Sales | Share |
| --- | --- | --- |
| Mobile App | ₹394.1M | 48.5% |
| Website | ₹254.1M | 31.3% |
| Marketplace | ₹163.6M | 20.2% |

| Payment method | Share of sales |
| --- | --- |
| UPI | 38.2% |
| Credit Card | 21.6% |
| Debit Card | 16.3% |
| Cash on Delivery | 9.9% |
| Net Banking | 8.1% |
| Wallet | 6.0% |

**Finding:** Nearly half of sales come through the mobile app, and UPI is the leading payment method.

## 10. Regional analysis

Regions use the state-based mapping from Power Query.

| Region | Net Sales | Share | Target | Achievement |
| --- | --- | --- | --- | --- |
| North | ₹263.9M | 32.5% | ₹79.7M | 331% |
| South | ₹203.3M | 25.0% | ₹98.1M | 207% |
| West | ₹153.8M | 18.9% | ₹106.7M | 144% |
| East | ₹124.0M | 15.3% | ₹62.1M | 200% |
| Central | ₹66.8M | 8.2% | ₹54.3M | 123% |

**Top states:** Uttar Pradesh ₹102.1M, Maharashtra ₹87.4M, Madhya Pradesh ₹66.8M, Gujarat ₹66.4M, Tamil Nadu ₹64.0M.

**Top cities:** Vadodara ₹25.1M, Mumbai ₹24.5M, Gwalior ₹24.0M, Chennai ₹23.1M, Bhubaneswar ₹22.9M.

**Delivery:** Average delivery takes 8.5 days. All six couriers (Blue Dart, DTDC, Delhivery, Ecom Express, Ekart, XpressBees) are within 0.1 days of each other.

**Findings**
- North leads with a third of sales, and Uttar Pradesh is the top state.
- Targets were not set using this state mapping, so achievement figures are only a rough guide.
- Delivery takes more than a week, and no courier performs better than another.

## 11. Key insights

1. Net Sales are ₹811.75M with a 28.5% margin, and margin barely changes by category, channel or region.
2. Sales have been flat for three years (about ₹218M to ₹222M a year). The first 8 months of 2026 are up 4.6% on the same months of 2025.
3. Electronics is 47% of sales, and Dell is the top brand.
4. Mobile App brings 48.5% of sales, and UPI is the top payment method at 38.2%.
5. Customers aged 26 to 35 are the largest group, and 18 to 45 makes up about 91% of sales.
6. North is the strongest region, and Uttar Pradesh the top state.
7. About 7% of orders are returned, and about 80% of those returns have a fixable cause (quality, wrong product, delivery or damage).

## 12. Recommendations

1. **Reduce dependence on Electronics.** Grow Home & Kitchen, Sports and Fashion with targeted promotions.
2. **Cut returns.** Check product quality, order picking and packaging, and delivery times, since these cause most returns.
3. **Speed up delivery.** An 8.5-day average is slow, so review courier contracts and shipping routes.
4. **Invest in the mobile app.** It already brings the most sales, so improve its checkout and offers.
5. **Reach older customers.** Only 8.4% of sales come from customers over 45, so test campaigns for that group.
6. **Revisit targets.** Set targets from past sales and by category, so that achievement figures mean something.

## 13. Limitations

- The data is synthetic, so patterns such as even weekday sales, near-equal margins and a 99% repeat rate may not reflect a real business.
- Targets exist only by month and region, so they cannot be broken down by category or state.
- Pending (2.0%) and Cancelled (5.1%) orders are left out of sales and profit.

## 14. Repository contents

```
powerbi-ecommerce-dashboard/
├── ecommerce-dashboard.pdf
├── dashboard/    Power BI file (.pbix)
├── data/         CSV files
├── screenshots/  page images
├── report.md     this report
└── README.md
```
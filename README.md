# Website Traffic Analysis Dashboard (Power BI)

An interactive Power BI dashboard analyzing Google Analytics 4 (GA4) website traffic, user engagement, channel performance, and peak hourly trends (April 6, 2024 – May 3, 2024).

![Dashboard Preview](dashboard_preview.png)

## Key Metrics
- **Total Sessions:** 162,895
- **Total Users:** 133,440
- **Overall Engagement Rate:** 55.3%
- **Overall Bounce Rate:** 44.7%
- **Total Events:** 770,911

## Key Business Insights
- **Top Traffic Driver:** **Organic Social** generates the highest volume (**60,627 sessions**, ~37% of all traffic), followed by **Direct** (37,203) and **Organic Search** (33,372).
- **Highest Quality Engagement:** **Referral** traffic delivers the strongest combination of volume and engagement (**66.6% engagement rate**, **92.7s** average engagement time), while **Organic Video** achieves the highest engagement rate overall (**77.3%**).
- **Tracking & Bounce Opportunities:** **Unassigned** traffic shows a **99.3% bounce rate**, indicating untagged campaign URLs (missing UTM parameters) that require tracking cleanup.
- **Peak Activity Windows:** Traffic peaks between **7:00 PM and 10:00 PM (Hours 19–22)**, with April 17, 2024 recording the highest daily volume (**7,659 sessions**).

## Tools & Techniques
- **Power Query:** Header promotion, data type standardization, and string extraction (`Date` and `Hour` from `YYYYMMDDHH` timestamps).
- **DAX:** Custom measures for `Total Sessions`, `Total Users`, `Engagement Rate`, `Bounce Rate`, `Avg Engagement Time`, and `Events per Session`.
- **Power BI Visuals:** KPI cards, daily trend line chart, channel comparison bar chart, hourly distribution column chart, summary matrix, and interactive slicers.

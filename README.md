# PhonePe Pulse Data Analysis - Power BI Dashboard

This project is an interactive Power BI dashboard built using the PhonePe Pulse dataset to analyze digital payment trends, user adoption, and top-performing states and districts in India.

## Dashboard Pages

1. **Overview**
   - Displays total transaction amount (121.41T) and total transaction count (72bn).
   - Shows transaction breakdown by payment type (Peer-to-Peer, Merchant payments, Recharge and bill payments, etc.).
   - Tracks year-wise transaction growth and state-wise performance.

2. **User Analysis**
   - Tracks total registered users (3bn) and app opens across India.
   - Analyzes user distribution by mobile device brands and regional engagement.

3. **Geographic and Top Performers**
   - Highlights the top 10 districts by transaction count, transaction amount, and registered users.

## Dataset and Tools Used
- **Tool:** Microsoft Power BI Desktop
- **Tables:** `aggregated_transaction`, `aggregated_user`, `map_transaction`, `map_user`, `top_transaction`, and `top_user` connected with `States_Lookup` and `Years_Lookup`.
- **Filters:** Interactive Year and States slicers across all three pages.

## How to View the Dashboard
1. Download the `PhonePe_Analysis.pbix` file from this repository.
2. Open it in Microsoft Power BI Desktop.
3. Use the Year and States dropdown filters on each page to explore the data.

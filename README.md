# Customer Segmentation for Online Retail

> Behavioral clustering of 4 customer segments from a UK-based online retailer — enabling targeted marketing, B2B channel strategy, and reactivation campaigns.

*Leia em [Português](README.pt-BR.md)*

## Summary

An online retailer needed to understand customer purchasing behavior across 540k transactions. Using RFM-derived features and K-Means (k=4), we identified four distinct segments: wholesale/reseller buyers, frequent and diverse shoppers, low-value occasional customers, and mono-product rare buyers. Each segment received tailored business recommendations — demonstrating end-to-end data science from raw transactional data to actionable strategy.

**Stack:** Python · pandas · numpy · scikit-learn · matplotlib · seaborn · scipy  
**Case type:** Customer segmentation (unsupervised clustering) with business recommendations

## Problem

An online retail company needs to understand how different customers behave to stop treating all buyers the same way. Generic marketing wastes budget and misses retention opportunities. Understanding purchase patterns enables targeted actions that increase lifetime value, reactivate dormant customers, and strengthen relationships with top buyers.

## Approach

- Cleaned 540k raw transactional records: removed cancellations (Invoice prefix `C`), accounting adjustments (`A`), and non-product stock codes (`POST`, `DOT`, `AMAZONFEE`, etc.)
- Engineered RFM-based behavioral features per customer: Recency, Frequency, Monetary, Lifetime, average purchase interval, number of unique SKUs, total items, SKU entropy (purchase diversity), top-SKU ratio (product loyalty), average price, and median price
- Removed outliers and customers with null `CustomerID` — assigning artificial IDs would distort RFM metrics (frequency=1, lifetime=0)
- Scaled all features with `StandardScaler` (required for K-Means distance calculations)
- Selected k=4 via Elbow Method + Silhouette Score; justified as the best trade-off between model quality and interpretability

## Segments & Recommendations

**Cluster 0 — Frequent & Diverse Buyers**  
High variety (~110 unique SKUs), multiple purchases (avg 6.7 invoices), long customer lifetime (242 days), moderate-to-high spend (£2,188 total). Consistent, loyal, exploratory shoppers.
- Upsell to premium items (tendency to experiment justifies exposure)
- Loyalty program based on recurrence (these customers value recognition and tend to increase average ticket)
- Automated post-purchase emails with personalized offers (increase engagement and ticket)

**Cluster 1 — Low-Value Customers**  
Low variety (24 SKUs), low volume, few purchases (avg 1.7 invoices), low spend (£367), inactive for ~133 days, short lifetime (43 days). Occasional, non-returning buyers.
- Return coupon with aggressive offer (to bring them back)
- Push entry-level / bestseller products (goal is to convert to a second purchase)

**Cluster 2 — Wholesale / Resellers**  
Very high volume (54k+ items), highest spend (£35,899 avg), enormous variety (978 SKUs), extremely high frequency (88 invoices avg, interval of ~0.3 days), very low avg price (£1.10 — wholesale pattern). These are likely B2B resellers.
- Exclusive B2B channel (avoids competition with regular consumers)
- Automated replenishment (high-frequency buying pattern supports it)
- High-turnover product suggestions (greater liquidity)
- Dedicated wholesale line with differentiated pricing and bulk packaging

**Cluster 3 — Mono-Product, Rare Buyers**  
Very low variety (2.4 SKUs), low spend (£121), high avg unit price (£17.50), very low frequency (1.15 invoices), long inactivity (218 days avg), large average interval between purchases (225 days). They buy specific, expensive items rarely.
- Campaigns centered on the preferred item (increase frequency on that specific item)
- "Repurchase with discount" campaigns (increase frequency)

## Dataset

> [REVISAR: confirmar link público do dataset — provavelmente UCI Machine Learning Repository ou Kaggle "Online Retail"]

Online Retail dataset — UK-based non-store online retailer, transactions from 01/12/2010 to 09/12/2011. ~540k records covering 8 features: invoice number, product code, description, quantity, invoice date, unit price, customer ID, and country.

## Notebook

Full analysis with all charts, feature engineering decisions, and step-by-step clustering in `notebook.ipynb`.

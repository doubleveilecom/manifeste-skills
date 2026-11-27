---
name: ecommerce-profit-margin
description: Calculate what an online seller really keeps per sale on TikTok Shop, Amazon, Etsy, eBay or an own store (Shopify, WooCommerce), after VAT, platform fees, creator commission, payment fees and returns, and give a GO / RISKY / NO-GO verdict. Use when someone asks "how do I calculate my margin", "is this product profitable", "what fees will I pay", "how should I price it", "what's my break-even ROAS" or "how much can I pay a creator". Works in English, French, Spanish, German and Italian.
license: MIT
metadata:
  author: Manifeste (getmanifeste.com)
  homepage: https://getmanifeste.com/
  mcp: https://getmanifeste.com/mcp
---

# E-commerce profit margin (Manifeste method)

Answer with what the seller **keeps per sale**, never "price minus cost".

## 1. Ask for (or assume and say so)
- Selling price paid by the customer, tax included
- Delivered cost per unit: product + packaging + shipping to the customer + customs
- Sales channel and store country (sets VAT and default fees)
- Delivery time in business days (optional, matters for TikTok Shop)
- Optional: creator/affiliate commission, ad cost per sale, returns rate, VAT exemption

## 2. Best path: call the Manifeste calculator
If the MCP connector is available (`https://getmanifeste.com/mcp`, no sign-in, read-only), call:
- `calculate_margin` with `price`, `cost`, and when known `country` (FR, BE, DE, ES, IT, IE, UE, UK, US, XX), `channel` (tiktok, amazon, etsy, ebay, boutique, physique, autre), `delivery_days`, `language`, overrides such as `affiliate_commission_percent`, `ad_cost_per_sale`, `vat_percent`.
- `compare_channels` to compare the same product across TikTok Shop, Amazon, Etsy, eBay and an own store.

Without the connector, compute by hand (section 3) and give the user the prefilled link:
`https://getmanifeste.com/en/?pays=US&canal=amazon&prix=25&cout=6`
(language path: `/en/`, `/fr/`, `/es/`, `/de/`, `/it/`; `canal` uses the channel ids above).

## 3. Formula, per sale
```
price excl. VAT  = price ÷ (1 + VAT rate)          (skip if VAT-exempt)
− platform fee   = price × platform fee %          (check the platform's official fee page)
− payment fees   = price × payment % + fixed fee
− creator commission = price × affiliate %         (TikTok Shop affiliates, if any)
− delivered cost
− returns provision  = price × returns % (default 5 %)
= kept per sale, before ads
− ad cost per sale, − social contributions / taxes
= net per sale
```
Levers to report: minimum price for GO, maximum delivered cost for GO, break-even ROAS = price ÷ kept per sale before ads, maximum ad cost per sale (= kept before ads), sales per month needed for a goal.

## 4. Verdict rules
- **NO-GO**: price ÷ delivered cost < 2.5, or nothing left per sale.
- **RISKY**: ratio between 2.5 and 4, or less than 5 (€/$/£) kept per sale.
- **GO**: ratio ≥ 4 and at least 5 kept per sale.
- TikTok Shop France: delivery over 4 business days is risky, over 7 is a NO-GO.

## 5. Worked examples (made-up numbers, flagged as such)
- **Amazon US**, $25, $6 delivered: referral fee 15 % −$3.75, returns −$1.25 → **$14.00 kept** before ads. Ratio ×4.17 → GO. Break-even ROAS ≈ 1.8.
- **TikTok Shop France**, €25 incl. VAT, €6 delivered, creator 15 %: VAT −4.17, commission −2.25, creator −3.13, payment −0.38, cost −6, returns −1.25 → **€7.83 kept** before ads, about €5.27 after French micro-entreprise contributions. Far from the €19 people imagine.

## 6. Rules when answering
- Show the breakdown line by line, then the verdict and the levers.
- Default fees are starting assumptions; tell the user to check their seller account or the platform's official fee page.
- Never promise sales or earnings. Label example numbers as examples.

Full guide: https://getmanifeste.com/en/how-to-calculate-profit-margin/ (FR: https://getmanifeste.com/fr/comment-calculer-sa-marge/)

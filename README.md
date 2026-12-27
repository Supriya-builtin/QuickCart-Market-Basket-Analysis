# QuickCart Market Basket Analysis (UNLOX Minor Project 8)

Market Basket Analysis project built in Google Colab using Python and `mlxtend` to uncover co-purchasing patterns, evaluate association rules (**Support, Confidence, Lift**), flag the low-support/high-lift trap, and recommend practical bundling, cross-selling, and shelf-placement strategies.

---

## Data Scope & Note
This analysis starts from the provided pre-computed **`frequent_itemsets.csv`** (`256` itemsets) because the raw order-level transaction CSV was not included in the project bundle. As a result, `TransactionEncoder`, `Apriori`, and `FP-Growth` were documented conceptually rather than re-mined from raw baskets, and association rules were generated directly from the parsed `frozenset` itemsets.

---

## Key Objectives
1. Analyze customer purchasing patterns using Market Basket Analysis.
2. Identify products frequently purchased together.
3. Compare Apriori and FP-Growth concepts for frequent itemset mining.
4. Compute and evaluate **Support**, **Confidence**, and **Lift**.
5. Generate actionable product recommendations from reliable rules.
6. Propose bundling, cross-selling, and shelf-placement strategies.

---

## Tech Stack
* **Language:** Python 3
* **Environment:** Google Colab
* **Libraries:** `pandas`, `mlxtend`, `matplotlib`, `ast`

---

## Workflow
1. **Setup:** Install `mlxtend` and suppress noisy Jupyter `DeprecationWarning` logs.
2. **Step 1 — Load & Inspect:** Load `frequent_itemsets.csv` `(256, 2)` and verify support values and `frozenset` formatting.
3. **Step 2 — Association Rules:** Parse `itemsets` back into `frozenset` objects and generate rules with `lift >= 1.0` (**980 rules**).
4. **Step 3 — Filter Reliable Rules:** Filter to `support >= 0.05`, `confidence >= 0.50`, and `lift > 1.0` (**32 reliable rules**).
5. **Step 4 — Visualize & Export:** Plot Support vs. Lift to contrast the high-lift trap against reliable rules, and export `reliable_rules_mp8.csv`.

---

## Key Findings
* **High-Lift Trap Identified:** Extreme lift rules (up to **~26.9×**) occur at very low support (**~0.0206–0.0292**), representing rare co-occurrences (e.g., *Hand Sanitizer + Instant Coffee → Face Wash + Choco Cookies*) that should be audited rather than blindly promoted.
* **32 Reliable Rules:** Filtering isolates practical rules clustering around **3.5–5× lift** with strong basket coverage.
* **Core Anchor Pairs:**
  * **Staple Anchor:** `Toned Milk 1L` ↔ `White Bread 400g` — **Support:** `0.2384` | **Confidence:** `~93.6–93.9%` | **Lift:** `~3.69`
  * **Snack & Beverage Anchor:** `Cola 750ml` → `Potato Chips 90g` — **Support:** `0.1974` | **Confidence:** `91.2%` | **Lift:** `4.18`

---

## Business Recommendations
* **Cross-Selling & Checkout Prompts:** Trigger add-on suggestions between `Toned Milk 1L` / `White Bread 400g` and `Cola 750ml` / `Potato Chips 90g`.
* **Product Bundling:** Create combo tags around the two core anchors and their high-confidence 3-item variants (including `Toor Dal 1kg` where applicable).
* **Shelf & App Placement:** Place bread/milk and cola/chips adjacently in dark stores and quick-commerce app carousels; keep low-support high-lift rules for data/order-type auditing instead of homepage promos.

---

## Files in This Repository
* `QuickCart_Market_Basket_MP8_Supriya_S_EC26B1048.ipynb` — Complete Colab notebook
* `frequent_itemsets.csv` — Input pre-computed frequent itemsets `(256, 2)`
* `reliable_rules_mp8.csv` — Exported filtered association rules `(32 rows)`
* `scatter plot for mp8.jpg` — Support vs. Lift visualization

---

## Author
**Supriya S** (`EC26B1048`)  
B.Tech Electronics and Communication Engineering, NIT Puducherry  
UNLOX Academy — Data Science & Data Analytics (Minor Project 8)

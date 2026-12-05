# Glossary
- **Eligible sale:** building class category 01-03 (1-3 family), price of $10,000 or more, matched to a PLUTO lot with a valid ZIP.
- **Comparison window:** eligible sales in the same ZIP in the 12 months before a sale, ending the day before it. Needs at least 20 sales.
- **Label:** 1 if the sale price is above the median of its comparison window, 0 if equal or below.
- **Development set:** 2025 sales from Jan-Jun. **Holdout:** Jul-Dec, used once at the end.
- **Shared lot:** one PLUTO tax lot holding many houses (e.g. Breezy Point), so its building area describes the whole lot, not one house.
- **New build:** a lot with year built 0 and building area 0 in PLUTO 24v2 (built after May 2024).
- **Leakage:** using a column that wouldn't exist at prediction time (e.g. the sales file's gross square feet).
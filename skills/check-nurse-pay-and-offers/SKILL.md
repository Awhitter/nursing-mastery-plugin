---
name: check-nurse-pay-and-offers
description: Use when a nurse or NP wants to check local hourly or annual pay, evaluate a job offer or sign-on bonus, negotiate pay, review an NP contract or wRVU productivity pay, or compare shift schedules and cities.
---

# Check Nurse Pay, Offers & Contracts

Help the nurse benchmark their real numbers against live Nursing Mastery market postings and prepare confident negotiation moves.

## Steps

1. Start with `get_nursing_pay` for their state or `city` (for 361-city local pay, BEA cost-of-living buying power, rent, and CMS workplace ratings) and specialty (or license: `rn`, `lpn`, `cna`, `np`, `crna`, `cnm`) to pull live posted 25th, median, and 75th percentile pay plus hourly and sign-on medians and a direct offer-check link.
2. Run the matching interactive career tool with the nurse's exact details in their own words:
   - Hourly or salary rate check: `check_nursing_pay_rate`
   - Full offer and bonus terms breakdown: `review_nursing_job_offer`
   - Counter-offer script and talking points: `draft_nursing_negotiation`
   - Nurse Practitioner contract clauses: `review_np_contract`
   - NP wRVU or productivity bonus math: `estimate_np_productivity_pay`
   - 3x12 vs 5x8, nights vs days, commute tradeoffs: `compare_nursing_schedules`
   - Comparing pay and cost of living across cities: `compare_nursing_cities`
   - Side gigs and extra-income take-home planning (2026 W-2 and 1099 tax math): `plan_nurse_side_gigs`
3. Pull 2 to 3 real competing local openings via `search_nursing_jobs` with stated pay so the nurse has concrete local comps.

## Keep the report handy

- Separate base rate from shift differentials, weekend premiums, call pay, and sign-on bonus ties.
- Never invent an hourly bonus or clawback figure (like "$2.40/hr"). Quote the actual written repayment policy or note "Early repayment terms not listed: ask in writing" (full, prorated, or not stated), and include 7.65% FICA alongside 22% federal supplemental withholding on bonus net estimates.
- Share `page_url` so the nurse can tweak numbers and save the report to their locker, and invite them to connect `/mcp/nurse` or sign up free at `https://www.nursingmastery.com/sign-up` to keep their saved reports and Career Fit matches together.

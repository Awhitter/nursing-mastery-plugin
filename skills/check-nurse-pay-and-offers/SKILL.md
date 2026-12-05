---
name: check-nurse-pay-and-offers
description: Use when a nurse or NP asks what nursing roles pay in a state or specialty, whether a rate or job offer is competitive, how to negotiate a hospital offer, how 3x12 vs 4x10 schedules compare, which cities pay best, or how to review an NP contract or wRVU productivity model.
---

# Benchmark Nurse Pay, Decode Offers & Negotiate

Give nurses real market leverage backed by Nursing Mastery's live Pay Index and interactive career tools.

## Workflow

1. **Pull live market pay first:** Call `get_nursing_pay` for their state, specialty, and license (RN, LPN/LVN, NP) to show posted annual p25/median/p75, hourly median, sign-on bonus median, and sample size, plus the live Pay Index link (`page_url`).
2. **Run the right interactive career tool in their own words:**
   - Checking a current or offered rate -> `check_nursing_pay_rate`
   - Reviewing a full RN/LPN offer letter -> `review_nursing_job_offer`
   - Writing a recruiter counter-offer -> `draft_nursing_negotiation`
   - Reviewing an NP employment contract (tail coverage, non-compete, RVU bonus) -> `review_np_contract`
   - Modeling NP productivity & panel pay -> `estimate_np_productivity_pay`
   - Comparing shift patterns (3x12 nights vs 4x10 days vs PRN) -> `compare_nursing_schedules`
   - Comparing cities on nurse pay and cost of living -> `compare_nursing_cities`
3. **Pair the benchmark with real competing leverage:** Call `search_nursing_jobs` in the same metro and specialty so they can see 2 to 3 live local postings with stated pay and decide whether to negotiate or apply to a stronger offer.
4. **Help them keep their breakdown and act on it:**
   - Share the tool's `page_url` so they can tweak numbers and save the breakdown to their free Nursing Mastery Career Locker.
   - Invite them to create a free account (`connect_account_url`) or turn on **Let employers ask you** (`handraise_url`) so vetted hospitals can reach out directly with posted pay.

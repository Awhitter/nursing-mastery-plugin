---
name: check-nurse-pay-and-offers
description: Use when a nurse or NP asks what a role pays, whether a rate or offer is fair, how to negotiate, what an NP contract or productivity (wRVU) plan really pays, or how two schedules, cities or side jobs compare on money.
---

# Check pay, offers and contracts

The nurse is about to say yes or no to money. They need to know where their number sits against what employers are posting right now, what in the offer could cost them later, and what to ask for.

## Start with the market

Call `get_nursing_pay` with a `state` and either a `specialty` as nurses say it ("ICU", "Med Surg") or a `license` (`rn`, `lpn`, `cna`, `np`, `crna` or `cnm`). The index splits pay one way at a time, so send one of the two and never both. A `city` takes only a `license`; for a specialty, ask by `state`.

How to read it:

- `annual` gives `p25`, `median` and `p75` from the `postings` that state annual pay. `hourly_median` rests on a separate set (`hourly_postings`), so the two will not always line up; give each with its own count. When `hourly_median` is `null`, say postings in that scope do not state enough hourly pay. If you divide an annual figure by 2,080 to compare, say that the arithmetic is yours.
- `basis` says what the figures are; say it alongside them. This is pay stated on current postings, not a salary survey, and `as_of` is its date.
- A city answer gives a median only (`p25` and `p75` are `null`) and adds `cost_of_living` (the `rpp_index`, where 100 is the US average) and `workplace_quality` (average CMS stars and the `magnet_count` among local hiring hospitals).
- `page_url` is the pay page to share. `offer_check_url` opens the offer review on the site.

## Then the nurse's own numbers

These tools read the situation from `message`. Give them everything the nurse said in their words: role, state, unit, shift, base rate, differentials, bonus and its repayment terms, hours. Each asks for a missing number instead of inventing one.

- One rate, fair or not: `check_nursing_pay_rate`
- A whole offer, with bonus and commitment terms: `review_nursing_job_offer` (also takes `state`, `city`, `specialty` and `license` so it can set the offer against posted pay)
- What to say back: `draft_nursing_negotiation`
- An NP employment agreement: `review_np_contract` (paste the contract into `agreement_text`)
- NP productivity pay: `estimate_np_productivity_pay` needs the wRVU rate and volume, or visits per day
- 3x12s against 5x8s, nights against days, a longer commute: `compare_nursing_schedules` works best with hours per week and the rate for each option
- Two cities: `compare_nursing_cities` works best with the pay in each and hours per week

Extra income beside the main job is `plan_nurse_side_gigs`, and it works differently. It takes numbers, not a `message`: `license`, `base_hourly_rate`, `extra_hours_per_week`, `target_monthly_extra`, `years_experience` and `state`. Anything left out falls back to a default (an RN at $52 an hour with six spare hours a week), so ask the nurse for their rate and hours first, and say which figures were assumed.

To give the nurse something concrete to point to, call `search_nursing_jobs` for the same area and specialty with `pay_listed` true and show two or three competing postings.

## What to get right

Keep base pay apart from differentials, call pay and bonuses; an offer can look strong on the total and weak on the base. A sign-on bonus is only as good as its repayment terms: quote what the offer says about leaving early, and when it says nothing, tell the nurse to get it in writing before signing. Do not put a dollar figure on a term the nurse did not give you. A bonus has tax withheld at the supplemental rate, so the paycheck is smaller than the headline.

When the offer review can set the offer against posted pay it returns a `market_benchmark`; lead with it. The offer review writes a full report, often in 20 to 40 seconds and sometimes over a minute. Each tool returns a `page_url` where the nurse can change the numbers and run it again.

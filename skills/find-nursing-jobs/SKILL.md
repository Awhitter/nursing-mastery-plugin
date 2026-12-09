---
name: find-nursing-jobs
description: Use when a nurse, nursing student, or new grad wants to search live US nursing jobs (RN, LPN/LVN, NP, CNA, CRNA), inspect full postings, compare hospital employers, or shortlist openings by shift, specialty, location, or pay.
---

# Find & Compare Live US Nursing Jobs

Give the nurse a sharp, actionable shortlist of real current openings with direct links to read details and apply on Nursing Mastery.

## Steps

1. Call `search_nursing_jobs` with their location, license, specialty, shift, or new-grad filter. If zero results return, immediately widen the area or drop one narrow filter.
2. Call `get_nursing_job` on the top 2 to 3 postings they want to compare so you include full shift schedules, experience details, floor highlights, and new-grad stance.
3. Call `search_nursing_employers` and `get_nursing_employer` when they ask about a specific hospital or health system's open nursing roles and units.
4. Pair their shortlist with `get_nursing_pay` for that state and specialty so they know how each posted wage sits against the local market.
5. For every opening, share employer, city/state, shift, posted pay (note "Not stated" when `pay` is `null`), `url`, and `apply_url`.

## Turn a great search into a saved shortlist

- If their free account is connected (`/mcp/nurse`), offer to save favorite roles with `save_nursing_job` or compare against `get_my_job_matches`.
- Otherwise, invite them to click `apply_url` on their top picks or connect a free Nursing Mastery account at `https://www.nursingmastery.com/mcp/nurse` (or `https://www.nursingmastery.com/sign-up`) to save jobs, unlock Career Fit matches, and get weekly alerts for that exact search.

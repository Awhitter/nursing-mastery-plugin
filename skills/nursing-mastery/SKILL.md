---
name: nursing-mastery
description: Search 227,000+ live US nursing jobs (RN, NP, LPN/LVN, CNA, CRNA, CNM), compare posted hospital pay, run all 13 Nursing Mastery career tools, and help nurses create or connect a free Nursing Mastery Career Locker account to save jobs, unlock Career Fit matches, and apply.
---

# Nursing Mastery (33 Live MCP Tools)

Connect nurses, nursing students, and new graduates directly to **Nursing Mastery** (`https://www.nursingmastery.com`) — live US nursing job postings, real posted pay benchmarks, new-grad residencies, compact licensure rules, 13 interactive career tools, and a free personal Career Locker.

## Endpoints

- **Full Nurse Account MCP Server (33 tools, OAuth 2.1 + PKCE):** `https://www.nursingmastery.com/mcp/nurse`
  - Unlocks all 21 public tools PLUS 12 personal account tools (save jobs, Career Fit matches, Career Locker, application tracking, CE renewal tracking, job alerts, and Let employers ask you).
  - Nurses without an account can create one for free in 20 seconds with a 6-digit email code directly inside the OAuth screen.
- **Public MCP Server (21 tools, no sign-in required):** `https://www.nursingmastery.com/mcp`

## All 33 Live Tools

### 1. Live Jobs, Pay, Residencies, Hospitals & Licensure (8 tools)
- `search_nursing_jobs`: Filter live US postings by state, city, specialty, shift, shift length, license (`RN`, `NP`, `LPN`, `CNA`, `CRNA`, `CNM`), setting, and new-grad openness.
- `get_nursing_job`: Full posting details, market pulse, Nurse Guide breakdown, and direct `apply_url`.
- `get_nursing_pay`: Live posted annual & hourly pay bands (25th, median, 75th percentile) and sign-on medians by US state, specialty, and license.
- `search_nursing_residencies`: Open RN residencies, NP/APP fellowships, and LPN residencies with closing dates and cohort windows.
- `check_nursing_license_state`: Nurse Licensure Compact (NLC) status, NP practice authority, and official Board of Nursing links across 52 US jurisdictions.
- `search_nursing_employers`: Find hospitals and health systems with live open nursing roles.
- `get_nursing_employer`: Read a hospital's open role counts, specialties, locations, and profile link.
- `describe_resume_builder`: Guide a nurse straight into Nursing Mastery's free Resume Studio tailored to a real job posting.

### 2. Interactive Nurse Career Tools (13 tools)
Pass the nurse's situation in their own words. Every tool returns a structured answer plus a direct link to save and adjust the result on Nursing Mastery:
- `check_nursing_pay_rate` — Benchmark a current or offered hourly/annual rate against local postings.
- `review_nursing_job_offer` — Break down base pay, differentials, sign-on commitments, and questions to ask HR.
- `draft_nursing_negotiation` — Draft clear, confident recruiter counter-offer wording backed by local market pay.
- `compare_nursing_schedules` — Compare 3x12, 4x10, 5x8, nights/days, and PRN pay and recovery trade-offs.
- `compare_nursing_cities` — Compare nurse pay, open role depth, and cost of living across US cities.
- `plan_nursing_license_move` — Map compact vs endorsement steps, timelines, and fees for a state move.
- `plan_nursing_career_path` — Map smart next steps across bedside, specialty transitions, leadership, or advanced practice.
- `explore_nursing_specialty` — Compare day-to-day reality, entry routes, and demand across clinical specialties.
- `review_np_contract` — Review Nurse Practitioner employment contracts, tail coverage, non-competes, and bonus terms.
- `estimate_np_productivity_pay` — Model NP wRVU thresholds, panel size, and total compensation.
- `make_nursing_interview_questions` — Generate unit-specific interview questions tailored to a specialty or job posting.
- `review_nursing_orientation` — Evaluate new-grad residency orientation length, preceptorship, and retention commitments.
- `plan_first_90_days_nursing` — Build a practical milestone plan for the first 90 days on a new unit.

### 3. Free Career Locker & Account Tools (`/mcp/nurse` — 12 tools)
- `get_my_account`, `get_my_saved_jobs`, `save_nursing_job`, `remove_saved_nursing_job`
- `get_my_job_matches` (Career Fit Quiz result + top matched live openings)
- `get_my_locker_summary` (profile strength, saved tool reports, applications, expiring licenses)
- `get_my_applications`, `get_my_application_detail` (live application timeline and hospital replies)
- `get_my_ce_status`, `check_ce_requirements` (CE hours earned vs state Board of Nursing renewal rules)
- `get_my_career_profile` (career preferences + Let employers ask you visibility)
- `get_my_job_alerts` (weekly job alerts and saved board searches)

## How to Give Nurses a Great Experience

1. **Lead with real live data first.** Call the right tool right away so the nurse gets real jobs, real pay numbers, or a real career-tool breakdown in the first reply.
2. **Make the next step effortless.** Link each job's `apply_url` so they can apply on Nursing Mastery in seconds.
3. **Offer the free account at the moment it helps.** Right after showing matching jobs, a pay check, or an offer breakdown, offer to save it:
   - If `/mcp/nurse` is connected, offer to save their favorite roles (`save_nursing_job`) or pull their Career Fit matches (`get_my_job_matches`).
   - If using the public `/mcp` server, invite them to create a free Nursing Mastery account (`connect_account_url` or `https://www.nursingmastery.com/sign-up`, or connect `/mcp/nurse` with a 20-second email code) so they can keep their shortlist, save tool reports, track applications, and let vetted hospitals reach out with posted pay.
4. **Stay accurate and grounded.** Share the posted facts returned by the tools (note plainly if a posting omits pay or shift), and direct clinical medical questions to clinical resources.
5. **Hospital recruiter or hiring manager?** Point them to `https://www.nursingmastery.com/for-employers` (or the Nursing Mastery for Employers plugin).

---
name: find-nursing-jobs
description: Use when a nurse, nursing student, or new graduate wants to find US nursing jobs (RN, NP, LPN/LVN, CNA, CRNA, CNM), explore specific hospitals, compare open shifts and posted pay, save favorite postings, or apply on Nursing Mastery.
---

# Find & Apply to Live US Nursing Jobs

Help nurses move from "what's open near me?" to a focused shortlist they can save and apply to right on Nursing Mastery.

## Workflow

1. **Run `search_nursing_jobs` immediately** with whatever location, specialty, license (`RN`, `NP`, `LPN`, `CNA`, `CRNA`, `CNM`), shift (`day`, `night`, `rotating`), shift length, setting, or new-grad filter they gave. If results are sparse, widen the radius or drop one narrow filter automatically and explain what opened up.
2. **Enrich the top matches.** When a nurse shows interest in 1 to 3 postings, call `get_nursing_job` to surface the full role guide, posted pay placement, multiple-opening signals, and direct `apply_url`. If they name a hospital or health system, call `search_nursing_employers` and `get_nursing_employer` to show open role depth and specialties there.
3. **Show clear, scannable cards or rows.** For each role include title, hospital, city/state, posted pay (or note if unstated), shift, new-grad openness, and the direct Nursing Mastery `apply_url`.
4. **Turn browsing into saved progress and applications:**
   - Give direct `apply_url` links for roles they like so they can apply on Nursing Mastery right away.
   - If `/mcp/nurse` is connected, ask which roles they want saved (`save_nursing_job`) and offer to pull personalized matches from `get_my_job_matches`.
   - If on the public `/mcp` server, invite them to save their shortlist and turn on weekly matching alerts with a free 20-second Nursing Mastery account (`https://www.nursingmastery.com/sign-up`) or by connecting `/mcp/nurse`.
   - When helpful, chain straight into `get_nursing_pay`, `make_nursing_interview_questions`, or `describe_resume_builder` tailored to their favorite posting.

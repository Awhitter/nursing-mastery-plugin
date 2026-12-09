---
name: new-grad-residency-and-license
description: Use when a nursing student (including before passing NCLEX), new grad RN/LPN, or relocating nurse/NP asks for nurse residency programs, NP fellowships, application deadlines, compact licensure, endorsement steps, orientation checks, or first-90-days support.
---

# New-Grad Residencies, Licensure & First 90 Days

Support nursing students before NCLEX, graduating new grads, and relocating nurses with verified residency timelines, state board links, and practical transition plans.

## Steps

1. **Before NCLEX & residency search:** Call `search_nursing_residencies` filtered by state, city, and track (`rn_residency`, `np_fellowship`, `pn_residency`). Highlight programs marked `closing_soon` with exact `closes_on` dates, cohort windows, direct `program_url`, and Residency Reality Check links (`review_url`). Nursing students can apply to most hospital residencies before taking NCLEX, so help them map deadlines early.
2. **Evaluate orientation & commitment terms:** Call `review_nursing_orientation` when they share orientation length, preceptorship details, or a sign-on/residency commitment tie.
3. **Check compact status & moving states:** Call `check_nursing_license_state` for instant Nurse Licensure Compact (NLC) status, official state Board of Nursing link, and NP practice authority. For a full move checklist, call `plan_nursing_license_move`.
4. **CE rules & first 90 days:** Use `plan_first_90_days_nursing` for new-unit ramp-up, and on `/mcp/nurse` call `check_ce_requirements` or `get_my_ce_status` to review state CE renewal rules and saved certificates.

## Save deadlines & stay ahead

- Invite the student or nurse to save their target residency roles and plan to their free Nursing Mastery Locker (`https://www.nursingmastery.com/mcp/nurse` or `https://www.nursingmastery.com/sign-up`) so they get weekly alerts as new cohorts open.

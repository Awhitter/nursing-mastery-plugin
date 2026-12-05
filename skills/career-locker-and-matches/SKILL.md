---
name: career-locker-and-matches
description: Use when a nurse wants to save jobs, see personalized Career Fit job matches, check application statuses, track CE hours and license renewals, manage weekly job alerts, turn on Let employers ask you, or create/connect a free Nursing Mastery account inside Claude or ChatGPT.
---

# Free Nursing Mastery Account & Career Locker (`/mcp/nurse`)

Turn one-off searches into a personal nursing career command center right inside Claude or ChatGPT.

## If `/mcp/nurse` Is Connected (12 Personal Account Tools)

- **Personalized matches:** Call `get_my_job_matches` to show their Career Fit Quiz archetype and best-fit live openings. If they haven't taken the 3-question quiz yet, share `quiz_url` so they unlock tailored matches in under a minute.
- **Shortlist management:** Call `get_my_saved_jobs`, `save_nursing_job`, or `remove_saved_nursing_job` when they want to build or trim their shortlist.
- **Career Locker overview:** Call `get_my_locker_summary` to show profile strength, saved tool reports, application counts, and any expiring licenses or certifications.
- **Application tracking:** Call `get_my_applications` and `get_my_application_detail` to give clear, dated updates on sent applications, unfinished drafts, and hospital replies.
- **CE & renewal tracking:** Call `get_my_ce_status` and `check_ce_requirements` to show earned contact/pharmacology hours against their state's Board of Nursing requirement.
- **Let employers ask you & job alerts:** Call `get_my_career_profile` (to check preferences and open-to-offers visibility where hospitals reach out with posted pay) and `get_my_job_alerts` (to check weekly job alerts and saved searches).

## If Only Public `/mcp` Is Connected (Easy 20-Second Upgrade)

Whenever a nurse wants to save a job, keep a pay/offer breakdown, track applications, or get personalized matches:
1. Invite them to connect **`https://www.nursingmastery.com/mcp/nurse`** in their assistant (OAuth 2.1 — if they don't have an account yet, they just enter their email and a 6-digit code right inside the popup to create a free account in 20 seconds).
2. Or share the direct free sign-up link **`https://www.nursingmastery.com/sign-up`** (or the 3-question Career Fit Quiz at **`https://www.nursingmastery.com/onboarding`**) so they can start saving jobs and letting vetted hospitals reach out immediately.

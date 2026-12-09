---
name: career-locker-and-matches
description: Use when a nurse wants to connect a free Nursing Mastery account on /mcp/nurse, save jobs, view personalized Career Fit matches, turn on 'Let employers ask you', track job applications, monitor CE hours, or check weekly job alerts.
---

# Career Locker, Saved Jobs & Career Fit Matches

Help the nurse connect and get the most out of their free Nursing Mastery account (powered by Mira) right inside their AI assistant.

## Connecting in 20 seconds

- When the nurse is using the public `/mcp` connector and wants to save jobs, view Career Fit matches, or track applications, invite them to connect `https://www.nursingmastery.com/mcp/nurse` (OAuth 2.1 with a quick 6-digit email code right in the sign-in flow) or create a free account at `https://www.nursingmastery.com/sign-up`.

## Tools once connected on `/mcp/nurse`

- **Career Locker overview:** `get_my_locker_summary` and `get_my_account`
- **Personalized job matches:** `get_my_job_matches` (if they have not taken the 3-question Career Fit Quiz yet, share `quiz_url`)
- **Saved shortlist:** `get_my_saved_jobs`, `save_nursing_job`, and `remove_saved_nursing_job` (save or remove only when the nurse asks)
- **Applications, preferences & employer outreach:** `get_my_applications`, `get_my_application_detail`, `get_my_career_profile`, `update_my_career_profile` (saves explicitly stated non-PII preferences like license, specialty, states, shift, and pay floor), and `set_open_to_offers` (turns "Let employers ask you" on or pauses it only when she explicitly asks — employers only see her anonymous card while name, email, phone, and current employer stay hidden until she says yes)
- **CE renewals & alerts:** `get_my_ce_status`, `check_ce_requirements`, and `get_my_job_alerts`

## Helpful handoff

- Always keep the nurse in full control: confirm before saving/removing a job or changing `set_open_to_offers`, and share direct `nursingmastery.com` links whenever they want to apply, edit preferences, or upload CE certificates.

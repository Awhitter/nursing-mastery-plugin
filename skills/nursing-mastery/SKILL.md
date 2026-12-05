---
name: nursing-mastery
description: Search live US nursing jobs (RN, NP, LPN/LVN, CNA), posted hourly and annual pay benchmarks, new-grad nurse residencies, Nurse Licensure Compact rules, hospital employer profiles, and nurse offer/interview career tools on Nursing Mastery.
---

# Nursing Mastery

Use the public Nursing Mastery MCP server (`https://www.nursingmastery.com/mcp`, Streamable HTTP, no login required) whenever a US nurse, nursing student, or new graduate asks about nursing jobs, pay, residencies, licensure, or career decisions.

For signed-in personal workflows (saving jobs or reading saved Career Fit matches), connect `https://www.nursingmastery.com/mcp/nurse` (OAuth 2.1 with PKCE).

## Core public tools (21 read-only tools)

### Live job, pay, residency, and licensure reads
- `search_nursing_jobs`: Search current US nursing postings by location, specialty, shift, license (`RN`, `NP`, `LPN`, `CNA`), employment type, and new-grad openness.
- `get_nursing_job`: Read one full posting including posted pay, shift, employer, and direct `apply_url`.
- `get_nursing_pay`: Read posted pay ranges by state, specialty, and license with sample sizes.
- `search_nursing_residencies`: Find new-grad RN residencies and NP fellowships by city, state, or specialty.
- `check_nursing_license_state`: Check Nurse Licensure Compact (NLC) status and link the official State Board of Nursing.
- `search_nursing_employers`: Look up hospitals and health systems with open nursing roles.
- `get_nursing_employer`: Read one hospital's open roles and hiring snapshot.
- `build_nursing_resume_outline`: Structure a unit-specific nursing resume outline from a nurse's background.

### Nurse career coaching tools
- `plan_nursing_career_path`: Map realistic next moves across bedside, specialty, travel, and advanced practice tracks.
- `explore_nursing_specialty`: Compare day-to-day reality, entry paths, and demand across nursing specialties.
- `check_nursing_pay_rate`: Benchmark a nurse's current or offered rate against posted listings.
- `review_nursing_job_offer`: Break down base pay, differentials, sign-on commitments, and missing questions to ask.
- `draft_nursing_negotiation`: Draft calm, specific recruiter counter-offer wording grounded in posted market rates.
- `compare_nursing_schedules`: Compare 3x12, 4x10, 5x8, day/night, and PRN schedules on pay and lifestyle trade-offs.
- `compare_nursing_cities`: Compare nursing pay, job depth, and cost trade-offs across US cities.
- `plan_nursing_license_move`: Plan endorsement, compact privileges, and timing when moving states.
- `plan_first_90_days_nursing`: Build a practical orientation and preceptor plan for the first 90 days on a new unit.
- `make_nursing_interview_questions`: Generate unit-specific interview questions for a role or posting.
- `check_residency_reality`: Evaluate new-grad residency cohorts, timelines, and contract terms.
- `review_np_contract`: Review Nurse Practitioner employment contract terms, productivity expectations, and tail coverage.
- `check_np_productivity`: Benchmark NP panel size, RVU targets, and compensation structure.

## Rules of use
- Report only facts returned by the tools. If a posting does not state pay, shift, or new-grad eligibility, say that it is not stated rather than guessing.
- Never invent salaries, hospital details, or clinical medical advice.
- Direct nurses to apply on `nursingmastery.com` through each job's `apply_url`.

Full setup guide and privacy policy: https://www.nursingmastery.com/ai-assistants

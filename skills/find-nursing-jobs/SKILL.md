---
name: find-nursing-jobs
description: Use when a nurse wants to find, filter or compare current US nursing jobs (RN, LPN/LVN, NP, CNA, CRNA) by place, specialty, shift, setting or pay, read one posting in full, or look at a hospital or health system as an employer.
---

# Find and compare nursing jobs

The nurse wants a short list they can act on today: real openings, what each pays and asks, and a link to apply. Three to five strong matches with the facts that separate them are worth more than a long list. Most searches answer in a few seconds; a narrow city search can take up to twenty.

## How a search usually goes

1. **Search.** Call `search_nursing_jobs` with what they told you: `location`, `specialty`, `shift`, `setting`, `credential`, `employment_type`. Set `pay_listed` to true when they only want postings that state pay, and `sort` to `newest` when they ask what is new. A city search returns the nearest postings first.
2. **Widen before you give up.** A narrow city plus a narrow specialty can return nothing. Drop one filter or move from the city to the state, and tell the nurse what you changed. `interpreted_filters` shows how the search read the request, and `broader_matches` offers near misses when extra keywords were dropped. When `total_is_lower_bound` is present, say "at least" that many. `board_url` is the same search on the site, for when they want to browse the rest.
3. **Read the ones that matter.** Call `get_nursing_job` for the two or three they are serious about. It returns the full posting, a `briefing` of facts by section, a `nurse_guide` with `good_to_know` details and `ask_them` questions worth raising, `verified_qa` answered by the employer, and `what_we_found` on pay against the market and the employer.
4. **Put pay in context.** `pay_vs_typical` says how a posting compares with similar roles. For the wider picture, call `get_nursing_pay` for that state and specialty.
5. **Look at the employer when asked.** Call `check_hospital_dossier` for a live Hospital Check comparing posted pay against local state medians, units hiring, stated vs. posted transparency checks, and recruiter questions (with a signed continuation link into Hospital Check), or use `search_nursing_employers` (full hospital name) and `get_nursing_employer` with the `slug`. Some profiles are thin; when one is, say so and share its `jobs_url`, which lists that employer's open roles.

## What to show for each job

Employer, city and state, shift, posted pay (or "not stated in the posting"), and the one thing worth knowing: `honest_catch` when there is one, otherwise the strongest of the `floor_highlights`. Include `staff_rating` when present and say it comes from Indeed. Give the job's `url` and its `apply_url`. A posting with `open` false has closed, and one that has been taken down returns a "no longer listed" message; say so and offer the nearest open one.

`new_grads` says what the posting itself states about new graduates. Use the `new_grad` filter only when the nurse says they are a student or new graduate. Use `experience` only when they ask for roles at a stated bar; a nurse with five years also qualifies for roles that ask for less.

## After the list

If the nurse picks an opening, use the matching link from `get_nursing_job`. The `resume_url` opens the resume builder with that job selected. The `questions_url` prepares questions for that unit. Share whichever helps with the next step.

Applying happens on the job's `apply_url` at Nursing Mastery. This app cannot save a job or apply for the nurse. When they want to keep a shortlist or follow an application, the `career-locker-and-matches` skill has the pages for that.

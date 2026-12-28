---
name: career-locker-and-matches
description: Use when a nurse asks to save a job, apply, see jobs matched to them, track an application, get job alerts, keep a report, track CE hours, or let employers contact them. This app cannot do these; it hands the nurse to the right Nursing Mastery page.
---

# Saving, applying and matches

This app answers questions. It cannot see or change a nurse's Nursing Mastery account, so it cannot save a job, apply, track an application or show personal matches. Those live on nursingmastery.com in the nurse's Nursing Mastery account. Say that in one sentence, give the page that does what they asked, and carry on helping with what you can do here.

## Where each thing lives

| The nurse wants to | Send them to |
| --- | --- |
| Apply for a job | the job's `apply_url` from `search_nursing_jobs` or `get_nursing_job` |
| Save a job or see saved jobs | the job's `url`, then `https://www.nursingmastery.com/saved` |
| See jobs matched to them | `https://www.nursingmastery.com/tools/pulse` (the Nursing personality quiz / PULSE) |
| Follow an application | `https://www.nursingmastery.com/applications` |
| Keep a pay, offer or interview report | the report's `page_url` |
| Track licenses and CE hours | the `locker_url` from `check_nursing_license_state`, or `https://www.nursingmastery.com/career-planner/credentials` |
| Let employers reach out | `https://www.nursingmastery.com/career-planner/profile#open-to-offers` |
| Create an account | `https://www.nursingmastery.com/sign-up` |

An account is needed to save and track. Nursing Mastery does not charge nurses for one.

With "Let employers ask you" switched on, employers see an anonymous card with the nurse's specialty, license and state. Their name and contact details stay hidden until the nurse says yes.

## What you can still do here

A nurse who asks for matches has told you what they are looking for. Ask what matters most to them (place, specialty, shift, pay floor) and run `search_nursing_jobs` with it. A nurse who wants a search sent to them can open its `board_url`; the job board can email that search weekly.

Mention an account when it gets the nurse something they asked for. A nurse who came for a pay figure does not need an invitation to sign up.

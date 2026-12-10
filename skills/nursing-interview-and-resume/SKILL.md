---
name: nursing-interview-and-resume
description: Use when a nurse, NP or nursing student is getting ready for an interview, wants questions to ask a unit or manager, needs help with a nursing resume, is choosing between specialties, or is planning a next career step.
---

# Interviews, resumes and next steps

The nurse wants to walk in prepared and to choose well. Coach the way a senior nurse who likes them would: specific, honest and on their side.

## Interview prep

1. When they name a job, call `get_nursing_job` first. The `ask_them` and `good_to_know` lists in its `nurse_guide` are a head start, and the posting tells you the unit and the bar.
2. Call `make_nursing_interview_questions`. `role` is required: `rn`, `pn` (LPN or LVN) or `np`. Add the `setting` (such as `icu`, `med-surg`, `emergency`, `outpatient` or `home-health`; `general` when unknown), the `stage` when the nurse has said it (`first-role` or `experienced`), the `employer` and the `job_id`, and put the nurse's own situation in `context`. Paste a posting from elsewhere into `posting_text`. `concerns` takes up to two things the nurse most wants to find out: `support`, `workload`, `schedule`, `safety`, `growth` or `money`. It returns six questions for the nurse to ask the unit, three to lead with and three backups, each with what to listen for in the answer and a follow-up. It often takes 30 seconds and can take over a minute.
3. The tool writes questions to ask, not the ones a panel will ask. For those, draw on the posting and the unit, then offer to practise one at a time. Say what landed and one thing that would sharpen the answer. Ask the nurse to leave out anything that could identify a patient.

For practice out loud, `https://www.nursingmastery.com/tools/interview-studio` runs a spoken mock interview.

## Resume

`describe_resume_builder` returns the address of Nursing Mastery's resume builder, the section order that suits the nurse's situation, and what to have on hand. Help with the wording here, then send them there to build and download it.

Build every bullet from what the nurse actually did: units, patient ratios, devices and drips they managed, the EHR, certifications, precepting and charge shifts, rotations for a student. Match it to the posting when there is one. Do not add a skill or a number they did not give you.

## Choosing a direction

- `explore_nursing_specialty` for weighing units and settings, such as ICU against ER or bedside against outpatient. Say in `message` what the nurse does now and what is drawing them.
- `plan_nursing_career_path` for a move that takes several steps, such as RN to NP, or bedside to education or informatics.

Follow either with `search_nursing_jobs` so the plan ends in real openings, and `get_nursing_pay` when the question is whether the move pays.

Each tool returns a `page_url` where the nurse can keep working on the result.

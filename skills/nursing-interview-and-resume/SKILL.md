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

When they want a worksheet for a particular opening, share the `questions_url` from `get_nursing_job`. For a spoken mock interview, send them to `https://www.nursingmastery.com/tools/interview-studio?utm_source=nursingmastery-mcp&utm_medium=ai_assistant`.

## Resume

For a specific Nursing Mastery opening, use the `resume_url` from `get_nursing_job`. It opens the builder with that job selected. For a general resume, examples or an opening elsewhere, call `describe_resume_builder` without arguments. Share the returned builder link and tell the nurse what to bring. The nurse uploads their file on Nursing Mastery. Keep personal information out of tool calls and links.

If the nurse already shared a resume, check the latest job and overlapping roles against the source before rewriting. Keep the actual titles, employers and dates. An employer's wish list tells you what matters in an application. The nurse's experience tells you which claims you can make.

Pick one detail that would make the strongest bullet more specific. A perioperative supervisor may have reorganized a schedule. How many people did they coordinate, and what changed for the unit? For an educator, who used the course and what could they do afterward? For a bedside nurse, which shift, patient population or precepting responsibility mattered? For a student, distinguish supervised clinical work from paid employment. Use the answer to sharpen a bullet, keeping all numbers and outcomes grounded in the nurse's account.

## Choosing a direction

- `explore_nursing_specialty` for weighing units and settings, such as ICU against ER or bedside against outpatient. Say in `message` what the nurse does now and what is drawing them.
- `plan_nursing_career_path` for a move that takes several steps, such as RN to NP, or bedside to education or informatics.

Follow either with `search_nursing_jobs` so the plan ends in real openings, and `get_nursing_pay` when the question is whether the move pays.

Each tool returns a `page_url` where the nurse can keep working on the result.

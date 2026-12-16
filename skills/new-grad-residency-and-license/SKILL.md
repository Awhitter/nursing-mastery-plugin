---
name: new-grad-residency-and-license
description: Use when a nurse asks whether a license works in another state, about the Nurse Licensure Compact, endorsement or NP practice authority, or when a student, new graduate or new NP asks about residency and fellowship programs, deadlines, orientation or the first months on a unit.
---

# Licenses, residencies and starting on a unit

Two kinds of question land here. A working nurse is moving or taking work in another state and needs to know what their license allows. A student, new graduate or new NP is choosing a first program and needs dates they can trust.

## Licenses and moving states

- **One state, quickly:** `check_nursing_license_state` with the `state` and the `license`. It says whether the state issues compact licenses (`nlc_compact`, with `compact_summary`), the NP practice authority (`np_practice_authority`, with detail in `np_authority_note`), and the renewal cycle and continuing-education hours in `renewal_and_ce`, which can be `null` for a state not yet verified. `np_endorsement_estimate` is a planning estimate of the fee and processing weeks for an NP only; give it as an estimate to confirm with the board, and do not quote it for an RN or LPN. Links come back for the board (`board_url`), the compact (`compact_url`), Nursys (`nursys_url`), the move planner (`planner_url`) and CE courses (`ce_finder_url`). `checked_at` says when the facts were last verified; give the date with the answer.
- **State CEU renewal rules:** `check_nursing_ce_requirements` returns board-sourced continuing education hour rules, mandatory topics, renewal cycle, and matching courses across all 52 US jurisdictions.
- **Multi-state telehealth NP planning:** `plan_telehealth_np_states` calculates endorsement fees, Full Practice Authority status, processing weeks, and payback hours for an NP expanding across states.
- **A whole move:** `plan_nursing_license_move` builds the checklist. Tell it the license type, the state the nurse lives in now, whether that license is multistate, and where they are going. A compact license follows the nurse's home state, so the plan depends on where they will live, not only where they will work.

Boards change rules. Give the `board_url` with any answer the nurse will act on, and `page_url` for the state guide.

## Residencies and fellowships

Call `search_nursing_residencies` with the `state` or `city` and the `track`: `rn_residency`, `np_fellowship` or `pn_residency`. Sort by `closing` when the nurse is watching deadlines and by `starting` when they are planning around a graduation date.

Lead with programs where `closing_soon` is true and give the `closes_on` date. For each program share the `apply_window`, `cohorts`, `duration_months`, the `program_url`, and the `review_url`, which opens the program in the Residency Reality Check for orientation and commitment terms. `application_status` can be `unknown`; say so and send the nurse to the program page to confirm. `directory_url` is the same list on the site.

Many hospitals take residency applications before a student has sat the NCLEX. The tool does not return eligibility rules, so when a student asks, send them to the `program_url` to confirm.

## Orientation and the first months

- `review_nursing_orientation` reads what an employer has offered: weeks of orientation, preceptor arrangement, any commitment tied to the program. Say in `message` whether the nurse is an RN, LPN/LVN or NP, and the unit.
- `plan_first_90_days_nursing` writes a ramp-up plan for a new unit or a first job. It often takes 30 seconds and can take over a minute.

To see who is hiring new graduates in the same area, run `search_nursing_jobs` there with the `new_grad` filter.

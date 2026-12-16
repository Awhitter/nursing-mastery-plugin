# Nursing Mastery for ChatGPT, Claude and other AI assistants

Ask your AI assistant about nursing jobs and it answers from **Nursing Mastery** (`nursingmastery.com`): live US postings with the pay each one states, posted pay by state and specialty, nurse residencies, compact license rules, and free tools for offers, schedules, interviews and career moves.

Built by Higher Learning Technologies, the team behind NCLEX Mastery.

| Address | Sign-in | What it does |
|---|---|---|
| `https://www.nursingmastery.com/mcp` | None | 34 tools: job search, posted pay, Hospital Check dossiers, PULSE work-style match, residencies, schools, license and 52-jurisdiction CE checks, NP telehealth planning, clinical skills passport, interview practice, resume handoff, employer profiles, side-gig pay, and 13 career tools |
| `https://www.nursingmastery.com/mcp/nurse` | Free Nursing Mastery account (email code) | The same 34 plus 14 of the nurse's own (48 total): saved jobs, Career Fit matches, applications, CE hours, job alerts, career profile and "Let employers ask you" |
| `https://www.nursingmastery.com/mcp/employers` | None | For hospital recruiters: local pay benchmarks, competing postings, application routing and hiring terms ([separate plugin](https://github.com/Awhitter/nursing-mastery-employers-plugin)) |

Setup guide: https://www.nursingmastery.com/ai-assistants · Privacy: https://www.nursingmastery.com/ai-assistants/privacy

## What a nurse sees

Asked "Find new-grad RN jobs near Austin, TX with posted pay", the assistant shows live postings as cards with pay, shift and apply links:

<img src="docs/screenshots/job-search.jpg" alt="Job search card listing Austin RN postings with pay, Apply, Quick brief and Details buttons" width="560">

Select a posting and ask “What experience should I highlight for this unit?” The assistant can show what the posting asks for and open [Resume Studio](https://www.nursingmastery.com/tools/resume-studio) or [interview questions](https://www.nursingmastery.com/tools/unit-interview-card) with the job selected. The link carries the public job ID. Your work history stays out of the URL.

Career tools answer in a card too, and the free account signs in with an email code:

<img src="docs/screenshots/pay-check.jpg" alt="Pay check card for $44 an hour ICU nights in Columbus" width="560"> <img src="docs/screenshots/sign-in.jpg" alt="Sign in to connect ChatGPT page with an email code" width="220">

## Connect it

**Claude:** open [Claude connectors](https://claude.ai/settings/connectors), press **Add custom connector**, name it Nursing Mastery and paste one of the addresses above. In Claude Code:

```bash
claude mcp add --transport http nursing-mastery https://www.nursingmastery.com/mcp/nurse
```

**ChatGPT** — In developer mode, connect to `https://www.nursingmastery.com/mcp`. Once the listing is published, search the directory for Nursing Mastery.

**Cursor, VS Code and other MCP clients:**

```json
{ "mcpServers": { "nursing-mastery": { "type": "http", "url": "https://www.nursingmastery.com/mcp" } } }
```

**Skills** (`skills.sh`): `npx skills add Awhitter/nursing-mastery-plugin` installs six short guides that tell the assistant which tool fits which question:

- `nursing-mastery`: picks the right tool for any nurse career question
- `find-nursing-jobs`: job search, hospital profiles and apply links
- `check-nurse-pay-and-offers`: posted pay, offer reviews, negotiation, NP contracts, schedules and cities
- `new-grad-residency-and-license`: residencies, NP fellowships, compact license moves and a first 90 days plan
- `nursing-interview-and-resume`: interview questions, the resume builder, specialties and career paths
- `career-locker-and-matches`: the free account: saved jobs, matches, applications, CE hours and alerts

## What is in this repository

This repository mirrors the package kept in the Nursing Mastery app repository (`integrations/chatgpt-plugin/`), which is the one to edit. `plugin.json`, `mcp.json`, `assets/` and `skills/` are the ChatGPT app package; `.claude-plugin/` and `.mcp.json` make the same folder a Claude plugin; `server.json` is the Official MCP Registry entry (`com.nursingmastery/jobs`).

## License

[MIT](LICENSE)

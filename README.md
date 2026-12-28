# Nursing Mastery for ChatGPT, Claude and other AI assistants

Ask your AI assistant about nursing jobs and it answers from **Nursing Mastery** (`nursingmastery.com`): live US postings with the pay each one states, posted pay by state and specialty, nurse residencies, compact license rules, published career guides, and free tools for offers, schedules, interviews and career moves.

Built by Higher Learning Technologies, the team behind NCLEX Mastery.

| Address | Sign-in | What it does |
|---|---|---|
| `https://www.nursingmastery.com/mcp` | None | Job search, posted pay, Hospital Check, residencies, schools, license and continuing education rules by state, career guides, PULSE work-style match, telehealth planning for NPs, a clinical skills passport, interview practice, the resume builder, side-gig pay, and help with an offer, a negotiation, an NP contract, a schedule or a move |
| `https://www.nursingmastery.com/mcp/nurse` | Free Nursing Mastery account (email code) | All of that, plus the nurse's own: saved jobs, PULSE matches, applications, saved resume, CE hours, job alerts, career profile and "Let employers ask you" |
| `https://www.nursingmastery.com/mcp/employers` | None | For hospital recruiters: local pay benchmarks, competing postings, application routing and hiring terms ([separate plugin](https://github.com/Awhitter/nursing-mastery-employers-plugin)) |

Setup guide: https://www.nursingmastery.com/ai-assistants · Privacy: https://www.nursingmastery.com/ai-assistants/privacy

## What a nurse sees

Asked "Find night shift ICU jobs for an RN in Columbus, Ohio", the assistant shows live postings as cards with the shift, the pay each posting states and a button to apply:

<img src="docs/screenshots/job-search.jpg" alt="Nursing Mastery job cards for ICU night shifts in Columbus, Ohio, each with Apply, Quick brief and Details buttons" width="560">

Select a posting and ask "What experience should I highlight for this unit?" The assistant can show what the posting asks for and open [Resume Studio](https://www.nursingmastery.com/tools/resume-studio) or [interview questions](https://www.nursingmastery.com/tools/unit-interview-card) with the job selected. The link carries the public job ID. Your work history stays out of the URL.

Career tools answer in a card too. This one is "Is $44/hr fair for night shift ICU in Columbus, Ohio?"

<img src="docs/screenshots/pay-check.jpg" alt="Nursing Mastery pay check for $44 an hour on ICU nights, with the next question to ask the employer" width="560">

## Add it

**Claude:** open [Nursing Mastery in the Claude directory](https://claude.ai/plugins/id/plugin_01PeMeHJaqBuwZd7uTGMT8xp) and choose **Connect**. Sign in to your free Nursing Mastery account when asked, then choose **Allow**. In a chat, choose **+**, then **Connectors**, and turn Nursing Mastery on. In Claude Code:

```bash
claude mcp add --transport http nursing-mastery https://www.nursingmastery.com/mcp/nurse
```

**ChatGPT:** open [Nursing Mastery in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b18ea3f68848191bbb48e4b63c82ef7), choose **Install plugin** or **Connect**, then start a new chat. It works on every ChatGPT plan and needs no Nursing Mastery account. In a chat, type **@** and pick Nursing Mastery.

**Cursor, VS Code and other MCP clients:**

```json
{ "mcpServers": { "nursing-mastery": { "type": "http", "url": "https://www.nursingmastery.com/mcp" } } }
```

The [setup guide](https://www.nursingmastery.com/ai-assistants) has the steps for adding it by address, for work accounts and for other assistants.

**Skills** (`skills.sh`): `npx skills add Awhitter/nursing-mastery-plugin` installs six short guides that tell the assistant which tool fits which question:

- `nursing-mastery`: picks the right tool for any nurse career question
- `find-nursing-jobs`: job search, hospital profiles and apply links
- `check-nurse-pay-and-offers`: posted pay, offer reviews, negotiation, NP contracts, schedules and cities
- `new-grad-residency-and-license`: residencies, NP fellowships, compact license moves and a first 90 days plan
- `nursing-interview-and-resume`: interview questions, the resume builder, specialties and career paths
- `career-locker-and-matches`: the free account: saved jobs, matches, applications, CE hours and alerts

The same six guides install as a Claude Code plugin, which also connects the tools:

```bash
claude plugin marketplace add Awhitter/nursing-mastery-plugin
claude plugin install nursing-mastery@nursing-mastery
```

## What is in this repository

This repository mirrors the package kept in the Nursing Mastery app repository (`integrations/chatgpt-plugin/`), which is the one to edit. `plugin.json`, `mcp.json`, `assets/` and `skills/` are the ChatGPT app package; `.claude-plugin/` and `.mcp.json` make the same folder a Claude plugin; `server.json` is the Official MCP Registry entry (`com.nursingmastery/jobs`).

## License

[MIT](LICENSE)

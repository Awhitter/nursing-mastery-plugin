# Nursing Mastery Plugin & Skills

Connect Claude, ChatGPT, Cursor, or any MCP assistant to **Nursing Mastery** (`nursingmastery.com`) to search **227,000+ live US nursing jobs**, check posted hospital pay, run **13 interactive nurse career tools**, and save jobs or track applications with a **free Nursing Mastery account** across **33 live MCP tools**.

Built by Higher Learning Technologies (the team behind NCLEX Mastery).

- **Full-power Nurse MCP Server (33 tools, free OAuth account in 20 seconds):** `https://www.nursingmastery.com/mcp/nurse`
- **Instant Public MCP Server (21 tools, no sign-in required):** `https://www.nursingmastery.com/mcp`
- **Setup Guide:** https://www.nursingmastery.com/ai-assistants
- **For Healthcare Employers & Recruiters:** https://www.nursingmastery.com/for-employers
- **Privacy Policy:** https://www.nursingmastery.com/ai-assistants/privacy

## What You Can Do Inside Your AI Assistant

1. **Search live US nursing jobs & apply directly:** Filter 227,000+ RN, NP, LPN/LVN, CNA, CRNA, and CNM openings by city, state, specialty, shift, shift length, and new-grad openness, complete with hospital profiles and direct Nursing Mastery apply links.
2. **Benchmark real pay & negotiate offers:** Pull live Nursing Mastery Pay Index ranges by state, specialty, and license, break down sign-on bonuses and differentials, compare 3x12 vs 4x10 schedules, review NP contracts and RVU pay, and draft recruiter counter-offers.
3. **Lock in new-grad residencies & compact licensure:** Find open RN residencies and NP fellowships with closing dates (ideal for nursing students months before NCLEX), verify Nurse Licensure Compact (NLC) status across 52 jurisdictions, and plan state-to-state endorsement.
4. **Use your free Career Locker right inside chat (`/mcp/nurse`):** Sign in or create a free account in 20 seconds with a 6-digit email code directly inside the OAuth popup to save jobs with one click, pull Career Fit Quiz matches, check application status, track CE renewal hours, and turn on **Let employers ask you** so hospitals reach out with posted pay.

## Install Nurse Career Skills (`skills.sh`)

```bash
npx skills add Awhitter/nursing-mastery-plugin
```

Six focused skills built around every stage of a nurse's career:

- `nursing-mastery` — Complete routing across all 33 live MCP tools and free account setup.
- `find-nursing-jobs` — Search live US nursing jobs, inspect hospital profiles, save picks, and apply on Nursing Mastery.
- `check-nurse-pay-and-offers` — Benchmark posted pay, decode job offers, compare shifts or cities, review NP contracts, and draft recruiter counter-offers.
- `new-grad-residency-and-license` — Find open RN residencies and NP fellowships, check compact license rules, plan state moves, and check state CE rules.
- `nursing-interview-and-resume` — Build a unit-specific nursing resume, generate real interview questions for a posting, and explore nursing specialties or career paths.
- `career-locker-and-matches` — Connect your free Nursing Mastery account (`/mcp/nurse`) to save jobs, view Career Fit matches, track applications, monitor CE renewals, and manage weekly job alerts.

## Connect in Claude

1. Open [Claude Connectors](https://claude.ai/settings/connectors).
2. Choose **+ Add** -> **Add custom connector**.
3. Name it **Nursing Mastery** and paste:
   - `https://www.nursingmastery.com/mcp/nurse` (recommended: unlocks all 33 tools, saving jobs, Career Fit matches, Locker, applications, and CE tracking — creates a free account in 20 seconds with an email code if you don't have one yet), or
   - `https://www.nursingmastery.com/mcp` (instant 21-tool access with no login).

For Claude Code:
```bash
claude mcp add --transport http nursing-mastery https://www.nursingmastery.com/mcp/nurse
```

## Connect in ChatGPT, Cursor, or VS Code

Add Nursing Mastery as a Streamable HTTP MCP server:

```json
{
  "mcpServers": {
    "nursing-mastery": {
      "type": "http",
      "url": "https://www.nursingmastery.com/mcp/nurse"
    }
  }
}
```

Want instant read-only search without OAuth first? Swap the URL to `https://www.nursingmastery.com/mcp`.

## Hiring Nurses at a Hospital or Clinic?

Nursing Mastery also serves hospital recruiters, CNOs, and residency directors at https://www.nursingmastery.com/for-employers (pay nothing until your nurse has stayed three months, then 5% at three months and 5% at one year).

## License

Released under the [MIT License](LICENSE).

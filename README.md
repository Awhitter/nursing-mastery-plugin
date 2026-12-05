# Nursing Mastery Plugin & Skills

Official public plugin manifests, MCP server configuration, and nurse career skills for **[Nursing Mastery](https://www.nursingmastery.com)** — live US nursing jobs, posted pay ranges, new-grad nurse residencies, Nurse Licensure Compact rules, and career tools across **21 read-only MCP tools**.

- **Public MCP Server (no sign-in required):** `https://www.nursingmastery.com/mcp`
- **Signed-in Nurse MCP Server (OAuth 2.1 + PKCE):** `https://www.nursingmastery.com/mcp/nurse`
- **Setup Guide:** https://www.nursingmastery.com/ai-assistants
- **Privacy Policy:** https://www.nursingmastery.com/ai-assistants/privacy
- **Contact & Support:** https://www.nursingmastery.com/contact

## Install Skills (`skills.sh`)

```bash
npx skills add Awhitter/nursing-mastery-plugin
```

Includes five nurse-first skills:
- `nursing-mastery`: Complete tool routing across all 21 live Nursing Mastery MCP tools.
- `get-started`: Quick-start workflow for nursing jobs, pay, residencies, and licensure.
- `honest-read`: Realistic market read grounded in live postings and posted pay.
- `story-bank`: Build reusable behavioral interview stories while keeping patients unidentifiable.
- `interview-practice`: Focused 5-question nursing mock interviews with concrete coaching.

## Connect in Claude

1. Open [Claude Connectors](https://claude.ai/settings/connectors).
2. Choose **+ Add** → **Add custom connector**.
3. Name it **Nursing Mastery** and paste:
   - `https://www.nursingmastery.com/mcp/nurse` (with your free Nursing Mastery account to save jobs and see Career Fit matches), or
   - `https://www.nursingmastery.com/mcp` (instant read-only access with no sign-in).

For Claude Code:
```bash
claude mcp add --transport http nursing-mastery https://www.nursingmastery.com/mcp
```

## Connect in ChatGPT, Cursor, or VS Code

Point any MCP-compatible client using Streamable HTTP at:

```json
{
  "mcpServers": {
    "nursing-mastery": {
      "type": "http",
      "url": "https://www.nursingmastery.com/mcp"
    }
  }
}
```

## Attribution & License

Released under the [MIT License](LICENSE). The `story-bank`, `interview-practice`, and `honest-read` skills adapt written career-coaching methods from Career Navigator by Todd Margolis (Apache-2.0).

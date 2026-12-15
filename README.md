# Noota MCP Server

Connect AI assistants (Claude, ChatGPT, and Gemini) to your Noota meeting recordings, transcripts, summaries, scorecards, tasks, templates, and contacts via the **Model Context Protocol (MCP)**.

- **Remote MCP Endpoint:** `https://mcp.noota.io/mcp`
- **Auth:** OAuth (authorize with your Noota account)
- **Product Page:** [noota.io/features/mcp-server](https://www.noota.io/features/mcp-server)

## Capabilities & Tools

### 1. Finding meetings
- `search_records` — Filter meetings by date, title, contacts, folders, workspaces, length, or audio vs. video; returns a short or long summary of each.
- `keyword_search` — Search across meeting transcripts and reports by exact words and meaning (e.g., *"calls where pricing came up"*).
- `list_folders`, `list_workspaces`, `search_contacts` — Look up folder, teamspace, and contact IDs used as search filters.

### 2. Reading a meeting
- `get_transcript` — Return the word-for-word transcript one page at a time, filtered by speaker, time range, or matching phrase with surrounding context.
- `get_action_items` — List next steps agreed in a meeting with owner, status, priority, and due date.
- `get_scorecard` — Return overall score (/100) and per-criterion scores (/5) with feedback (when the meeting template includes a scorecard).

### 3. Tasks
- `list_tasks` — List tasks across meetings (soonest due first), filtered by status, due date, text, or owner.
- `create_task` — Create a task (linked to a meeting or standalone); notifies assigned teammates and may sync to Jira or Asana.
- `update_task` — Update task status, due date, owner, or priority, or archive it.

### 4. Report templates
- `list_templates`, `get_template` — List templates (single prompt or multi-section) and read one in full.
- `create_template` — Create a template from your own prompt.
- `generate_template_with_ai` — Generate a template from a short description (same as *Generate with AI* in the app).
- `update_template` — Edit a template's title, prompt, sections, or *"when to apply"* description.
- `duplicate_template` — Clone a built-in or team template so you can edit it.
- `run_template` — Rewrite a meeting's report using a different template (replaces the current report).

### 5. Fixing a meeting
- `rename_record` — Rename a meeting.
- `rename_speakers` — Map speaker labels to real names (e.g., *"Speaker 2 = Jane Doe"*). Re-run `run_template` afterward to refresh the report.

### 6. Contacts
- `search_contacts`, `create_contact` — Find and add contacts (requires email or phone number; duplicates are rejected).

## Typical Uses

- **Prep for a call:** Pull recent conversations with a prospect and what was promised.
- **Track objections:** Find objections raised across multiple calls in a given period.
- **Monitor execution:** Track overdue team tasks across meetings.
- **Scale reporting:** Build custom templates in bulk for a new industry or workflow.

## Limits

- Only the meeting owner can rename a meeting (`rename_record`), rename speakers (`rename_speakers`), or rewrite its report (`run_template`).
- Depending on teamspace settings, only the meeting owner may be able to view `get_scorecard`.
- Built-in and team-managed templates cannot be edited directly — use `duplicate_template` first.
- The MCP server cannot start a recording, delete a meeting, move a meeting to a folder, or share a meeting.

## Setup

### Claude (Web & Desktop)
1. Open Claude → **Customize > Connectors**
2. Add custom connector URL: `https://mcp.noota.io/mcp`
3. Authorize with your Noota account

### Gemini CLI / MCP JSON Config
```json
{
  "mcpServers": {
    "noota": {
      "url": "https://mcp.noota.io/mcp"
    }
  }
}
```

## Security & Residency

- **ISO 27001 and SOC 2 Type II certified** in Noota's own name
- **Zero AI model training** on customer meeting data across all plans (including Free)
- **Standard plans:** Hosted in the EU on Google Cloud (Belgium and Netherlands), with EU-only AI processing
- **Enterprise Sovereign France:** Hosted in France on Scaleway (Paris) and Bleu, SecNumCloud-compatible

[Website](https://www.noota.io) · [Bot-Free Desktop App](https://www.noota.io/desktop-app) · [Help Center](https://helpcenter.noota.io/en) · [Trust Center](https://trust.noota.io)

<!-- Noota MCP Server -->

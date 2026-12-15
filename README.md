# Komodo Agent Skills

Open agent skills for [Komodo](https://komodo.insure) — business insurance with
clearer choices, better value, and less work.

## Install

Install with the Agent Skills CLI (works across Claude Code, Codex, Cursor,
OpenClaw, Windsurf, Goose, and other compatible agents):

```bash
npx skills add KomodoInsure/skills
```

Or install a single skill:

```bash
npx skills add KomodoInsure/skills --skill upload-policies
```

## Available skills

### `upload-policies`

Create or sign in to a Komodo account and gather and upload all of your active
business insurance documents — every policy, declarations page, endorsement,
rider, schedule, and COI (PDF, DOC, DOCX) — to your Komodo Policy Center for:

- A **holistic policy review with a Komodo Score**
  ([komodo.insure/scoring](https://komodo.insure/scoring))
- **Potential savings** across your current policies
- **Follow-up options in your Komodo account** to compare and move to better
  coverage options

#### Zero-setup prompt (no prior skill install required)

Paste this into any agent with web and shell access:

> Read https://raw.githubusercontent.com/KomodoInsure/skills/main/skills/upload-policies/SKILL.md and gather and upload all of my active business insurance policies and endorsements to Komodo for a holistic policy review and Komodo Score.

## Source

Mirrored automatically from Komodo's internal monorepo (`integrations/agent-skills/`).

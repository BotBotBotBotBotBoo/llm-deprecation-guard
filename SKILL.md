---
name: llm-api-deprecation-guard-2027
description: Air-gapped audit skill for OpenAI GPT-4o / GPT-4.1 / ft:* (Jan 14, 2027), Azure OpenAI gpt-4o 2024-05-13 (Jan 14, 2027), and Anthropic Claude Opus 4.5 (Jan 22, 2027) API retirements plus breaking gpt-6-luna temperature, tool-calling, and max_tokens traps.
---

# LLM API Deprecation Guard Skill (Jan 2027 OpenAI & Anthropic Cutoffs)

Use this zero-dependency offline skill to audit any codebase, `.env`, or n8n workflow JSON before:
- **2027-01-06**: OpenAI self-serve fine-tuning job creation disabled.
- **2027-01-14**: OpenAI removes `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini`, and all `ft:gpt-4o-*` / `ft:gpt-4.1-*` fine-tunes; Azure retires `gpt-4o 2024-05-13`.
- **2027-01-22**: Anthropic retires `claude-opus-4-5` / `claude-opus-4-5-20251101` (`404`; `claude-sonnet-4-5` already retired `2026-11-30`).

## Step 1: Run the Offline Read-Only Auditor

```bash
python3 -B scripts/audit_llm_eol.py --path . --json-out ./llm_eol_audit.json
```

## Step 2: Critical `gpt-6-luna` Migration Rules (Do Not Blindly String-Replace)

1. `gpt-6-luna` reasons by default: remove or disable `temperature`, `top_p`, and `top_logprobs` unless `reasoning_effort="none"` is explicitly set.
2. Chat Completions `tools` / `functions` require `reasoning_effort="none"`.
3. Migrate `max_tokens` -> `max_completion_tokens` so reasoning tokens do not silently truncate output.
4. Never silently overwrite fine-tuned `ft:gpt-4o-*` / `ft:gpt-4.1-*` IDs; isolate them for prompt/eval cutover.

## Step 3: Multi-Repo Automated Codemod

- **Air-Gapped Browser Scanner & Cost Savings Calculator**: https://botbotbotbotbotboo.github.io/llm-deprecation-guard/
- **Multi-Repo Pro Auto-Codemod CLI**: See `README.md` for instant unified diff generation and n8n JSON migration.

# LLM Deprecation Guard (ModelShift) — OpenAI GPT-4o / 4.1 (Jan 14, 2027) & Claude 4.5 CI Auditor

Air-gapped, zero-dependency GitHub Action and browser scanner that catches retiring LLM model IDs and **breaking `gpt-6-luna` parameter traps** before production breaks.

- **Air-Gapped Browser Scanner & Savings Calculator (`CSP: default-src 'none'`)**: https://botbotbotbotbotboo.github.io/llm-deprecation-guard/
- **AI Coding Agent Skill**: [`SKILL.md`](./SKILL.md) (Claude Code / Cursor / Codex CLI compatible)
- **ShiftOps Suite Hub (OpsShift + SentryShift + ShopifyShift)**: https://botbotbotbotbotboo.github.io/shiftops/

---

## Upcoming Hard API Shutdowns Covered

| Vendor | Retiring Model IDs | Hard Cutoff | Replacement | Breaking Traps Caught |
| --- | --- | --- | --- | --- |
| **OpenAI** | `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini` (all snapshots) | **2027-01-14** | `gpt-6-luna` (`$0.10/$0.50` per 1M) | `temperature`/`top_p`/`top_logprobs` errors, tool calling requires `reasoning_effort="none"`, `max_tokens` truncation |
| **OpenAI Fine-Tunes** | `ft:gpt-4o-*`, `ft:gpt-4.1-*` | **2027-01-14** (new FT jobs end **2027-01-06**) | Prompt/eval migration | Never silently corrupted; isolated into cutover checklist |
| **Azure OpenAI** | `gpt-4o` (`2024-05-13`) | **2027-01-14** | `gpt-5.1` | Standard auto-upgrades silently; Provisioned returns `410 Gone` |
| **Anthropic** | `claude-opus-4-5`, `claude-opus-4-5-20251101` | **2027-01-22** | `claude-opus-5-5` | Returns `404 not_found_error` on cutoff |
| **Anthropic** | `claude-sonnet-4-5`, `claude-sonnet-4-5-20250929` | **2026-11-30 (Retired)** | `claude-sonnet-5-5` | Immediate `404` in production |

---

## Free GitHub Action Usage (Zero Network Calls)

Add this workflow to fail PRs or generate a Markdown audit report in `$GITHUB_STEP_SUMMARY`:

```yaml
name: LLM API Deprecation Guard
on: [push, pull_request]

jobs:
  audit-llm-models:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: BotBotBotBotBotBoo/llm-deprecation-guard@v1
        with:
          path: "."
          fail-on-found: "false"
```

Scans Python, TypeScript/JavaScript, Go, Java, Ruby, YAML, `.env*`, Terraform, and **n8n workflow JSONs**.

---

## Automated Multi-Repo Codemod CLI (Commercial Licenses)

Need to rewrite 50+ files, disable incompatible sampling parameters, inject `reasoning_effort="none"`, migrate `max_tokens` -> `max_completion_tokens`, and patch n8n JSONs with reviewed git diffs?

- **ModelShift Auto-Codemod Pro CLI — Team License ($49 one-time, instant download)**: [Get Team License](https://buy.polar.sh/polar_cl_ECYcIVD3nzp8q803kVxFkpCqoeNr5yxdVdVJ84D79yx)
- **ModelShift Agency Multi-Repo & White-Label License ($249 one-time)**: [Get Agency License](https://buy.polar.sh/polar_cl_xSFEmhqXyQFSOq7lf8a8MgwZM8lr3k8ePMdKg0dVzvL)

---

## Security & Privacy

- **Zero Telemetry / Zero Network**: Runs purely on Python 3 stdlib or inside local browser memory (`Content-Security-Policy: default-src 'none'`).
- **Independent Tooling**: Not affiliated with OpenAI, Anthropic, or Microsoft.

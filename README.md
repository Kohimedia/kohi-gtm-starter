# Kohi GTM Starter

A founder-led go-to-market workflow for the first 100 customers: customer discovery, warm introductions, founder-reviewed outreach drafts, follow-up tracking, morning queues, and weekly reviews. [`SKILL.md`](./SKILL.md) equips an AI agent to research and prioritise prospects, prepare outreach, design hypothesis-driven interviews, and keep a measurable early-sales cadence.

The agent handles research and preparation. The founder reviews, personalises, sends, and owns every external communication.

## What it does

Sets up a private, measurable early-customer workflow in two distinct modes:

- **Discovery** — test a stated hypothesis about buyer behaviour with recent, concrete examples from warm contacts first.
- **Sales** — qualify buyers toward a specific next step: an introduction, trial, or commercial conversation.

Both modes share one private pipeline with honest states (researched, draft ready, send pending, confirmed sent, replied, interview booked/completed, not a fit, do not contact), a morning queue, and a weekly review report. Discovery and sales queues, drafts, and metrics stay separate.

## When to use

- You are working toward your first customers and need a process instead of ad-hoc outreach.
- Warm introductions exist but nobody tracks who should reach out, about what, or what happened next.
- You have a hypothesis about how buyers work today and need real examples to test it.
- Replies, follow-ups, and interview preparation keep slipping because they live in chats and memory.

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/kohi-gtm-starter` | `.claude/skills/kohi-gtm-starter` |
| OpenAI Codex | `~/.agents/skills/kohi-gtm-starter` | `.agents/skills/kohi-gtm-starter` |
| OpenCode | `~/.config/opencode/skills/kohi-gtm-starter` | `.opencode/skills/kohi-gtm-starter` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/kohi-gtm-starter.git ~/.claude/skills/kohi-gtm-starter
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/kohi-gtm-starter.git ~/.agents/skills/kohi-gtm-starter
```

Older Codex builds read `~/.codex/skills/kohi-gtm-starter` instead. If Codex does not detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/kohi-gtm-starter.git ~/.config/opencode/skills/kohi-gtm-starter
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is model-agnostic and follows the Agent Skills standard.

## Example

Fictional worked example (full version in `examples/example-output.md`): a founder building a shift-handover tool for maintenance teams starts in discovery mode.

- **Hypothesis:** missed handoffs come from information spread across tools, rather than unclear ownership.
- **Warm queue first:** one fictional shift lead with a verified public profile and a named mutual contact; status `draft_ready`, owner = founder.
- **Discovery opener (draft, not sent):** "Hi Priya, I saw your team offers an on-call shift handover playbook. Could I ask you a couple of questions about how your team handles unresolved jobs at shift change? I'm building something for maintenance teams and want to understand how the work happens today."
- **Three interview questions:** reconstruct the last unresolved job passed between shifts; what information the incoming shift had and how they found it; where the handoff got stuck and who picked it up.
- **Handoff:** the channel does not support authorised agent sending, so the founder sends the copy-ready text at the verified link. Expected result: one recent handoff example — enough to decide whether to ask for more detail.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See `evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 92.4) on 2026-12-09.

## Regional notes

- Malaysia-first by default: Malaysian buyers, companies, and channels; RM, Malaysian dates, and BM/EN used naturally.
- Personal data is handled PDPA-aware: minimise, redact, and require a lawful basis before using any third-party service.
- Company identity is verified against permitted registries (for example SSM) rather than assumed from a profile.
- Tax treatment (SST, e-Invoice) is never asserted by the skill; confirm current LHDN guidance or a qualified accountant.
- WhatsApp is treated as consent-first and common; sensitive items move to a secure channel.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).

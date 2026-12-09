---
name: kohi-gtm-starter
description: "Sets up and runs a founder-led go-to-market workflow for the first 100 customers: define market, hypothesis and ICP, prioritise warm introductions, research prospects from permitted sources, draft founder-reviewed outreach, design hypothesis-driven discovery interviews, and run morning and weekly reviews. Use when a founder wants a measurable early-customer process with no automated sending, no invented evidence, and full founder control of relationships, approvals and positioning."
license: MIT
metadata:
  version: "1.0.0"
  category: "gtm-strategy"
  market: "Malaysia-first"
  repository: "https://github.com/Kohimedia/kohi-gtm-starter"
---

# First 100 Customers

## Working style

- When the user gives a concrete task, produce the best draft you can from the information provided. Do not stop at a questionnaire. Ask only for inputs that would materially change the next decision, keep unknowns visible, and list assumptions clearly.
- If a tool, connector, scheduler, or export is not available, complete the supported steps and leave a focused handoff. Mark untested items "not tested live". Never report an external action or outcome as completed without evidence.
- Never invent facts, names, numbers, relationships, or results. If a fact is missing, say so.
- The founder stays in control of relationships, approvals, positioning, and every send. Drafts only, unless a specific action has passed all authorization checks and the user has confirmed it.
- Before you finish, check every required output section and every gate in this skill. Do not omit a section because input was partial; mark it "not provided" or "unknown".

## What it does

Help a founder learn what buyers need and win early customers through a measurable process: set up the project once, keep working data private, start with warm discovery, research cold prospects only where useful, draft founder-reviewed outreach, design hypothesis-driven interviews, process replies honestly, and run a morning queue plus a weekly review.

The skill keeps two modes distinct. **Discovery** learns from actual behavior and tests a stated hypothesis; an interview invitation is never turned into a sales pitch. **Sales** qualifies a buyer toward a specific next step such as an introduction, trial, or commercial conversation. If the user wants both, keep queues, drafts, and metrics separate, and never switch a contact from discovery to sales without the user's direction.

**Non-goals:** it does not send messages, automate a platform, scrape profiles, invent prospects or evidence, or replace founder judgment. It prepares research, drafts, queues, questions, and reviews; the founder reviews, personalizes, sends, and owns every external communication.

## When to use

**Use when:**
- A founder is working toward their first customers and needs an ordered, measurable process.
- Warm introductions exist but nobody tracks who should reach out, about what, or what happened next.
- A hypothesis about buyer behavior needs testing through recent, concrete examples.
- Outreach drafts, follow-ups, replies, and interview preparation need one private queue instead of scattered chats and memory.
- A morning queue and weekly review would stop replies and due follow-ups from slipping.

**Do not use when:**
- The need is only to define the ICP on paper — use `icp-builder` first, then return here to run the workflow.
- The need is one prospect deep-dive — use `account-research-brief`.
- The need is only to write the channel asset — use `cold-email-sequence` or `whatsapp-sales-scripts` for the draft, then track it here.
- The need is only to prepare for one agreed call — use `discovery-call-prep`.
- The need is recurring pipeline reporting — use `weekly-gtm-report-card`; this skill's weekly review covers discovery/sales learning, not general reporting.

Trigger phrases: "first 100 customers", "find my first customers", "plan customer discovery", "draft warm outreach", "what should I do this morning for sales".

## Workflow

### 1. Choose a mode and discover capabilities

Confirm whether the current work is discovery, sales, or both (kept separate). Inspect the available connectors, browser, file storage, scheduler, and notification channels. Verify capabilities by action, account, and platform; a connected account does not imply access to every feature or permission to act. Prefer supported native integrations. If a capability is absent, finish the supported steps and hand off the rest instead of stopping.

### 2. Set up the project once

Read context the user already supplied. Ask only for missing inputs that affect the next decision, and record unknowns instead of filling gaps.

- **Product:** name, separate repository name if relevant, website, one-sentence description, workflow, customer outcome, alternatives, positioning, pricing or business model if the user states it, evidence and limitations.
- **Audience:** buyer role, company type and stage, industry, geography, business model, triggers, decision makers, exclusions — with why each requirement matters.
- **Discovery:** hypothesis, what would support or challenge it, relevant behavior and time window, target number of interviews, and the decision the research informs.
- **Sales:** value proposition, channels in priority order, capacity, approved outreach scope and follow-up limits, and claims the founder can support.
- **Preferences:** language rules, local timezone, morning review time, weekly review day and time, destination, private workspace, accessibility or handoff needs.

Show material changes to targeting, claims, or outreach scope for approval before applying them. Research and preparation inside the already-agreed scope needs no repeated permission.

Blank configuration (preferences only — never permission):

```yaml
mode: null
product: { name: null, website: null, summary: null, repository_name: null }
audience: { include: [], exclude: [] }
discovery:
  hypothesis: null
  supporting_evidence: null
  challenging_evidence: null
  lookback_days: null
  interview_target: null
outreach:
  channel_order: []
  language_preference: null
  language_signals: []
  follow_up_cap: null
reviews:
  timezone: null
  morning: { weekdays: [], local_time: null }
  weekly: { weekday: null, local_time: null }
  destination: null
  suppress_if_unchanged: true
```

Determine authorization from the user's actual instruction and the environment, never from this config alone.

### 3. Store working data privately

Reuse the user's existing private workspace. If local files are supported and no structure exists, create a private `gtm/` workspace without overwriting data; if local storage is unavailable, use an authorized private document, database, or equivalent. Keep the public skill separate from operational files.

Suggested private files: `PROFILE.md` and `ICP.md` (product, audience, evidence, constraints); `HYPOTHESES.md` (hypotheses, criteria, evidence, decisions); `PIPELINE.csv` (contact, role, company, source/date, fit, relationship owner, status, next action); `MESSAGE-PLAYBOOK.md` (approved style, drafts, language decisions); `ACTIVITY.md` and `MEETINGS.md` (confirmed events and interviews); `CONFIG.md` and `SCHEDULE.md` (settings and the verified schedule registry); `DAILY-QUEUE.md` and `NEEDS-INPUT.md` (priorities and unresolved inputs).

For each prospect record the permitted professional source and check date; approved channel and language; relationship strength and whose relationship it is; eligibility, evidence, and unknowns; latest confirmed status, next action and date; and suppression flag. Record a work email and its verification status only where useful and allowed. Store credentials only in an approved secret store; never in pipeline files or drafts.

Keep these states distinct: `researched`, `needs_review`, `draft_ready`, `send_pending`, `sent_confirmed`, `replied`, `interview_questions_sent`, `interview_booked`, `interview_completed`, `not_a_fit`, `do_not_contact`. Message submission, delivery, reply, and completed interview are different events. An invitation to write questions is a reply, not an interview and not a booking.

### 4. Check what can be automated — per action

For every action (searching, reading, opening links, composing, sending, scheduling), verify three things independently:

1. The available tool or integration supports that exact action on the intended account.
2. The platform and applicable rules permit it through that mechanism.
3. The user has authorized this action, including account, recipients, and scope, and any required confirmation is complete.

Authorization to read is not authorization to write or send. Never bypass authentication, CAPTCHAs, paywalls, rate limits, or platform controls. Respect privacy, terms, and outreach rules, and honor opt-outs across the workflow. If a check fails, finish the permitted parts and state exactly what remains. Never repeat an uncertain send; check for confirmation first. Distinguish "accepted by the tool" from "confirmed delivered".

### 5. Set up two recurring reviews

Install only the **morning queue** and the **weekly review**, at the confirmed times, timezone, and destination. Do not hard-code a city or local hour. Use the native scheduler when available; otherwise an approved persistent scheduler, or leave an on-demand checklist. Before creating anything, look for existing jobs; inspect the scheduler's actual schema before using it. After setup or a change, verify each job and its next run in the scheduler, record them privately, and report what is and is not live. Do not announce success from a create response alone.

- **Morning queue:** surface replies, upcoming commitments, due follow-ups, and the most useful next actions.
- **Weekly review:** summarize verified results, evidence about hypotheses, and one experiment for the next week.

A per-meeting reminder is optional, only if requested or covered by existing approval, and only after a booking is confirmed. It is not a third recurring review. Do not install a midday sweep or an end-of-day review, and do not change previously configured schedules without the user's direction. If nothing meaningful changed and nothing is due, update the private record if useful and send no notification. If a review was missed, roll its still-relevant work into the next review instead of stacking alerts.

### 6. Start with warm discovery

Start with the founder's and team's direct relationships, then introductions through mutual contacts. Use authorized contact exports as input and deduplicate against the existing queue. A name in an export does not prove the relationship is warm: record who actually knows the person and who should reach out. Keep cold prospects in a separate queue, and avoid asking people who already participated to do a first interview again.

Verify role, company, audience fit, and the behavior or buying stage you need to learn about. Record public evidence separately from hypotheses and self-reported activity. A live website, a free pilot, or a historical trial is not evidence of a recent personal attempt to sell; preserve retrospective candidates separately when they can still help. For each candidate give name, role, company, permitted profile link, evidence and date, fit reason, unknowns, and a tailored angle. Rank by relationship, qualification, and usefulness. Start with a small batch rather than padding the list — a possible discovery experiment is five qualifying conversations about behavior in the last 14 days; use the user's actual target and time window when set.

### 7. Cold research and enrichment, only where useful

Keep cold research separate from the warm queue. Use it when the user requests it or the agreed plan calls for it. Use permitted company sites, registries, published interviews, professional pages, and public sources. Use Apollo for company or business-contact discovery when supported and authorized; use Firecrawl for permitted public company research when supported. Discover the actual tools and schemas rather than assuming they are installed. Ask before adding an account, buying enrichment, or incurring charges.

For a cold batch: apply explicit company filters; choose the relevant role; verify product and buyer evidence; record sources, dates, and unknowns; deduplicate; then rank for review. Never label a guessed address as verified, and never recommend extra volume at the expense of fit.

### 8. Work in LinkedIn and other channels — manual handoff by default

Apply the per-action checks in step 4 to LinkedIn, email, and every other channel. If a supported and permitted mechanism exists for an authorized action, carry it out within the approved scope. Otherwise prepare the next step instead: one verified deep link, a separate copy-ready draft, and a clear handoff. Open an exact URL for user takeover on request where permitted.

For LinkedIn specifically: do not automate browsing, profile collection, connection requests, or messaging, and do not treat a browser, login, or extension as permission to automate the site. If in-platform search, collection, or messaging is not supported and permitted in the current setup, use permitted external sources and leave the in-platform step to the user with a link and draft.

For language, prioritize explicit user direction and the recipient's established correspondence language. Otherwise use reliable professional evidence such as a listed language, public writing, or location-based work history if the user enabled that signal, and mark indirect evidence as indirect. Never infer language solely from a name, nationality, or birthplace. If uncertain, use the agreed fallback or provide alternatives when that helps.

### 9. Draft and follow up

Use the chosen mode and the user's approved voice. Give message text separately from the link or rationale so it can be copied. Do not imply a relationship, pain, or result you cannot support.

- **Discovery opener:** greet by name, refer to one verified detail, ask one low-pressure question, and briefly explain what you are learning. Do not pitch a feature or ask for a call by default. Fictional example: "Hi [Name], I saw your team offers an on-call shift handover playbook. Could I ask you a couple of questions about how your team handles unresolved jobs at shift change? I am building something for maintenance teams and want to understand how the work happens today."
- **Sales opener:** mention one evidence-backed trigger or a plainly labelled hypothesis, one plausible outcome, and one clear next step. Keep cold email to about 75 words or less unless the user directs otherwise.
- **Follow-up:** start the clock only once the initial action is confirmed; never follow up on a draft. Each follow-up gives a new reason to answer, such as a sharper question or a relevant verified resource. Follow the configured channel limits and user-approved schedule. Stop on opt-out, refusal, or clear lack of interest. A reply takes priority over any scheduled sequence.

Send only when the step-4 checks and confirmation requirements are satisfied. If a send is uncertain, check its status and avoid duplicates.

### 10. Process replies

Classify each reply as willing to answer in writing, willing to talk, question, objection, referral, later, negative, opt-out, or unclear. Summarize the stated intent, log what is verified, and choose one next action. Do not infer interest from a connection acceptance. If someone offers to answer in writing, use that channel rather than adding a call. If only the user can act there, give them a single copy-ready message. Keep opt-outs suppressed and record any agreed follow-up timing.

### 11. Design interviews from the hypothesis

Use the user's product description, hypothesis, and decision to make. State privately what would support the hypothesis, what would count against it, and what a recent concrete example could reveal. Convert those into **three initial open-ended questions** using the participant's own words, without leading questions and without assuming a problem or purchase happened.

A useful starting pattern is: reconstruct one relevant event; understand the actions, tools, or alternatives; then learn what changed, what got stuck, or what the outcome was. Adapt it to the hypothesis — for a different hypothesis, ask about different behavior. Keep optional prompts in reserve, normally no more than ten questions in a single block. If the user provides an interview guide, use it where relevant without inventing its contents.

For an agreed call, verify participant, date, time, timezone, and link, and prepare a short brief with pertinent evidence, open questions, and the decision the interview informs. If the conversation is asynchronous, prepare the questions without a booking or reminder. Record evidence for and against the hypothesis, separating observed facts, reported behavior, and inference, and note what remains unknown. One answer is never proof for the entire audience.

Fictional example: product that helps maintenance teams hand off unresolved work between shifts; hypothesis that missed handoffs come from information spread across tools rather than unclear ownership; decision whether to test a shared view or an ownership workflow.

1. Walk me through the last unresolved job that passed from one shift to another. What happened?
2. What information did the incoming shift have, and how did they find it?
3. Where, if anywhere, did the handoff get stuck? How did the team decide who would pick it up?

### 12. Run the reviews

**Morning:** check recent replies, confirmed bookings, and preparation deadlines, then due follow-ups. If useful, propose up to three warm next actions. Do not create more research just to fill the queue. Draft the material needed for the next action. Skip the message entirely when there is no new or due work.

**Weekly:** report new verified research, qualified candidates, confirmed sends, replies, and completed interviews or sales events. Show unknown data as unknown, not zero. Use conversion rates only with meaningful denominators, and do not mix discovery and sales results. Identify what supported or challenged the hypothesis, then propose one experiment and the observable result that would inform a decision. Avoid repeating a morning update unless new context changes the next step.

### 13. Prioritize and explain every next action

Order the queue: active replies; booked interviews and deadlines; due follow-ups; approved warm outreach; new research. Prefer actions that unblock a decision or protect a relationship. For each recommended action include:

- **Action:** the smallest concrete step, with a direct link or draft if relevant.
- **Owner:** agent or user, and why a handoff is needed if applicable.
- **Why now:** the reason this step matters, tied to the current hypothesis, opportunity, or deadline.
- **Expected result:** an observable output or decision, not a promised outcome.

Fictional example: **Action** — send the three questions in the existing conversation. **Owner** — user, because the channel does not support authorized agent sending in this setup. **Why now** — the contact offered to answer in writing; a call would add effort before the team knows whether it needs one. **Expected result** — one recent handoff example with steps and tools involved, enough to decide whether to ask for more detail. If there is no reply, record "awaiting reply", not "hypothesis tested".

### 14. Public release checklist

Publish only the skill, blank templates, and fictional examples. Exclude real names, profiles, conversations, exports, private prospect or meeting records, project names, internal URLs and paths, account IDs, secrets, and access tokens. Do not copy a real conversation and merely replace its names. Review attachments and repository history separately before making anything public. Do not publish or change access without the user's direction.

## Output format

Follow these labelled sections when producing the workflow outputs; keep discovery and sales in separate blocks when both modes are active.

- **Setup Summary:** mode(s); product and audience in one line each; hypothesis (discovery) or value proposition (sales); channels in priority order; private workspace location; morning and weekly review times with verification state (live / on-demand / not installed); top unknowns.
- **Queue (per mode):** a table with Contact | Role/company | Source + date | Fit reason | Evidence | Unknowns | Owner | Confirmed state | Next action + date. Use only the confirmed states from step 3.
- **Draft block:** channel; recipient; message text on its own (copy-ready); verified detail used; link or handoff note kept separate from the message.
- **Interview block:** hypothesis; what would support it; what would challenge it; decision it informs; three initial questions; optional reserve questions (max ten total); logistics if booked.
- **Morning queue:** replies first, then bookings/deadlines, then due follow-ups; up to three warm next actions, each with Action / Owner / Why now / Expected result. Omit the output entirely when nothing is new or due.
- **Weekly review:** verified research and candidates; confirmed sends, replies, completed interviews or sales events (discovery and sales reported separately); unknowns shown as unknown; hypothesis evidence for and against; one next experiment with its observable decision signal.
- **Handoff block (when the user must act):** exact deep link, copy-ready draft, why the agent cannot complete the step, and the single next action for the user.

## Failure handling

- **Missing tool, connector, or permission:** complete the supported steps (setup, queue, drafts, questions), then give a focused handoff with a verified link and copy-ready text. State exactly what remains and why.
- **Scheduler unavailable or unverified:** do not claim a review is installed. Leave an on-demand morning/weekly checklist, record real times and timezone as preferences only, and report "not live".
- **Existing jobs present:** inspect before creating anything. Never duplicate a job, and never change a previously configured schedule without the user's direction.
- **Platform or login block (login wall, CAPTCHA, rate limit):** stop that external step; do not bypass controls. Prepare the manual handoff instead.
- **Uncertain send:** check confirmation status before any retry. Never repeat a send on uncertainty; record "accepted by tool" separately from "confirmed delivered".
- **Opt-out, refusal, or clear lack of interest:** suppress the contact immediately (`do_not_contact`), stop all sequences, and keep suppression across modes and channels.
- **Unverified evidence:** never label a guessed address, inferred language, export-derived "warm" relationship, or tool-accepted message as verified. Mark it unknown or indirect with its source.
- **No meaningful change:** keep the queue silent. Update the private record if useful; send no notification and create no filler research.
- **Missed review:** roll still-relevant work into the next review. Do not stack backlogged alerts.
- **Partial inputs:** still produce the setup summary, queue skeleton, and question/draft blocks you can support, with missing fields marked "not provided". Hard stops above override this.

## Regional notes

- Malaysia-first by default: Malaysian buyers, companies, and channels; RM and Malaysian dates when the user discusses pricing; Bahasa Melayu and English used naturally as the user and recipient actually write.
- Personal data is subject to PDPA: minimise what you store, redact samples, require a lawful basis, and never put client records into a third-party model or service without one. Messaging channels such as WhatsApp are consent-first; move sensitive items to a secure channel.
- Verify company identity against permitted registries (for example SSM records where identity matters) instead of assuming it from a profile or website.
- Do not assert tax treatment. If e-Invoice or SST comes up, confirm current LHDN guidance or a qualified accountant before stating any threshold, deadline, or treatment.
- Language signals: recipient's established correspondence language wins; then explicit user direction; then reliable professional evidence (listed language, public writing). Never infer language from a name, ethnicity, nationality, or birthplace. Mark indirect evidence as indirect.
- Keep the workflow portable: channels, registries, privacy law, and payment conventions change by country. Swap the local references and re-check platform terms before acting elsewhere.

## References

Dated sources used by this skill are listed in `references/sources.md`. Volatile sources — platform terms, automation rules, registry access, and tax guidance — must be re-checked before use. Platform rules for the channels named here (including LinkedIn's user agreement) govern what may be automated; when this skill and a platform's terms disagree, follow the stricter rule and hand off the step to the user.

## Definition of success

The user knows what to learn or do next, why it matters, what a useful result looks like, and who needs to act. The workflow makes progress with the setup actually available, keeps authorizations and real outcomes distinct, and stays useful without exposing private data or generating repetitive reminders.

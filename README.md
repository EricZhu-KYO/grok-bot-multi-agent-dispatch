# Grok Bot as Commander

Dispatching Codex, CodeBuddy, and Antigravity on a Windows PC

**One-line summary:** A personal workflow in which Grok Bot acts as commander: it plans and writes bounded briefs, dispatches them to Codex, CodeBuddy (the `codebuddy-code` CLI), and Antigravity on a Windows PC, then polls, reviews, and independently accepts the results.

> **Status.** This is a personal, in-use workflow. It is not a public product, and the runtime is not open source yet. This repository holds a sanitized description of how it works. Private project details, local paths, account identifiers, and secrets are omitted on purpose.

## Problem

Grok Bot is strong at planning, routing, and review. The heavy execution — inventories, tests, file edits, and long-running coding work — is often better done by specialized coding agents that already run on the operator's Windows PC and have their own usage quotas.

Those agents have no first-class hook from Grok Bot. Without a dispatch loop, the commander either does the execution itself (costly, and a poor use of its time) or the operator has to copy and paste between tools. The practical need is a repeatable way for Grok Bot to hand off a bounded task, watch it, answer in-scope questions, and accept or reject the result against written criteria.

## How it works

The loop is commander-and-executor, not a swarm of peers. Grok Bot stays on its own cloud computer and never pretends the Windows agents are part of Grok. It writes the brief, chooses the executor, tracks progress, and performs acceptance.

```mermaid
flowchart TD
  User[Operator request] --> GrokBot[Grok Bot commander]
  GrokBot --> Brief[Write a bounded brief]
  Brief --> Route{Route by task type}
  Route -->|Hard or milestone work| Codex[Codex on Windows]
  Route -->|Clear repetitive or local work| CB[CodeBuddy CLI on Windows]
  Route -->|Clear bounded execution| AG[Antigravity on Windows]
  Codex --> Poll[Timer-based status check]
  CB --> Poll
  AG --> Poll
  Poll -->|In-scope question| GrokBot
  Poll -->|Out-of-scope question| Ask[Ask the operator and pause]
  Poll -->|Done| Accept[Independent acceptance]
  Accept -->|Pass| Next[Next step or report]
  Accept -->|Fail, under 3 reworks| Brief
  Accept -->|Fail after 3 reworks| Takeback[Commander takes the hard part]
  Takeback --> Brief
  Codex -.->|Quota exhausted| Fallback[Reroute to CodeBuddy or the commander]
```

**1. Write a bounded brief.** Every task states five things: the goal; which directories may be changed and which must not be touched; where to stop; the acceptance criteria; and what the final handoff must include (files changed, test results, and anything left unfinished). Audit work is marked read-only and must not modify files. Out-of-scope actions — deletion, publishing, changing the agreed scope — require the operator's own approval. Another agent's "ok" does not count.

**2. Route the work.** Hard or milestone tasks go to Codex and are queued into an existing desktop-client thread; one thread runs only one task at a time, and the previous turn must have finished before the next is sent. Clear, repetitive, or local lookup work goes to CodeBuddy via its `codebuddy-code` CLI, run headless (no visible window), usually on locally hosted models, with results written to disk. Clear, bounded execution can go to Antigravity, driven through its bundled command-line control tool by a wrapper script, using the Google account already signed in inside the app (no API key is required).

**3. Check on a timer.** After dispatch, a tracker inspects progress about every 15 to 20 minutes for Codex, and about every 10 to 20 minutes for Antigravity. Each check reads only what is needed. If the executor asks a question that is already in scope, the commander answers and the work continues. If the question is out of scope, the commander tells the executor to wait and asks the operator. If the executor stalls or drifts, the commander sends a corrective follow-up without waiting for the operator.

**4. Accept independently.** Completion is not taken from the executor's self-report alone. The commander checks that expected files exist, that checksums match where they were required, that tests or outputs were verified, that writes stayed inside the allowed set, and that frozen files were not touched. For important audit work, a second read-only pass may be used.

**5. Rework, or take the task back.** If acceptance fails, the commander sends a precise rework brief. After three unsuccessful rework rounds on the same task, the commander takes the work back, resolves the hard part, then resumes normal dispatch. Only remaining blockers or major changes go to the operator.

**6. Fall back when a quota runs out.** If Codex usage is exhausted, the work is rerouted to CodeBuddy or done by the commander itself.

**7. Stay out of the operator's way.** On weekday daytime, progress is journaled rather than pushed to the operator; a summary is given at night or when asked. Overnight, the commander keeps work moving and batches blockers for later review. Decisions from the operator are recorded verbatim in versioned notes; open items live on a single list.

## How Grok is used

Grok is the commander, not a hidden backend behind another product.

- **Grok Bot** does the planning, routing, confirmation handling, and final acceptance. This is the core use of Grok in the workflow.
- **The Bot's own computer** is used to write briefs, poll status, read artifacts, and run independent checks.
- **The Windows agents are executors.** They spend their own usage quotas on inventories, tests, and implementation. Grok decides what "done" means.
- This application is about the orchestration workflow. It does not claim that the underlying domain project is itself a Grok API product.

## Results so far

Only checks that were actually run are listed. There is no verified total task count or success rate, so none is claimed.

- **2026-10-25 (Asia/Shanghai).** The dispatch and inspection practice was written down and shared across the operator's Grok Bot assistants. It has five parts: how to write a brief and dispatch; how to check every 15 to 20 minutes; how to handle confirmation questions; how to accept independently; and how to journal work and record decisions.
- **2026-10-24 to 2026-10-25 (Asia/Shanghai).** The CodeBuddy CLI path was verified end-to-end on the Windows PC: headless execution, local models, results written to disk. After a later CLI upgrade, the path was re-verified on 2026-11-26 and 2026-11-27; local models and web search both completed successfully in those checks, and the test runs reported zero cloud usage. One engineering lesson: the Windows `.cmd` wrapper truncates multiline prompts, so the Node.js entry is invoked directly.
- **2026-11-23 (Asia/Shanghai).** The Antigravity path was verified. A first remote ping returned in about 1 second. A small file-write task finished in 47 seconds; the commander checked the file content and byte size. Command-line model aliases were tested; the wrapper now warns if the runtime silently falls back to the default model (this can happen when a name is wrong or a quota is short, and the tool does not always surface an error). A vaguely scoped trial browsed adjacent folders, so later briefs pin directory boundaries tightly.
- **Ongoing use.** The workflow is used on a large domain knowledge-base and reasoning-engine project with three parallel development lines, for inventories, tests, implementation, and acceptance.

## What I'd build next with early access

- A sanitized, reusable public toolkit for the dispatch / poll / accept loop, if the operator agrees to release it, with no private paths or project data.
- A lightweight status view, so unattended runs are easier to inspect and less commander usage is spent on polling.
- Heavier use of early Grok models in planning and independent acceptance.
- An optional Grok API executor, for tasks that should stay inside the Grok ecosystem alongside the Windows agents.
- A short public demo on a dummy repository, not on the private project.

## Feedback I can give

- Grok Bot already works well as a commander, but it has no first-class way to drive third-party coding agents on a user's Windows PC. The glue — queue a brief, detect completion, parse the handoff, and accept independently — had to be built by hand.
- Checking every 15 to 20 minutes is a tradeoff between waiting and spending commander usage on polls. A callback or structured status hook for long-running external work would help.
- Executors' self-reports are not enough. Independent acceptance, written criteria, and tight directory boundaries materially change the quality of the result.
- Silent model fallback in a third-party tool is a reliability issue that a wrapper can detect only if it checks which model actually ran.
- Unattended overnight operation, and "don't interrupt the operator during the workday," are real requirements, not polish.
- I can keep reporting how Grok Bot behaves as an orchestrator over continued real use: brief quality, confirmation handling, acceptance misses, and fallback when another agent's quota runs out.


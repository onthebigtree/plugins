---
name: fable-advisor
description: Use only when the user explicitly invokes this skill, writes $fable-advisor, or explicitly asks Codex to consult Fable, ask Claude/Fable for advice, get a Fable plan, or use Fable as a planning or review advisor before Codex executes or reviews complex work. Do not trigger implicitly just because a task is complex.
---

# Fable Advisor

## Overview

Use Fable as a planning and judgment advisor before Codex executes a complex task. Codex remains responsible for deciding what to do, editing files, running checks, and reporting results.

## Invocation Contract

- Use this skill only after the user explicitly invokes it, asks for it, or writes `$fable-advisor`.
- Do not use it for ordinary implementation, routine debugging, or short questions.
- Do not let Fable edit files, run tests, commit, deploy, or perform destructive actions.
- Treat Fable's response as advice, not authority. Verify repo facts locally before acting.
- Keep the Fable consultation to one pass unless the user asks for another or the plan has a serious unresolved gap.

## Workflow

1. Collect only the context Fable needs:
   - user request and constraints
   - exact product surface, entrypoint, or behavior being discussed
   - relevant repo paths or files already known
   - current error, failing command, screenshot summary, or observed behavior
   - what Codex has already tried, if anything
   - decisions Fable should advise on

   If the request is ambiguous, either clarify it locally first or include the ambiguity explicitly and ask Fable for a diagnostic plan rather than an implementation plan.

2. Ask Fable for a plan or critique using `claude -p` in planning mode. Prefer passing context in the prompt instead of giving Fable broad workspace autonomy.

   ```bash
   claude -p --model fable --permission-mode plan --output-format json --tools "" <<'PROMPT'
   <prompt>
   PROMPT
   ```

   Always pass multi-line or long prompts through stdin or a here-doc. Do not pass a large multi-line prompt as a single shell argument. If the CLI reports `Input must be provided either through stdin or as a prompt argument`, fix the invocation once with the here-doc form and retry.

   Use Fable 5 only: start with `--model fable`; if that alias is unavailable, try `--model claude-fable-5`. Do not silently switch to Sonnet, Opus, or any other model unless the user explicitly approves. If the command reports that Fable usage credits are exhausted, report that exact blocker and do not pretend consultation happened.

   Bound the wait. If the command keeps running with no output after about 90 seconds, interrupt it, report that Fable did not return in time, and continue only if the user's requested Codex work should still proceed.

3. Ask for structured advice:

   ```text
   You are Fable acting as an advisor to Codex.
   Do not edit files, run tools, or execute the task.
   Given the context below, return:
   1. recommended approach
   2. risks and traps
   3. smallest useful task breakdown for Codex
   4. checks Codex should run
   5. any assumptions that must be verified locally
   Context:
   <concise context>
   ```

4. Review Fable's advice before acting:
   - discard claims not supported by local code or runtime evidence
   - keep the scope narrow
   - translate the advice into Codex's own implementation plan
   - continue with normal Codex execution and verification

## Prompt Templates

Use this planning prompt for diagnosis, planning, or task breakdown:

```text
You are Fable acting as a read-only planning advisor to Codex.

Codex will execute the work. Your job is to improve the plan, expose risks, and identify checks. Do not claim to have inspected files unless the relevant snippets are included below. Do not ask Codex to do broad, vague exploration if a narrower next step is possible.

User request:
<request>

Known context:
<repo paths, snippets, failures, constraints>

What Codex needs from you:
- recommended approach
- risks and likely failure modes
- task breakdown suitable for Codex
- validation/check commands or evidence to gather
- assumptions Codex must verify before editing or shipping
```

Use this review prompt when the user asks whether an existing change, branch, commit, diff, or plan is correct:

```text
You are Fable acting as a read-only review advisor to Codex.

Codex will decide the final review. Do not edit files, run tools, or claim you inspected anything beyond the snippets below. Prioritize concrete bugs, regressions, missing checks, and false confidence.

User request:
<request>

Change under review:
<repo, branch, commit, changed files, goal>

Evidence included:
<diff summary, relevant snippets, tests/checks already run, runtime observations>

What Codex needs from you:
1. recommended review verdict
2. concrete risks or bugs with file/function references from the included evidence
3. checks that would prove or disprove each risk
4. whether the change is sufficient for the reported problem or still incomplete
5. assumptions Codex must verify locally
```

## Result Handling

- Summarize only the Fable advice that affects execution.
- Do not paste raw JSON unless the user asks.
- If Fable's advice conflicts with local evidence, state the conflict and follow local evidence.
- If Fable returns an over-broad plan, narrow it before implementation.
- If consultation fails, mention the exact failure and proceed only with the user's requested Codex work.
- If a Fable command is still running after the interaction ends, treat that as a process failure in your own report; do not leave consultation work unresolved.

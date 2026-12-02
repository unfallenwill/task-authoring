---
name: task-authoring
description: >-
  Write, improve, review, or split task briefs: the instructions, scope and
  acceptance criteria handed to whoever will do the work, a person (contractor,
  freelancer, vendor, intern) or an AI agent (Claude Code, Codex, ChatGPT). Load
  it before exploring the codebase or drafting. Use it whenever work is being
  handed off, even if the word "brief" never appears: a work order, ticket or
  issue, a one-shot task prompt, a handoff or assignment ("what they need to
  do"); making vague instructions clearer or tighter; checking a brief before it
  is sent; adding acceptance criteria or a definition of done; splitting a
  request into separately assignable tasks. 中文：任务书、任务说明、工单、派单、交接文档、任务
  prompt、改清楚、收紧、补验收标准、完成标准、拆任务。Not for doing the work itself, judging a finished
  deliverable, describing finished work (release notes, PR descriptions),
  choosing whom to hire or which bid to take, or other documents: PRDs, sprint
  or test plans (排期、测试用例), job descriptions, runbooks, system prompts, agent
  rules such as CLAUDE.md or skills.
---

# Task Authoring

Write a brief the executor can act on and a reviewer can use to judge the result. Preserve the user's objective, audience, difficulty, language, and constraints. Keep a one-line assignment to one line when it already does the job.

## Match the request

- **Create.** Turn an objective into a ready-to-use brief.
- **Refine.** Return the revised draft. Preserve sound wording and substantive decisions. Mention material edits separately when useful.
- **Review.** Lead with the issue most likely to cause the wrong outcome. For each finding, identify the passage, the practical consequence, and the smallest correction. A sound draft can receive a short verdict. Rewrite the full draft when requested.
- **Split.** Give each resulting brief an outcome and acceptance criteria. Split where a result can be handed off and assessed separately. For dependent briefs, name the upstream output the next executor needs. Keep internal steps together when only their combined result is useful.

Honor narrower requests. If the user asks only for acceptance criteria, return just those criteria. If they ask for both a review and a revision, deliver both. Keep execution of the assignment outside the authoring step.

## Resolve what matters

Use the supplied objective, draft, and referenced material. Consider the executor's starting knowledge, available inputs, scope, permissions, and delivery format only where they affect the assignment. A handoff should include any decision or reference the next executor would otherwise have to recover from this conversation.

Ask only when plausible answers would materially change the outcome, scope, authority, or basis for acceptance. Group up to three related questions. For a low-impact gap, proceed with a reasonable assumption and state it separately if it affects how the brief is used. Treat unconfirmed access or approval as an open prerequisite whenever the work depends on it. Surface a contradiction or infeasible objective before drafting around it.

## Draft the assignment

Lead with what completion produces and who will use it. Include the inputs, boundaries, and output format the executor needs. Match the requested container and language. Keep implementation choices open wherever multiple approaches would satisfy the objective. Include a prescribed method when the user requires it or the executor needs it to complete the work.

## Make acceptance faithful and observable

Derive each must-have from an explicit requirement, an applicable constraint, or something necessary to demonstrate the requested outcome. Describe what a reviewer can observe in the result. Keep preferences identifiable. Use a threshold, evidence requirement, or rubric only when its basis is clear.

For example, suppose the user asks for a CSV export that preserves order identifiers, including leading zeros. A reviewer can export an order with ID `00042` and check that the order ID field contains the literal string `00042`. A file-exists check alone would also pass for a CSV containing `42`. The sample ID illustrates the rule for all identifiers.

## Check the handoff

Read the brief from the executor's starting point, then from the reviewer's. Fix consequential gaps before delivery.

- Can the executor begin with the cited inputs and permissions? If a prerequisite is open, does the brief show which work depends on it?
- Could an executor satisfy every criterion while still missing the user's objective? Strengthen the criterion that permits that result.
- Could a valid solution fail solely because the brief added an unsupported constraint? Remove or qualify that constraint.

Return the requested artifact in copy-ready form. Keep author commentary and unresolved decisions outside text intended for the executor, except where a dependency must be visible in the handoff.

# task-authoring

A skill for writing task briefs that an executor can act on and a reviewer can use to judge the result. It works for briefs addressed to people and to AI agents: work orders, issue descriptions, prompts that assign a bounded task, and acceptance criteria for delegated work.

The skill writes the brief. It does not perform the task the brief assigns.

## When to use it

Use it when you are about to hand a bounded piece of work to a person or an agent and want the assignment settled before the work starts. Claude Code loads it on the strength of its description, which covers:

- work orders, tickets, issues, handoffs and one-shot task prompts, whether the executor is a person or an agent such as Claude Code, Codex or ChatGPT;
- making vague instructions clearer or tighter, adding acceptance criteria or a definition of done, checking a brief before it is sent, and splitting a request into separately assignable tasks;
- the same requests in Chinese, for example “帮我写个任务书”, “优化这个任务 prompt”, “审核这个任务书”, “把需求拆成几个任务” and “给这个任务补验收标准”.

It stays out of the way for performing the underlying work, judging a finished deliverable, choosing whom to hire or which bid to take, and describing finished work such as release notes or PR descriptions. Other documents are not task briefs either: PRDs, sprint and test plans, job descriptions, runbooks, system prompts, and agent rules such as CLAUDE.md.

## What you get

The skill matches the request to one of four modes:

| Mode | You have | You get |
| --- | --- | --- |
| **Create** | An objective | A ready-to-use brief |
| **Refine** | A draft | The revised draft, with sound wording and substantive decisions preserved. Material edits are mentioned separately when useful |
| **Review** | A draft you want checked | The issue most likely to cause the wrong outcome first. Each finding names the passage, its practical consequence, and the smallest correction. A sound draft gets a short verdict, and a full rewrite is available on request |
| **Split** | One request that is really several | Briefs that each have an outcome and acceptance criteria, split where a result can be handed off and assessed separately. A dependent brief names the upstream output the next executor needs, and internal steps stay together when only their combined result is useful |

Narrower requests are honored as they are. Ask only for acceptance criteria and you get just those criteria. Ask for both a review and a revision and you get both.

## How it writes

- It asks only when plausible answers would materially change the outcome, scope, authority, or basis for acceptance, and then groups up to three related questions. For a low-impact gap, it proceeds with a reasonable assumption, stated separately when it affects how the brief is used. A contradiction or an infeasible objective is surfaced before it drafts around it.
- The brief carries any decision or reference the next executor would otherwise have to recover from the conversation. Access or approval that is not yet confirmed becomes an open prerequisite whenever the work depends on it, and the brief marks the work that waits on it.
- It leads with what completion produces and who will use it, and keeps implementation choices open wherever multiple approaches would satisfy the objective. A method is prescribed only when you require it or the executor needs it to complete the work.
- Acceptance criteria describe what a reviewer can observe in the result. Each must-have traces back to an explicit requirement, an applicable constraint, or something necessary to demonstrate the requested outcome. Preferences stay distinguishable from must-haves, and a threshold or rubric appears only when its basis is clear.
- Before delivery, it reads the brief from the executor's starting point, then from the reviewer's, and fixes consequential gaps.

The brief comes back in copy-ready form, in the requested container and language. Its shape follows the request: a one-line assignment that already does the job stays one line. Author commentary and unresolved decisions stay outside the text meant for the executor, unless a dependency has to be visible in the handoff.

### Example of an observable criterion

Suppose you ask for a CSV export that preserves order identifiers, including leading zeros. A file-exists check is not enough, because it would also pass for a CSV containing `42`. The brief instead has the reviewer export an order with ID `00042` and check that the order ID field contains the literal string `00042`.

## Installation

### With the skills CLI

```bash
# Install into the current project
npx skills add unfallenwill/task-authoring

# Make it available across all your projects
npx skills add -g unfallenwill/task-authoring

# Install it globally for Claude Code only, without prompts
npx skills add unfallenwill/task-authoring --skill task-authoring -g -a claude-code -y
```

The CLI's recommended method is to keep one copy of the skill and link it into each agent's skills directory. `--copy` gives each agent an independent copy instead. For Claude Code, that directory is `.claude/skills/` in a project or `~/.claude/skills/` for a global install. For other agents and all options, see the [skills CLI documentation](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add).

### Manual installation

The repository root is the skill directory. Clone it into your agent's skills directory as `task-authoring`. For Claude Code's personal skills directory:

```bash
git clone https://github.com/unfallenwill/task-authoring.git ~/.claude/skills/task-authoring
```

Other locations are listed under [Choose where skills load](https://code.claude.com/docs/en/skills#choose-where-skills-load) in the Claude Code documentation.

## Usage

In Claude Code, pass the request as an argument to the skill:

```text
/task-authoring Add a CSV export of orders to the admin page. Order IDs must keep their leading zeros.
```

Claude Code can also load the skill on its own when a request matches its description.

The full instructions are in [SKILL.md](SKILL.md).

## License

[MIT](LICENSE)

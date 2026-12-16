# Core concept

**Context: & Token**: Càng gần 100%, claude code sẽ dễ quên cuộc hội thoại ban đầu, nên mở cuộc hội thoại mới. số lượng thông tin về lịch sử hội thoại mà bạn có trong cửa sổ trò chuyện hiện tại với version claude hiện tại

**Agentic loop**: include 3 phases: gather context --> take action --> verify results. 

**Model**

**Tool**: The built-in tools generally fall into five categories

| Category              | What Claude can do                                                                                                      |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **File operations**   | Read files, edit code, create new files, rename and reorganize                                                          |
| **Search**            | Find files by pattern, search content with regex, explore codebases                                                     |
| **Execution**         | Run shell commands, start servers, run tests, use git                                                                   |
| **Web**               | Search the web, fetch documentation, look up error messages                                                             |
| **Code intelligence** | See type errors and warnings after edits, jump to definitions, find references (requires **code intelligence plugins**) |

**Work with session:** 
- Claude Code saves your conversation locally as you work. Each message, tool use, and result is written to a plaintext JSONL file under `~/.claude/projects/`, which enables rewinding, resuming, and forking sessions. . Before Claude makes code changes, it also snapshots the affected files so you can revert if needed.
- Sessions are independent. Each new session starts with a fresh context window, without the conversation history from previous sessions.
- **Resume session:** `claude --continue` or `claud --resume`: append new message to the existing conversation.
- **Fork session**: `--fork-session` or `/branch`: copy the history into a new session ID, the original unchanged.

**Work across branch**: `/resume`

**File `CLAUDE.md`**: adds persistent context Claude sees every session
- Tổng quan
- Tech stack
- Quy tắc & rằng buộc
- Workflow
- Lưu ý: không cần viết hoàn hảo từ đầu, có thể bổ sung dần dần

**Skill**: add reusable knowledge and invocable workflows. A skill is a markdown file containing knowledge, workflows, or instructions. You can invoke skills with a command like `/deploy`, or Claude can load them automatically when relevant. Skills can run in your current conversation or in an isolated context via subagents.

**Code intelligence:** connects Claude to a language server for symbol-level navigation and live type errors

**Hook**: automated workflow, run your script, HTTP request, MCP tool call, prompt, or subagent when Claude Code reaches a lifecycle event

**MCP**: connects Claude to external services and tools

**Subagent**: delegated work, run their own loops in isolated context, returning summaries

**Dynamic workflows** run many subagents from a script Claude writes, returning one result

**Cross-session messaging** lets Claude pass a message from one of your sessions to another

**[Plugins](https://code.claude.com/docs/en/plugins)** and **[marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)** package and distribute these features. **[Plugins](https://code.claude.com/docs/en/plugins)** are the packaging layer. A plugin bundles skills, hooks, subagents, and MCP servers into a single installable unit. Plugin skills are namespaced (like `/my-plugin:review`) so multiple plugins can coexist. Use plugins when you want to reuse the same setup across multiple repositories or distribute to others via a **[marketplace](https://code.claude.com/docs/en/plugin-marketplaces)**.

| Feature                                                                                    | What it does                                                                          | When to use it                                                                | Example                                                                              |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| **CLAUDE.md**                                                                              | Persistent context loaded every conversation                                          | Project conventions, “always do X” rules                                      | ”Use pnpm, not npm. Run tests before committing.”                                    |
| **Skill**                                                                                  | Instructions, knowledge, and workflows Claude can use                                 | Reusable content, reference docs, repeatable tasks                            | `/deploy` runs your deployment checklist; API docs skill with endpoint patterns      |
| **Subagent**                                                                               | Isolated execution context that returns summarized results                            | Context isolation, parallel tasks, specialized workers                        | Research task that reads many files but returns only key findings                    |
| **[Dynamic workflow](https://code.claude.com/docs/en/workflows)**                          | Script Claude writes that runs many subagents in the background and return one result | Work that outgrows a handful of subagents, or findings you want cross-checked | Audit a whole codebase, with a second set of agents verifying each finding           |
| **[Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging)**     | Claude delivers a message from one of your sessions to another                        | Sessions you run yourself that need each other’s findings mid-task            | One session warns another that a change it made breaks what the other is building on |
| **[Code intelligence](https://code.claude.com/docs/en/tools-reference#lsp-tool-behavior)** | Language-server navigation and diagnostics                                            | Typed languages, large codebases where grep is slow or imprecise              | Jump to a symbol’s definition instead of reading the whole file                      |
| **MCP**                                                                                    | Connect to external services                                                          | External data or actions                                                      | Query your database, post to Slack, control a browser                                |
| **Hook**                                                                                   | Script, HTTP request, MCP tool call, prompt, or subagent triggered by events          | Automation that must run on every matching event                              | Run ESLint after every file edit                                                     |
| **[Artifact](https://code.claude.com/docs/en/artifacts)**                                  | Publish session output as a private, interactive web page                             | Output you want to see or share visually rather than as terminal text         | An incident timeline that updates as Claude investi                                  |


You don’t need to configure everything up front. Each feature has a recognizable trigger, and most teams add them in roughly this order:

| Trigger                                                                          | Add                                                                                                                        |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Claude gets a convention or command wrong twice                                  | Add it to [CLAUDE.md](https://code.claude.com/docs/en/memory)                                                              |
| You keep typing the same prompt to start a task                                  | Save it as a user-invocable [skill](https://code.claude.com/docs/en/skills)                                                |
| You paste the same playbook or multi-step procedure into chat for the third time | Capture it as a [skill](https://code.claude.com/docs/en/skills)                                                            |
| You keep copying data from a browser tab Claude can’t see                        | Connect that system as an [MCP server](https://code.claude.com/docs/en/mcp)                                                |
| Claude reads many files to find where a symbol is defined or used                | Install a [code intelligence plugin](https://code.claude.com/docs/en/discover-plugins#code-intelligence) for your language |
| A side task floods your conversation with output you won’t reference again       | Route it through a [subagent](https://code.claude.com/docs/en/sub-agents)                                                  |
| You want something to happen every time without asking                           | Write a [hook](https://code.claude.com/docs/en/hooks-guide)                                                                |
| A second repository needs the same setup                                         | Package it as a [plugin](https://code.claude.com/docs/en/plugins)                                                          |


**Auto-memory (`MEMORY.md`):** Use CLAUDE.md files when you want to guide Claude’s behavior. Auto memory lets Claude learn from your corrections without manual effort.

Auto memory lets Claude accumulate knowledge across sessions without you writing anything. As it works, Claude saves four kinds of notes for itself. Claude records the kind as a `type` field in the memory file’s frontmatter:

- `user`: your role, expertise, and working preferences
- `feedback`: corrections you give Claude and approaches you confirm
- `project`: ongoing work, deadlines, and decisions that Claude can’t derive from the code or git history
- `reference`: where to find information outside the project, such as an issue tracker or dashboard

|#|CLAUDE.md files|Auto memory|
|---|---|---|
|**Who writes it**|You|Claude|
|**What it contains**|Instructions and rules|Learnings and patterns|
|**Scope**|Project, user, or org|Per repository, shared across worktrees|
|**Loaded into**|Every session|Every session (first 200 lines or 25KB)|
|**Use for**|Coding standards, workflows, project architecture|Your preferences, corrections you give Claude, project context Claude can’t derive from the code|

**Context window**: hold conversation history, file contents, command output, `CLAUDE.md`, auto memory, loaded skill, system instruction. Context fill up --> Claude compact automatically but instructions from early in the conversation can get lost --> As we approach the limit, it clears older tool outputs first, then summarize the conversation if needed, detailed instruction from early in the conversation may be lost. To control what is preserved during compaction, add a `Compact Instruction` section to `CLAUDE.md` or run `/compact` with a focus (ex: `/compact focus on the API changes`)

**Checkpoint and permisssion**: Claude has two safety mechanisms: checkpoints let you undo file changes, and permissions control what Claude can do without asking.
- **File edits are reversible.** Before Claude edits a file, it snapshots the current contents. If something goes wrong, press `Esc` twice to rewind to a previous state, or ask Claude to undo.
- Choose a permission mode to set what Claude can do without asking you (`Shift+Tab`). You can also allow specific commands in `.claude/settings.json` so Claude doesn’t ask each time.

**Ask Claude Code for help:** Claude Code can teach you how to use it. Ask questions like “how do I set up hooks?” or “what’s the best way to structure my CLAUDE.md?” and Claude will explain. Built-in commands also guide you through setup:
- `/init` generates a starter CLAUDE.md for your project
- `/doctor` runs a setup checkup that diagnoses installation and configuration issues and can fix them
```ad-note

Claude Code is conversational. You don’t need perfect prompts. Start with what you want, then refine.
```

**Interrupt and steer:** You can redirect Claude at any point without waiting for the turn to finish or starting over:

- **Press `Esc`** to stop Claude immediately. The running tool call is canceled and Claude waits for your next instruction. If you have messages queued, Claude Code sends them next.
- **Type a correction and press `Enter`** to send it without stopping the running tool. Claude reads it as soon as the current action completes and adjusts before deciding its next step.
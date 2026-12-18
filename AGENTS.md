<!-- BACKLOG.MD GUIDELINES START -->
<!-- backlog.md-instructions-version: 1.57.4 -->

<CRITICAL_INSTRUCTION>

## Backlog.md Workflow

This project uses Backlog.md for task and project management.

**At the beginning of each conversation in this project, run `backlog instructions overview` before
answering or taking action. Re-read it only if you have not read it yet in the current
conversation.**

Use the overview to decide whether to search, read, create, or update Backlog tasks.

Before task lifecycle actions, read the matching detailed guide:

- `backlog instructions task-creation` before creating or splitting tasks
- `backlog instructions task-execution` before planning, changing status or assignee, adding a plan
  or implementation notes, or implementing task work
- `backlog instructions task-finalization` before checking acceptance criteria, writing final
  summaries, or moving tasks to terminal statuses

Use `backlog <command> --help` before running unfamiliar commands. Help shows options, fields, and
examples.

Do not edit Backlog task, draft, document, decision, or milestone markdown files directly. Use the
`backlog` CLI so metadata, relationships, and history stay consistent.

</CRITICAL_INSTRUCTION>
<!-- BACKLOG.MD GUIDELINES END -->

## Troubleshooting: `backlog` GLIBCXX error in sandboxed agents

If `backlog` fails with an error like:

```
backlog: .../mistral-vibe/.../_internal/libstdc++.so.6: version `GLIBCXX_3.4.30' not found
(required by /home/linuxbrew/.linuxbrew/opt/icu4c@79/lib/libicuuc.so.79)
```

the agent runtime has injected its own bundled `libstdc++.so.6` via `LD_LIBRARY_PATH`, which is
older than the one Homebrew's ICU requires. Run `backlog` with that variable removed, e.g.:

```bash
env -u LD_LIBRARY_PATH backlog instructions overview
```

Prefix every `backlog` invocation this way when the error appears. A fully clean environment
(`env -i HOME="$HOME" PATH="$PATH" backlog ...`) also works, but `env -u LD_LIBRARY_PATH` is simpler
and preserves the rest of the environment.

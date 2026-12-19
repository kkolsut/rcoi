# Reference

← [README](../README.md) · [Workflow](workflow.md) · [Profiles](profiles.md) · [Terminal UI](tui.md) · [Reference](reference.md) · [Troubleshooting](troubleshooting.md) · [Security](security.md)

## Command reference

```
rcoi <coi args...>     coi <coi args...> on the host
rcoi task <args...>    coi-task <args...> on the host
rcoi host              print the configured host
rcoi help              rcoi's help (rcoi --help is Coi's own help)
```

**`rcoi task`** (coi-task)
```
new    <repo> <task> [--profile P] [mode]   new worktree agent/<task> + start the agent
shell  <repo> <task> [--profile P] [mode]   start the agent in an existing task worktree
         modes: (none) | --bg [-p "prompt"] | -p "prompt" (Claude) | -- cmd...
attach <repo> <task>                         live session (detach: Ctrl+B, d)
peek   <repo> <task> [lines]                 print the screen (default 40 lines)
send   <repo> <task> "text"                  type text + Enter
wait   <repo> <task> [secs]                  until the agent is idle or asks you (default: no timeout)
status <repo> <task>                         what the agent is doing, commits, uncommitted files
wip    <repo> <task> [--color]               uncommitted changes in the worktree (git agent wip)
commit <repo> <task> ["msg"]                 commit everything in the worktree (git add -A)
stop   <repo> <task>                         end the session, keep the worktree
done   <repo> <task>                         stop + remove worktree + branch (merged only)
drop   <repo> <task> [-y]                    the same, discarding unmerged work
list   [<repo>]                              tasks, sessions, profiles, agent state, work
remove <repo> [-y]                           drop every task, delete ~/src/<repo> (git agent remove)
notes  <repo> <task>                         the task's record: prompts, the agent's notes, transcripts
```

## Task records: prompts, notes, transcripts

Each task keeps a record on the agent host, next to Coi's own files:

```
~/.coi/tasks/
  <repo>/
    <task>/
      task.json                     repo, task, branch, worktree, profile, created
      prompts/
        20261213-130501-new.md      every prompt the agent got, one file each:
        20261213-142210-send.md     -new (first), -start (u / shell), -send
      notes/                        the agent's own notes, mounted read-write into its
        NOTES.md                    container at /coi-notes
      transcripts/
        coi-6c7b072b-1/             the agent's whole conversation (Claude's
          .claude/projects/...jsonl ~/.claude/projects, Codex's ~/.codex/sessions),
                                    copied out when coi-task stops the session
    .archive/
      <task>-20261214-091500/       the same, moved here by done / drop
```

- **Notes.** When `coi-task` starts a container it mounts the task's `notes/`
  there at `/coi-notes`, and adds one sentence to the first prompt asking the
  agent to keep a work log in `/coi-notes/NOTES.md` (plan, decisions and why,
  findings, what's done and what's left). The log lives outside the repo, so it
  never ends up in a commit. Don't ask an agent to write out its raw
  reasoning: Claude's safeguards refuse that. Its full conversation is in
  `transcripts/` anyway.
- **Transcripts** are copied when `coi-task` stops the session (`stop`, `done`,
  `drop`, restart). A container you shut down with plain `coi` isn't copied.
- **See it:** `rcoi task notes <repo> <task>` (or `N` in rcoi-tui) prints the
  prompts and notes; for a task that's done, the newest archived one.
- `COI_TASK_HOME` moves the folder; `COI_TASK_NOTES=0` turns the mount and the
  extra sentence off.

**`git agent`**
```
git agent init          create ~/src/<repo> on the agent host, add the 'agentvm' remote, push main
git agent connect       only add the 'agentvm' remote (repo already on the host, e.g. init from another machine)
git agent remove [-y]   delete ~/src/<repo> + its tasks on the host, then the 'agentvm' remote (asks first)
git agent sync          push main to the agent host (never forced)
git agent new <task> [--no-sync] [--profile P] [mode]
                        rcoi task new <this repo> <task> ..., syncing main first if it's ahead
git agent list          fetch and list the agent branches (newest first), flag unfinished ones
git agent wip  [task]   the agent's uncommitted changes on the host
git agent diff <task>   what the agent changed since it branched off main
git agent log  <task>   the same, commit by commit
git agent try  <task>   check it out as review/<task> (again: fast-forward it)
git agent pull [task]   agent's new commits -> review/<task> (merge; creates it if missing)
git agent push [task]   review/<task> -> agent/<task> on the host (never forced)
git agent update [task] merge main into review/<task>, then push it
git agent merge <task>  merge review/<task> (if it has your commits) or agent/<task> into main
git agent done [task]   sync main, remove the task on the host and review/<task> (merged only)
git agent drop [task] [-y]  the same for unmerged work: discards it (asks first)
```
`[task]` defaults to the task of the current `review/<task>` branch.

Your repo only fetches `agent/*` branches from the agent host
(`+refs/heads/agent/*:refs/remotes/agentvm/agent/*`). So an agent can't replace
your `main` or tags, and nothing is pushed anywhere but the agent host. `push`
only updates an existing `agent/<task>` branch. `sync`
never forces: if it's rejected, `main` on the host was changed there, so look
before you overwrite it.

**Plain Coi works too.** `rcoi task list` shows the container name, so
`rcoi attach <ct>`, `rcoi tmux capture <ct>`, `rcoi shutdown <ct>` do the same
as the task commands.

**Paths you pass to Coi are host paths.** Arguments arrive literally, so the
remote side never expands `~` or `$VARS`, while your local shell expands an
unquoted `~` to your **laptop** home. Pass absolute host paths
(`rcoi shell -w /home/you/src/myrepo-fix --background`), or use `rcoi task`,
which works with repo and task names instead of paths.

## Settings

| What | How |
|---|---|
| Agent host | `RCOI_HOST=user@host`, else the first line of `~/.config/rcoi/host` (`git agent` also takes `AGENTVM_HOST`) |
| Extra SSH options for rcoi | `RCOI_SSH_OPTS="-p 2222 -i ~/.ssh/agent"` (word-split) |
| git agent's remote name | `AGENTVM_REMOTE` (default `agentvm`) |
| Branch agents start from | `AGENTVM_BASE`, else `git config agent.base` in the repo, else the repo's `main` or `master`, whichever it has (origin's HEAD decides when it has both) |
| Where repos live on the agent host | `COI_TASK_SRC` (default `~/src`; `git agent init` assumes `~/src`) |
| How long `--bg -p` waits for the agent | `COI_TASK_READY_TIMEOUT` seconds (default 180) |
| Task records (prompts, notes, transcripts) | `COI_TASK_HOME` (default `~/.coi/tasks` on the host); `COI_TASK_NOTES=0`: no notes mount |
| Where rcoi-tui looks for local repos | `RCOI_TUI_ROOTS` (colon-separated; default `~/Projects`, `~/src`, `~/code` and the current repo's folder) |

SSH must log in **without a password prompt** (key or Kerberos), because
`git agent` and pipes need that. Interactive `rcoi` works either way. SSH
options for `git agent` go into `~/.ssh/config` (a `Host` entry), since git
calls ssh itself.

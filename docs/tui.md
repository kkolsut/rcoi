# rcoi-tui: the terminal UI

← [README](../README.md) · [Workflow](workflow.md) · [Profiles](profiles.md) · [Terminal UI](tui.md) · [Reference](reference.md) · [Troubleshooting](troubleshooting.md) · [Security](security.md)

```bash
cd myrepo && rcoi-tui        # starts with this repo's tasks; R: another repo, A: all repos
rcoi-tui --all               # every repo's tasks (also the default outside a repo)
```

```
 rcoi-tui   repo: myrepo   host: you@agent-host
 main in sync
 TASK               AGENT     WIP  PROFILE    +/-     REVIEW UPDATED          LAST COMMIT
 check              waiting        -          +3      yes    5 minutes ago    add star catalogue check
 parser             working   4    codex      +1             1 minute ago     split the lexer
 tui                no agent       -          +7             2 hours ago      curses front end
 new-ui             stopped        codex      +0             3 days ago       start

──────────────────────────────────────────────────────────────────────────────────────
 check  ·  waiting  ·  coi-f90e18aa-1  ·  +3 commits, clean
 › ● Done: the catalogue check is in, tests pass, committed (a1b2c3d).
──────────────────────────────────────────────────────────────────────────────────────
 v view   ⏎ attach   s send   x stop   d diff   t try   m merge   w wip  …   ? help   q quit
```

The table takes the window; below it, the selected task's details: its
state, container and work, and what the agent last said (the question
itself when it's asking), picked from its screen every 2 seconds. `v` (or
Space) shows the agent's whole screen, live, in the full window; Tab there
switches to its changes (commits and diffstat), Enter attaches, `s` sends,
Esc goes back. Tab from the list opens the changes directly.

It is a front end only: every key runs `rcoi` or `git agent`, and `o` shows
the commands it ran and their output.

`git agent` needs a local clone, so rcoi-tui looks for yours: every repo with
an `agentvm` remote one or two levels below `~/Projects`, `~/src`, `~/code`
and the folder holding the repo you started in (set `RCOI_TUI_ROOTS`,
colon-separated, to look elsewhere). Each repo's `git agent` commands run in
its own clone (`new` pushes main first, `done`/`drop` also delete
`review/<task>` there). For a repo without a clone the git keys are off and
`new`/`done`/`drop` use `rcoi task`. `R` lists the repos with their clones.

| Key | Does | Key | Does |
|---|---|---|---|
| `R` | pick a repo | `A` | one repo / all repos |
| `Enter`, `a` | attach (detach: Ctrl+B, d) | `n` | new task (a form, below) |
| `s` | send text to the agent | `u` | start a session (restarts a dead one) |
| `x` | stop the session | `w` | the agent's uncommitted changes |
| `c` | commit them on the host | `d` / `l` | diff / log in your pager |
| `t` | try (`review/<task>`) | `p` / `P` | pull / push `review/<task>` |
| `U` | update `review/<task>` with main | `m` | merge into main |
| `D` | done (merged only) | `X` | drop (asks first) |
| `y` | sync main to the host | `v`, Space | the agent's screen, whole window (Tab: changes) |
| `r` | refresh | `?` | help |
| `N` | the task's prompts and the agent's notes | `o` | output of past commands |

### New task

`n` opens a form:

```
 new task   host: you@agent-host
   project   myrepo     on the agent host   ~/Projects/myrepo
   name      fix-login
   profile   claude-opus   from the host's ~/.coi/profiles
   research  [x]   open internet access: starts claude-opus-research
   prompt    3 lines, 212 chars   Enter/e: $EDITOR   i: one line here
             │ Fix the login bug: ...

   ▶ start

   runs: git agent new fix-login --profile claude-opus-research --bg -p '<prompt>'
```

- **project**: every git repo one or two levels below the `RCOI_TUI_ROOTS`
  folders (default `~/Projects`, `~/src`, `~/code`), plus the repos on the
  agent host. `●` marks those already on the host. Picking one that isn't
  there yet runs `git agent init` in it (after asking), or `git agent connect`
  when the host has a repo of that name already. A repo that's only on the
  host (no local clone) starts with `rcoi task new`.
- **profile**: the host's profiles, read with `coi profile list`. A profile
  `P-research` is `P`'s mirror with open internet access, so it isn't listed on
  its own: tick **research** (Space) to start `P-research` instead of `P`
  (`research` for the default profile). The list notes "(research
  available)" next to each profile that has one; for the others the checkbox
  is disabled (`[-]`).
- **prompt**: Enter (or `e`) edits it in `$VISUAL` / `$EDITOR` (else nano or
  vi); `i` types one line in place. Newlines are kept: coi-task pastes
  multi-line prompts into the agent instead of typing them.

The prompt, and everything sent later, is kept on the host in
`~/.coi/tasks/<repo>/<task>/`, with the agent's own notes. `N` shows them. See
[Task records](reference.md#task-records-prompts-notes-transcripts).

AGENT is what the agent is doing, from `rcoi task list` (see
[See progress](workflow.md#3-see-progress)): **waiting** (bold) and **asking** are your
turn; Enter attaches to answer. WIP is the number of uncommitted files in its
worktree (`w` shows them, `c` commits them). **no agent** means the container
still runs but the agent's tmux session is gone: the agent exited, or killed
the tmux server in its container (e.g. `tmux kill-server` while testing a
terminal app). `u` restarts it (stop + start; worktree and commits stay).
With an older `coi-task` on the host, AGENT only says `running`: update it
with `./install.sh`.

Options: `--all` (start with every repo), `--interval SECONDS` (how often the selected agent's screen is read, default 2),
`--no-mux` (by default it shares one SSH connection between its commands).
Tests: `python3 -m unittest discover tests` (fake `rcoi`/`git-agent`, no host needed).

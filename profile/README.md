# Claude Code Watcher

**See every Claude Code session on your machine at a glance — which one is waiting on you, which one is still working, and which one has quietly gone idle.**

Running half a dozen `claude` sessions across terminals and repos? Claude Code Watcher monitors them all in real time and tells you, at a glance, exactly where each one stands.

Three front-ends, one shared core — pick the one that fits how you work.

| | Front-end | Best for | Latest |
|---|---|---|---|
| 🖥️ | **[GTK](https://github.com/claude-watcher/gtk)** | An always-on desktop overlay on Ubuntu (Conky-style, draggable, systray) | `v1.9.0` |
| ⌨️ | **[TUI](https://github.com/claude-watcher/tui)** | A keyboard-driven terminal table that runs anywhere — SSH included | `v1.8.0` |
| 🌐 | **[Web UI](https://github.com/claude-watcher/webui)** | A read-only dashboard in the browser — loopback by default, token-gated to expose on your network | `v1.1.0` |

## What it shows

Each session is surfaced with its live state and context:

- 🟠 **Waiting** — Claude replied and is waiting on your input
- 🟡 **Working** — Claude is processing, with the current tool name
- 🟢 **Idle** — the session is paused
- ⚙ **Background shell** — a `!cmd`, a backgrounded Bash or a Monitor outliving the turn, marked beside the session without pretending Claude is busy
- **Context usage** (`ctx%`), the session **topic** (Claude's own auto-generated title), and **idle duration**
- 🤖 **Subagents** — how many agents each session spawned, detailed on hover
- 👻 **Background daemon** — the `claude daemon` flagged apart, never mistaken for a real session
- 🌿 **Git worktrees** — Claude's own and plain `git worktree add` checkouts alike, resolved to their real project instead of masquerading as the main repo

The GTK and TUI front-ends also let you **focus** a session's terminal in one click and **close** idle sessions — from the right-click menu on GTK, or the `k` key on the TUI. The Web UI is display-only by design.

## More than one machine

The GTK widget and the TUI can also watch **other hosts** running the Web UI, and merge their
sessions into the same list — marked `<name>:<project>`, the scp convention. Your laptop, the
build box and that always-on server end up in one view, with the same states and the same
ordering.

Remote rows are read-only by construction (no focus, no close), a host that stops answering is
marked stale with the age of its data, and a host that never answered stays visible rather than
silently missing — `lab unreachable` is not the same thing as `lab down`.

## No hooks, no config

The part we're proudest of: it **doesn't touch your `settings.json`** and injects nothing into Claude Code.

Instead it reads Claude Code's own per-session registry and watches it with `inotify` — so updates are instant, and it can tell a genuine "waiting on a permission" apart from "still working," which a hook-based approach simply cannot. It's honest about its limits too (Wayland window-focus is locked down by design).

## Get started

Head to the front-end that suits you — each repo has its own install steps and demo:

- **[claude-watcher/gtk](https://github.com/claude-watcher/gtk)** — desktop overlay
- **[claude-watcher/tui](https://github.com/claude-watcher/tui)** — terminal UI
- **[claude-watcher/webui](https://github.com/claude-watcher/webui)** — web dashboard

Open source, available in **English and French**.

---

<sub>Built by <a href="https://github.com/kardagan">kardagan</a> &amp; <a href="https://github.com/babs">babs</a>.</sub>

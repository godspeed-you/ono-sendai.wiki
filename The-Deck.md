# The Deck

Since Ono 0.8.0. The Deck is an optional full-screen way to use Ono: the result you are looking
at, one side view and the shell's own command line on one screen. Commands run exactly as at the
normal prompt — the same language, the same history, the same results. Only the presentation
changes, and nothing switches to the Deck by itself.

```bash
ono deck
```

```text
get process | sort memory desc · 312 results          │ Current location
Result @-1 (result 4) · captured 12:41:08 · local      │ Runs on    this machine (local)
  PID    NAME       MEMORY                              │ Directory  ~/work
> 3647   rustc      815 MiB                             │ User       masl
  1420   postgres   651 MiB                             │ Time       now
Row 1 of 312                                            │
── Command [focus] ─────────────────────────────────────────────────────────────
local://~/work > _
local · ~/work · 0 jobs · side: context          F1 Help  F2 Views  F6 Focus  F10 Leave Deck
```

- **The result** shows the last command's output, what it is, how many values it has and **when
  it was captured**. It never refreshes itself; `watch` and other live commands say when they last
  updated.
- **The side view** shows one of: where commands run, your command history, help for the command
  you are typing, jobs, where a result comes from — or nothing. Below 110 columns it is hidden and
  F2 shows it in place of the result.
- **The command line** is the shell's editor, with Tab completion, history and Ctrl-R.
- `[focus]` marks the part that receives your keys. A row marked `>` is only highlighted:
  highlighting runs nothing.

## Live views

*Since Ono 0.9.0 (draft, not released).* A live command keeps its execution in the Deck.

```text
watch process --every 1s &
```

```text
Live view · LIVE · watch process --every 1s            │ Current location
Source local · job #1 · by polling · updated 14:03:19  │ Runs on    this machine (local)
     PID  NAME        CPU     MEMORY  USER             │ Directory  ~/work
       1  systemd    0.0%  17.43 MiB  root             │
    1420  postgres  12.0%  651.0 MiB  postgres         │
  Rows 1–24 of 302 · in identity order · s: sort
```

- **The first line** says what the view is and its state: `LIVE` while values arrive, `BROWSING ·
  +N updates · End: latest` while you look at older rows, `ENDED`, `CANCELLED` or `FAILED (exit
  N): …` with the time it happened, and over a link `LINK LOST HH:MM:SS · continuity after that
  unknown`.
- **The second line** says where it comes from (`Source local`, or `Source NAME (link up)` /
  `(link lost)`), which execution it is (`job #1`, or `foreground command · Ctrl-C stops it`), how
  its values arrive (`by polling`, `by subscription`) and when the last one came.
- **F6** gives the view the keys: PageUp/PageDown and Up/Down browse — the source runs on — and
  End returns to the latest without running anything again. `s` sorts by the next field; rows move
  at most once a second. A highlighted row follows its object, not its row number.
- **Another command replaces the view; the job runs on.** The jobs side view (F2 until *Jobs*, F6,
  Enter) shows it again, the same job with the same rows.
- **A view keeps a bounded history** to scroll back — `deck.live.max_records` (10,000) and
  `deck.live.max_bytes` (16 MiB) — and says where it let older records go: `--- older records were
  not kept by this view (N let go) ---`. That is the view's own limit, never a gap in the source; a
  real gap the source reports is shown in its own words.
- **A program handed the terminal** (`vim`, `less`) gets it whole; the live job runs on and the
  Deck draws again when the program ends.

The guide in the repository, `docs/guides/deck.md` ("Live views"), has every example and the
troubleshooting entries.

## Keys

| Keys | What they do |
|---|---|
| F1, Alt-H | Help for the command you are typing, in the side view |
| F2, Alt-V | The side view, then the next one: context, history, help, jobs, provenance, none |
| F6, Alt-O | Move the focus: command line → result → side view |
| Esc, Ctrl-G | Back to the command line |
| F4, Alt-S | Show the terminal's own screen — what programs printed — until a key |
| F10, Alt-Q | Leave the Deck; the same session continues at the normal prompt |
| Ctrl-L / Ctrl-Z / Ctrl-C | Redraw / suspend Ono / stop the running command |
| Ctrl-D, `exit` | End the shell (Ctrl-D only on an empty line) |

In the result, the arrow keys, PageUp/PageDown and Home/End move the highlight; Enter shows the
row's fields; `i` puts a reference to the row into the command line, which runs only on Enter. In
the history view, Enter reopens a result that is still kept — it is not run again.

## Proposed changes

A v0.6 plan opens headed `Proposed change · NOT APPLIED · risk … · …`, with its risk, its
protection and what is unknown in the result itself — also on a narrow terminal. Looking at it,
moving through it or pressing Enter on a row applies nothing; `apply` asks its question in the
Deck (`── Question [focus]`), and Esc or Ctrl-C answers no. See [Changing Things](Changing-Things).

## Programs

`vim`, `less`, `top`, `ssh` and every other program get the real terminal; the Deck steps aside
and comes back. A program that restores the screen (vim, less) returns straight to the Deck; one
that leaves output on the screen (`ls`, `git status`, `top`) is followed by `press any key to go
back to the Deck`. F4 shows that output again later. The Deck's own frames are not in the
terminal's scrollback; the scrollback from before the Deck is still there when you leave.

## When it does not start

The Deck needs a real terminal of at least 60×16 with cursor addressing. Otherwise — `TERM=dumb`,
`--plain`, no terminal, a Deck inside a Deck — it says why in one line and starts the normal shell
(`deck.fallback = exit` makes it end with status 2 instead). The core build has no Deck. If a
terminal is ever left in a strange state: `stty sane` or `reset`.

The full guide is
[`docs/guides/deck.md`](https://github.com/godspeed-you/ono-sendai/blob/main/docs/guides/deck.md)
in the repository.

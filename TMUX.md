# iTerminal — Windows Terminal with tmux control mode (`tmux -CC`)

This is a personal, experimental fork of [microsoft/terminal](https://github.com/microsoft/terminal).
The goal: iTerm2-style tmux integration, where tmux windows become native Windows Terminal
tabs and tmux panes become native panes. Scrolling, selection, search and copy/paste are
handled natively by Windows Terminal instead of by tmux.

**Not affiliated with or endorsed by Microsoft.** Not an official Windows Terminal build.

## Status

The `tmux-cc` branch is based on
[microsoft/terminal#18928](https://github.com/microsoft/terminal/pull/18928) by
[@joexue](https://github.com/joexue). That PR adds tmux control mode support and tracks
[microsoft/terminal#3656](https://github.com/microsoft/terminal/issues/3656). This fork merges the
PR with current upstream `main`, ports it to upstream's newer control and settings APIs, and
then adds work towards iTerm2 feature parity.

Changes made in this fork beyond the original PR were written with AI assistance (Claude).
In line with upstream's [AI usage policy](AGENTS.md), they are **not** submitted to microsoft/terminal.

## Getting a build

Every push to `tmux-cc` builds on GitHub Actions (`.github/workflows/tmux-build.yml`).
From the latest successful run, download the `*.zip` artifact (portable build). Extract it on a
Windows 10 (19041+) / Windows 11 machine and run `WindowsTerminal.exe`. Nothing is installed:
the portable build keeps its settings next to the executable.

## Using tmux control mode

1. Enable **Allow Tmux Control** for the profile of the tab you will run `ssh` in (e.g. PowerShell),
   or for all profiles: Settings → Profiles → **Defaults** → Terminal Emulation → **Allow Tmux Control**.
   In `settings.json`: `"profiles": { "defaults": { "AllowTmuxControl": true } }`.
   If it is off, `tmux -CC` output is silently swallowed and the tab appears to hang.
2. In such a tab, connect to a machine with tmux (tested with tmux 3.4) and run tmux in control mode, e.g.
   `ssh -t host "tmux -CC new -A -s main"` (attach to session `main`, creating it if needed).
3. The original tab shows `Running in tmux control mode; Press 'q' to detach:` and stays as the
   control tab. tmux windows open as native tabs and tmux panes as native panes.

## Debug log

Set `ITERMINAL_TMUX_LOG` to a file path, then start Terminal (close every running instance first).
All control-mode traffic and internal events get appended to that file:

```powershell
setx ITERMINAL_TMUX_LOG "\\server\share\iterminal-tmux.log"   # persistent, for new processes
# or, for a single run:
$env:ITERMINAL_TMUX_LOG = "$env:TEMP\iterminal-tmux.log"; .\WindowsTerminal.exe
```

- In the control tab, press **`d`** to write a state dump. It contains, for every pane, Terminal's
  cell size and the exact visible rows, followed by tmux's own view (`list-panes`, `capture-pane`).
- Keys typed into panes are redacted. Set `ITERMINAL_TMUX_LOG_KEYS=1` to log them too.
  **Careful:** the log then contains everything you type, including passwords. Pane output is
  always logged.
- Tags: `<<` received from tmux, `>>` sent to tmux, `==` response, `!!` error, `??` unhandled
  notification, `##` internal event or dump.

## Roadmap towards iTerm2 parity

- [x] Attach / new session, split, resize, close, window rename
- [x] Scrollback history restored on attach (`capture-pane`)
- [ ] Flow control (`%pause` / `%continue`, `refresh-client -f pause-after`) for heavy output
- [ ] `%extended-output`
- [ ] Hex-encoded `send-keys -H` input (robust Unicode / control chars)
- [ ] Multiple native windows per session (iTerm2 `@affinities`)
- [ ] Gateway menu (detach / force quit / command), keybindings for tmux actions
- [ ] Unicode in the DCS path
- [ ] Tests for the protocol parser

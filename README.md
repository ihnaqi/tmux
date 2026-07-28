# tmux config

A small, opinionated tmux setup: `Ctrl+Space` prefix, mouse on, Vim-aware pane
navigation, sane 1-based numbering, and the [Catppuccin](https://github.com/catppuccin/tmux)
status bar. Everything lives in `~/.config/tmux/` — nothing is written to `~/.tmux.conf`.

---

## Requirements

| What | Why | Notes |
| --- | --- | --- |
| `tmux` ≥ 3.0 | Catppuccin v2 and `-c "#{pane_current_path}"` need it | 3.3+ recommended; tested on 3.6 |
| `git` | TPM clones plugins over git | |
| `bc` | The config does a numeric tmux-version comparison for the `C-\` binding | Preinstalled on most distros; `sudo apt install bc` if missing |
| A Nerd Font | Catppuccin's window flag icons and separators | e.g. JetBrainsMono Nerd Font — set it in your **terminal**, not in tmux |

Optional: [vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator)
in Vim/Neovim, so `Ctrl+h/j/k/l` moves seamlessly between tmux panes *and* Vim
splits. Without it the bindings still work — they just always move tmux panes.

---

## Install

```sh
# 1. Back up anything you already have
mv ~/.tmux.conf ~/.tmux.conf.bak 2>/dev/null
mv ~/.config/tmux ~/.config/tmux.bak 2>/dev/null

# 2. Clone this repo to the XDG config location
git clone <this-repo-url> ~/.config/tmux

# 3. Install TPM (the plugin manager)
git clone https://github.com/tmux-plugins/tpm ~/.config/tmux/plugins/tpm

# 4. Start tmux and install the plugins
tmux
#   then press:  Ctrl+Space  then  I     (capital I — "install")
```

Step 4 takes a few seconds and prints `TMUX environment reloaded.` when it's
done. If the status bar still looks plain green/black, press
`Ctrl+Space` then `R` to reload.

> **Already inside tmux when you cloned this?** Run
> `tmux source-file ~/.config/tmux/tmux.conf` once, then do step 4.

### Path matters

The last line of `tmux.conf` is `run '~/.config/tmux/plugins/tpm/tpm'`. If you
put the repo somewhere else, edit that path (and the `bind R` path on line 3)
to match, or plugins will silently never load.

---

## Keybindings

The prefix is **`Ctrl+Space`** (not the default `Ctrl+b`). Below, `prefix`
means "press `Ctrl+Space`, release, then press the next key".

### Config & windows

| Keys | Action |
| --- | --- |
| `prefix` `R` | Reload `~/.config/tmux/tmux.conf` |
| `prefix` `r` | Rename the current window (prefilled with the current name) |
| `prefix` `c` | New window |
| `prefix` `1`–`9` | Jump to window N |
| `Ctrl+Space` `Ctrl+Space` | Send a literal `Ctrl+Space` to the program inside the pane |

Note the case split: **capital `R` reloads, lowercase `r` renames.**

### Panes

| Keys | Action |
| --- | --- |
| `prefix` `"` | Split horizontally (top/bottom) — **opens in the current directory** |
| `prefix` `%` | Split vertically (left/right) — **opens in the current directory** |
| `Ctrl+h` / `Ctrl+j` / `Ctrl+k` / `Ctrl+l` | Move focus left / down / up / right — **no prefix needed** |
| `Ctrl+\` | Jump back to the last active pane — no prefix needed |
| `prefix` `z` | Zoom / unzoom the current pane |
| `prefix` `x` | Kill the current pane |

The `Ctrl+h/j/k/l` bindings are prefix-free and Vim-aware: the config inspects
the process running in the pane, and if it's Vim, Neovim, `view`, or `fzf`, the
keystroke is forwarded to that program instead of being used to switch panes.
The same four keys also work inside copy mode.

### Mouse

Mouse mode is on: click to select a pane or window, drag borders to resize,
scroll to enter copy mode and scroll back through history.

To copy text with the mouse without tmux hijacking it, hold **`Shift`** while
selecting — that hands the selection to your terminal emulator instead.

---

## What the config changes

| Setting | Value | Why |
| --- | --- | --- |
| `prefix` | `C-Space` | Frees `Ctrl+b` and is easier on the hands |
| `mouse` | `on` | Click, drag-resize, scrollback |
| `base-index` / `pane-base-index` | `1` | Windows and panes start at 1, matching the number-row keys |
| `renumber-windows` | `on` | Closing window 2 renumbers 3→2 instead of leaving a gap |
| `history-limit` | `50000` | Deep scrollback (costs memory per pane — lower it if you run many panes) |
| `escape-time` | `10` | Stops the `Esc` lag in Vim caused by tmux waiting for an escape sequence |
| `automatic-rename` | `on` | Windows name themselves after the running command |
| `default-terminal` | `screen-256color` | 256-color support |

### Window names in the status bar

Catppuccin v2.3.0 shows `#T` (the *pane title*) by default, which means manual
renames via `prefix` `r` appear to do nothing. This config overrides
`@catppuccin_window_text` and `@catppuccin_window_current_text` to `#W` (the
*window name*) so renames show up immediately. Window flags are rendered as
icons (`@catppuccin_window_flags "icon"`), and since Catppuccin's
`number_position` defaults to `left`, each entry reads `1  name`.

---

## Customizing

**Change the prefix.** Edit lines 10–12 of `tmux.conf`; all three lines
(`unbind`, `set -g prefix`, `bind ... send-prefix`) should reference the same
key.

**Change the Catppuccin flavor.** Add this *above* the `run '...tpm'` line:

```tmux
set -g @catppuccin_flavor 'mocha'   # latte | frappe | macchiato | mocha
```

**Add a plugin.** Add a `set -g @plugin '...'` line above the final `run` line,
then press `prefix` `I` to install it. `prefix` `U` updates plugins;
`prefix` `alt+u` removes ones you've deleted from the config.
`tmux-sensible` is present but commented out on line 79 if you want it.

**True color.** `screen-256color` gives 256 colors, not 24-bit color, despite
what the inline comment says. If your terminal supports truecolor and you want
it (nicer Neovim themes), change line 75 and add an override:

```tmux
set -g default-terminal "tmux-256color"
set -ag terminal-overrides ",xterm-256color:RGB"
```

Adjust the `xterm-256color` part to match your terminal's `$TERM` value outside
tmux (`echo $TERM`). Verify with `tmux info | grep -i RGB`.

---

## Troubleshooting

**Status bar is unstyled / plain.** TPM never ran. Check that
`~/.config/tmux/plugins/tpm/tpm` exists and is executable, then press
`prefix` `I`.

**`prefix` `I` does nothing.** You're likely pressing lowercase `i`. It must be
capital `I`.

**`Ctrl+Space` doesn't register.** Some input methods (IBus, fcitx) grab
`Ctrl+Space` for language switching. Rebind it in your IME, or pick a different
tmux prefix.

**Colors are wrong or washed out.** Your outer terminal's `$TERM` and tmux's
`default-terminal` disagree. See the *True color* section above.

**Missing/boxed glyphs in the status bar.** Your terminal font isn't a Nerd
Font. Install one and select it in your terminal's settings.

**Vim splits and tmux panes fight each other.** Install vim-tmux-navigator on
the Vim/Neovim side; the tmux half is already configured here.

**Changes to `tmux.conf` aren't applying.** `prefix` `R` re-sources the file,
but some options (notably `default-terminal`) only take effect on a fresh
server. Run `tmux kill-server` and start over.

---

## A note on `plugins/`

`plugins/` holds TPM and the plugins it clones — generated content, not source.
If you're forking this for your own dotfiles, add a `.gitignore`:

```gitignore
plugins/
```

and let step 3 + `prefix` `I` recreate it on each machine.
plugins/

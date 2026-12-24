# SSH from Ghostty: richer sessions, nothing installed on the remote

Status: **proposal, not applied yet** (noted 2026-12-24).

Goal: make SSH sessions easier to tell apart and nicer to use, with every change on this Mac.
Nothing is copied to or installed on the servers.

## 1. Colour the terminal per environment

The old `colorssh` alias in `.zshrc` calls `it2setcolor`, which only exists inside iTerm. In any
other terminal every `ssh` prints `command not found: it2setcolor`.

Replace the alias with a function that uses the standard escape codes for "set background"
(OSC 11) and "reset background" (OSC 111). Ghostty, iTerm and most modern terminals support them.

```zsh
ssh() {
  if [[ -t 1 ]]; then
    case "$*" in
      *prod*) printf '\e]11;#3b1d1d\a' ;;   # dark red tint for production
      *)      printf '\e]11;#1d2b3b\a' ;;   # blue tint for everything else
    esac
    command ssh "$@"
    printf '\e]111\a'                       # back to the normal background
  else
    command ssh "$@"
  fi
}
```

- The background resets when the session ends, including when the connection drops.
- git, `scp` and `rsync` are not affected: they run the `ssh` program, not this shell function.
- Match the patterns to your own host names or aliases.

## 2. Ghostty's SSH support

In `~/.config/ghostty/config` (Ghostty 1.2.0 or later):

```
shell-integration-features = ssh-env
```

- `ssh-env` sets `TERM` to `xterm-256color` for remote sessions, which every server already
  knows. It avoids "unknown terminal type" errors and changes nothing on the remote.
- `ssh-terminfo` is left off on purpose: it copies Ghostty's terminfo entry into the home folder
  on each server.

## 3. `~/.ssh/config`

```
Host *
  ControlMaster auto
  ControlPath ~/.ssh/cm-%C
  ControlPersist 10m
  ServerAliveInterval 30
```

- Connection sharing: the second and later connections to a host open at once, including `scp`
  and git over SSH.
- Keep-alives stop idle sessions from being dropped.

## Not doing

- `xxh`, `sshrc` and similar: they carry your prompt and aliases across by copying files to the
  remote on each connection.

## Other decisions

- iTerm stays installed next to Ghostty (small, and its profiles are kept for reference).

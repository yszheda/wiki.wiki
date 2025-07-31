# search
* https://superuser.com/questions/231002/how-can-i-search-within-the-output-buffer-of-a-tmux-shell

# Screen sharing
```
(user1)$ tmux -S /tmp/shareds new -s shared
(user1)$ chgrp joint /tmp/shareds
(user2)$ tmux -S /tmp/shareds attach -t shared
# read-only
(user2)$ tmux -S /tmp/shareds attach -t shared -r
```

* [Sharing Terminal Sessions With Tmux And Screen](https://www.howtoforge.com/sharing-terminal-sessions-with-tmux-and-screen)


# split
* [How do I equally balance tmux(1) split panes?](https://unix.stackexchange.com/questions/32986/how-do-i-equally-balance-tmux1-split-panes)

```
# Vertically
select-layout even-vertical
<C-b> <M-2>

# Horizontally
select-layout even-horizontal
<C-b> <M-1>
```

* [Tmux - dynamically split vertically and horizontally based on # of commands?](https://superuser.com/questions/686600/tmux-dynamically-split-vertically-and-horizontally-based-on-of-commands)

# Detach other users

* [How do I disconnect all other users in tmux?](https://stackoverflow.com/questions/22138211/how-do-i-disconnect-all-other-users-in-tmux)

```
<prefix> D
```

```
tmux a -dt <session-name>
```

# vi copy mode
* [The Easy Way to Copy Text in Tmux](https://dev.to/iggredible/the-easy-way-to-copy-text-in-tmux-319g)

```
setw -g mode-keys vi
```

* `h / j / k / l` to move left/down/up/right
* `w / W / e / E / b / B` to move forward to the start / to the end / backward a word or WORD
* `{ / }` to move backward / forward a paragraph
* `Ctrl + e / d / f` to scroll down a line / half screen / whole screen
* `Ctrl + y / u / b` to scroll up a line / half screen / whole screen
* `/ / ?` to search forward / backward
* `n / N` to repeat the previous search forward / backward

# swap panes
`Ctrl b + Ctrl o` / `Ctrl b + Alt o`

* [How does one swap two panes in Tmux?](https://superuser.com/questions/879190/how-does-one-swap-two-panes-in-tmux)

# Trouble shooting
## protocol version mismatch
* [protocol version mismatch (client 8, server 6) when trying to upgrade](https://unix.stackexchange.com/questions/122238/protocol-version-mismatch-client-8-server-6-when-trying-to-upgrade)

## not loading `.bashrc`
* [New tmux sessions do not source bashrc file](https://unix.stackexchange.com/questions/320465/new-tmux-sessions-do-not-source-bashrc-file)

> By default, `~/.bashrc` is used in an interactive, non-login shell. It won't be sourced in a login shell. Tmux uses a login shell by default. Hence, shells started by tmux skip `~/.bashrc`.
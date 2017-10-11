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

# Trouble shooting
## protocol version mismatch
* [protocol version mismatch (client 8, server 6) when trying to upgrade](https://unix.stackexchange.com/questions/122238/protocol-version-mismatch-client-8-server-6-when-trying-to-upgrade)
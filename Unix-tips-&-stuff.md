Unfortunately, the default history length in OS X is `500` commands. That seems like a lot, but when you're running 50+ commands a day it can push older commands off the list pretty quickly. This is easily solved by setting the `HISTFILESIZE` in your `.bash_profile` file.

```bash
HISTFILESIZE=
```

Source: [How to increase bash shell history length in OS X](http://www.tequilafish.com/2010/08/11/how-to-increase-bash-shell-history-length-in-os-x/)

Here's my current `.bash_profile`:

```bash
# http://unix.stackexchange.com/questions/1288/preserve-bash-history-in-multiple-terminal-windows
# http://superuser.com/questions/137438/how-to-unlimited-bash-shell-history
# https://www.kernel.org/doc/man-pages/online/pages/man3/strftime.3.html
export HISTCONTROL=ignoredups:erasedups  # No duplicate entries.
export HISTSIZE=100000                   # Big BIG history.
export HISTFILESIZE=100000               # Big BIG history.
export HISTTIMEFORMAT="%a %h %d - %r "   # Timestamp.
shopt -s histappend                      # Append to history, don't overwrite it.
# Save and reload the history after each command finishes:
export PROMPT_COMMAND="history -a; history -c; history -r; $PROMPT_COMMAND"
```

From the `$ man bash`:

> If HIST‐FILESIZE is not set, no truncation is performed.

... and:

> If the HISTTIMEFORMAT variable is set, time stamps are written to the history file, marked with the history comment character, so they may be preserved across shell sessions.

Some interesting info here:

[Preserve bash history in multiple terminal windows](http://unix.stackexchange.com/questions/1288/preserve-bash-history-in-multiple-terminal-windows)

---

###Traverse entire machine to find a filename

    $ sudo find / -name Xcode

`sudo` will suppress barking when trying to read directories where your ordinary login wouldn't have adequate privileges.

`/` starts the search at the machine root and starts working its way down.

---

Find keyword in file:

```bash
$ grep -i error /etc/php.ini
```

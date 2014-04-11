### [`.bash_profile` vs `.bashrc`](http://www.joshstaiger.org/archives/2005/07/bash_profile_vs.html):

> Most of the time you don't want to maintain two separate config files for login and non-login shells — when you set a `PATH`, you want it to apply to both. You can fix this by sourcing `.bashrc` from your `.bash_profile` file, then putting `PATH` and common settings in `.bashrc`.

> To do this, add the following lines to `.bash_profile`:

> ```bash
if [ -f ~/.bashrc ]; then
    source ~/.bashrc
fi
 ```

> Now when you login to your machine from a console .bashrc will be called.

Alternatively, you could make `.bash_profile` your main config file by adding this:

```bash
# Nothing to see here — Everything's in .bash_profile:
[ -n "$PS1" ] && source ~/.bash_profile
```

… to your `.bashrc` file (thank you [Bashstrap](https://github.com/barryclark/bashstrap)!)

---

### History:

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

### Colors/theme:

Better color/readability, put this in your `.bash_profile`:

```bash
# http://noahfrederick.com/blog/2011/lion-terminal-theme-peppermint/
# http://osxdaily.com/2013/02/05/improve-terminal-appearance-mac-os-x/
# http://stackoverflow.com/questions/1550288/mac-os-x-terminal-colors
export PS1="\[\e[0;31m\]\u\[\e[0m\]@\[\e[0;32m\]\h\[\e[0m\]:\[\e[0;34m\]\w\[\e[0m\]\$ "
export CLICOLOR=1
export LSCOLORS=ExFxBxDxCxegedabagacad
alias ls='ls -GFh'
```

… Or, use the color theme from: [Bashstrap](https://github.com/barryclark/bashstrap).

Reload using `$ source .bash_profile`.

It also helps to turn on all "Text" options under <kbd>Preferences</kbd> `>` <kbd>Settings</kbd> `>` [Theme] `>` <kbd>Text</kbd>.

Within same section, click on the <kbd>Window</kbd> button and adjust the opacity/blur of the "Background" (click on "Color & Effects").

Here's a theme I like:

* [Mac OS X Lion Terminal Theme: Peppermint](http://noahfrederick.com/blog/2011/lion-terminal-theme-peppermint/)

---

### Naming tabs:

If you're using `Terminal.app`, and tabs, and you are needing to organize tabs by name:

1. Go to tab that you want to name.
1. <kbd>Command</kbd> `+` <kbd>i</kbd>.
1. Under the "info" section, enter desired name in the "Tab Title" field.

---

### Linkages:

* [Quick tip for developers who use OS X](https://news.ycombinator.com/item?id=7051091)
* [barryclark / bashstrap](https://github.com/barryclark/bashstrap)
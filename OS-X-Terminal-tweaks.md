Better color/readability, put this in your `.bash_profile`:

```bash
# http://noahfrederick.com/blog/2011/lion-terminal-theme-peppermint/
# http://osxdaily.com/2013/02/05/improve-terminal-appearance-mac-os-x/
# http://stackoverflow.com/questions/1550288/mac-os-x-terminal-colors
#export PS1="\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33;1m\]\w\[\033[m\]\$ "
export PS1="\[\e[0;31m\]$PWD\[\e[0m\]@\[\e[0;32m\]\h\[\e[0m\]:\[\e[0;34m\]\w\[\e[0m\]\$ "
export CLICOLOR=1
export LSCOLORS=ExFxBxDxCxegedabagacad
alias ls='ls -GFh'
```

Reload using `$ source .bash_profile`.

It also helps to turn on all "Text" options under <kbd>Preferences</kbd> `>` <kbd>Settings</kbd> `>` [Theme] `>` <kbd>Text</kbd>.

Within same section, click on the <kbd>Window</kbd> button and adjust the opacity/blur of the "Background" (click on "Color & Effects").
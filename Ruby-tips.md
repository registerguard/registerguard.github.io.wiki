## Quick 'n' dirty install

Check ruby version:

```bash
$ ruby -v
```

On OS X, use [Ruby Version Manager (RVM)](http://rvm.io/) to manage ruby gems.

> RVM is a command-line tool which allows you to easily install, manage, and work with multiple ruby environments from interpreters to sets of gems.

Installation instructions can be found [on it's site](https://rvm.io/), but here's a quick glimpse:

```bash
$ \curl -L https://get.rvm.io | bash -s stable
```

**Note:** The below commands may required that you `$ sudo ...`; with that said, before reading the next steps, skip to **[The safe way](Ruby-tips#the-safe-way)** below.

Upgrade RVM:

```bash
$ rvm get stable
```

Upgrade RubyGems:

```bash
$ gem update --system
```

Update gems:

```bash
gem update
```

Brew:

```bash
$ brew update
$ brew doctor
```

Update to latest version of Ruby:

```bash
$ rvm install current && rvm use current
```

Check which version of Ruby you have installed:

```bash
$ ruby -v
ruby 1.9.3p194 (2012-04-20 revision 35410) [x86_64-darwin12.1.0]
```

### Links

* [Upgrading to Ruby 2.0 on Mountain Lion](http://architects.dzone.com/articles/upgrading-ruby-20-mountain)
* [How to update Ruby to 1.9.x on Mac?](http://stackoverflow.com/a/14182172/922323)

## The safe way

The above set of instructions mess with the `--system` (that's your System's system) Ruby/gem versions.

Since you got RVM installed, it's probably best to use RVM to manage your RUBY versions.

There's quite a bit of information out on the web, but here's a quick rundown of what I did to get RVM and Ruby working (assuming RVM has already been installed):

Added the below to my `.bash_profile`:

```bash
if [[ -s $HOME/.rvm/scripts/rvm ]]; then
  source $HOME/.rvm/scripts/rvm;
fi
```

From there, after updating my shell, I tried:

```bash$
rvm upgrade 2.0.0
The source ruby was not a valid ruby string.
```

I'm guessing `upgrade` didn't work because there wasn't anything to upgrade.

Running `$ rvm reinstall 2.0.0` did the trick.

Other useful commands:

```bash
$ which ruby
$ ruby --version
$ rvm list
```

### Links:

* [Installing Ruby 2.0.0 with RVM and Homebrew on Mac OS X 10.8 Mountain Lion](http://www.interworks.com/blogs/ckaukis/2013/03/05/installing-ruby-200-rvm-and-homebrew-mac-os-x-108-mountain-lion)
* [Homebrew + RVM > Awesome](http://portertech.ca/2010/03/26/homebrew--rvm--awesome/)
* [Upgrading to ruby 1.9.3](http://www.johnvarghese.com/upgrading-to-ruby-1-9-3/)
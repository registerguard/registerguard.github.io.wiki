Check ruby version:

```bash
$ ruby -v
```

On OS X, use [Ruby Version Manager (RVM)](http://rvm.io/) to manage ruby gems.

> RVM is a command-line tool which allows you to easily install, manage, and work with multiple ruby environments from interpreters to sets of gems.

Installation instructions can be found on it's site, but here's a quick glimpse:

```bash
$ \curl -L https://get.rvm.io | bash -s stable
```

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

**Links:**

* [Upgrading to Ruby 2.0 on Mountain Lion](http://architects.dzone.com/articles/upgrading-ruby-20-mountain)
* [How to update Ruby to 1.9.x on Mac?](http://stackoverflow.com/a/14182172/922323)
What we did to get a clean install of python, virtualenv and virtualenvwrapper:

```bash
$ pip uninstall virtualenvwrapper
# And again, until it says there are no virtualenvwrappers installed
$ pip uninstall virtualenvwrapper
$ pip uninstall virtualenv
# And again, until it says there are no virtualenvs installed
$ pip uninstall virtualenv
$ brew remove python
# And again, until it says there're no pythons installed
$ brew remove python
# Now, we build it back up ... 
$ brew install python
$ pip install virtualenv
$ pip install virtualenvwrapper

```

```bash
$ brew install python
$ brew info python
 ... 
Distribute and Pip have been installed. To update them
  pip install --upgrade distribute
  pip install --upgrade pip
 ... 
```

```bash
$ pip install virtualenv
$ pip install virtualenvwrapper
~~$ source /usr/local/share/python/virtualenvwrapper.sh~~
$ source /usr/local/bin/virtualenvwrapper.sh
```
Helpful page: http://www.lowindata.com/2013/installing-scientific-python-on-mac-os-x/

---

**Note:** Had to comment out references to the pre-brew virtualenv/virtualenvwrapper in my `.profile`, otherwise the `$ source /usr/local/share/python/virtualenvwrapper.sh` above doesn't do anything:

```bash
# export PATH=/opt/local/bin:/opt/local/sbin:/opt/local/lib/postgresql90/bin:$PATH
# export PYTHONPATH=/opt/local/bin/python:$PYTHONPATH
# export PIP_RESPECT_VIRTUALENV=true
# export WORKON_HOME=~/virtualenvs
# export VIRTUALENVWRAPPER_VIRTUALENV=virtualenv-2.7
```

**Also, an odd thing:** Keep having to run the `source` bit above to get virtualenvwrapper to work.

---

So now I can:
```bash
$ mkvirtualenv foo
```

`cd` to where I want to work ... 

```bash
(foo)$ git clone git@github.com:jheasly/django_obit_desk2.git
(foo)$ cd django_obit_desk2
(foo)$ pip install -r requirements.txt
```

##Beware multiple installs of packages!

Keep running `pip uninstall foo` until is says `Cannot uninstall requirement foo, not installed`

Keep running `brew remove foo` until it says there is no keg named foo.

---

## Micky's version
**We'll consolidate instructions later.**

1.

Install Python `2.x` using brew.

Before installation, check your python version and path for comparison's sake.

Details here:

[Homebrew and Python](https://github.com/mxcl/homebrew/wiki/Homebrew-and-Python)

Cool factor: `pip` comes with `brew install python`! Nice!

Now you could check/compare stuff by running:

```bash
$ which python
/usr/local/bin/python
```

The above is the brew python.

... or:

```bash
$ python
Python 2.7.4 (default, May 17 2013, 13:36:15) 
[GCC 4.2.1 Compatible Apple LLVM 4.2 (clang-425.0.28)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
```

... which will start the interactive python interpreter and show you the version number (among other things).

Also, this:

```bash
$ brew info python
```

... will give you some good info, like:

> Executable python scripts will be put in:
>   /usr/local/share/python  
> so you may want to put "/usr/local/share/python" in your PATH, too.

Which means you should open/create a `~/.bash_profile` and add this:

```bash
# Python:
export PATH=/usr/local/share/python:$PATH
```

If you have a `~/.profile`, then you could add the above line to that.

--

**2013/06/19 UPDATE:** When running `$ brew doctor`, I got this message:

> Warning: /usr/local/share/python is not needed in PATH.
Formerly homebrew put Python scripts you installed via `pip` or `pip3`
(or `easy_install`) into that directory above but now it can be removed
from your PATH variable.
Python scripts will now install into /usr/local/bin.
You can delete anything, except 'Extras', from the /usr/local/share/python
(and /usr/local/share/python3) dir and install affected Python packages
anew with `pip install --upgrade`.

... Which means that adding `/usr/local/share/python` to your path is no longer needed.

--

It's also good to know that the order of profile-related files loads in this order:

```
~/.bash_profile
~/.bash_login
~/.profile
```

... whichever one is found first will be used by the shell.

2.

Install `virtualenv` and `virtualenvwrapper`.

Some good instructions found here:

[Installing Pip, Virtualenv & VirtualenvWrapper on OS X](https://jamiecurle.co.uk/blog/installing-pip-virtualenv-and-virtualenvwrapper-on-os-x/)

```bash
pip install virtualenv 
```

Once done, you can see if it's installed via:

```bash
$ pip freeze
```

You can also type:

```bash
$ which virtualenv
/usr/local/share/python/virtualenv
```

... or:

```bash
$ virtualenv
You must provide a DEST_DIR
Usage: virtualenv [OPTIONS] DEST_DIR
...
```

Next, install `virtualenvwrapper`:

```bash
pip install virtualenvwrapper
```

3.

Setup your `virtualenvs` folder.

```bash
cd ~ # Or cd $HOME
mkdir .virtualenvs
```

Add these lines to your `.bash_profile`:

```bash
# Virtualenv & virtualenvwrapper:
export WORKON_HOME=$HOME/.virtualenvs
source /usr/local/share/python/virtualenvwrapper.sh
```

Open a new terminal window and type:

```bash
$ mkvirtualenv
```

... to see if everything is setup properly.

4.

Now let's create our virtual environment!

I decided to call mine `django_1_3`, so I can run multiple versions of Django and keep them organized by name.

```bash
$ mkvirtualenv django_1.3
New python executable in django_1.3/bin/python
Installing setuptools............done.
Installing pip...............done.
```
**WARNING** If you have a space in your HDD, you'll have to edit ~/.virtualenvs/django_1.3/bin/activate and put a `\` before the space in your HDD name.

You should already be in the `django_1_3` virtual environment, but here's how you navigate between envs:

```bash
$ workon # Should list all available environments.
$ workon ENVIRONMENT_NAME_HERE # Activates desired env.
$ deactivate # Exits current env.
```

5.

Next, install Django `1.3.x` (make sure you're working on an env):

```bash
pip install django==1.3.1
```

... that will install django `1.3.x` into the `django_1_3` env.

Now, create a development folder somewhere on your machine. I put mine here:

```
~/development
```

... `cd` to this location and run:

```bash
$ django-admin.py startproject django_1_3
```

... that will create a new Django project called `django_1_3`.

6.

Symlink your GitHub apps.

I put my GitHub repos here:

```
~/mhulse/github
```

Since my Django test project is elsewhere, I symlink the repo's app like so:

```bash
$ ln -s ~/github/registerguard/django-ad-manager/ad_manager/ ad_manager
```

... that creates a symbolic link from my prefered GitHub repository folder to the Django project's folder. This allows me to keep my GitHub boilerplate separate from my Django stuff.

7.

Welcome to Django land!

Now that the app is in your Django app, and you're virtual env is setup with your desired Django version, you can tweak your settings file.

Add `ad_manager` to your `INSTALLED_APPS` setting.

Setup your DB.

See here:

https://gist.github.com/mhulse/1954422

SQL Lite is easy one to get going with, so here's one option:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3', # Add 'postgresql_psycopg2', 'postgresql', 'mysql', 'sqlite3' or 'oracle'.
        'NAME': 'django_1_3',                   # Or path to database file if using sqlite3.
        'USER': '',                             # Not used with sqlite3.
        'PASSWORD': '',                         # Not used with sqlite3.
        'HOST': '',                             # Set to empty string for localhost. Not used with sqlite3.
        'PORT': '',                             # Set to empty string for default. Not used with sqlite3.
    }
}
```

The rest is up to you!
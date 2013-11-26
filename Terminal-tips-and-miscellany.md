### Find:

Traverse entire machine to find a file name:

```bash
$ sudo find / -name "Xcode"
```

`sudo` will suppress barking when trying to read directories where your ordinary login wouldn't have adequate privileges.

`/` starts the search at the machine root and starts working its way down.

---

### Locate:

An alternative to `find` (above) is `locate`.

```bash
$ locate
usage: locate [-0Scims] [-l limit] [-d database] pattern ...
default database: `/var/db/locate.database' or $LOCATE_PATH

$ locate websitesoff403.html
WARNING: The locate database (/var/db/locate.database) does not exist.
To create the database, run the following command:

  sudo launchctl load -w /System/Library/LaunchDaemons/com.apple.locate.plist

Please be aware that the database can take some time to generate; once
the database has been created, this message will no longer appear.

$ sudo launchctl load -w /System/Library/LaunchDaemons/com.apple.locate.plist
```

Now, after the database has been built, you can do some fast searching of your local machine.

---

### Grep:

Find keyword in file:

```bash
$ grep -i error /etc/php.ini
```

---

### Environment variables:

This will print environmental variables "right now":

```bash
$ env
```

It shows you the useful ones, that you need need to know right now.

---

### Get PIDs:

The ps (i.e., process status) command is used to provide information about the currently running processes, including their process identification numbers (PIDs):

```bash
$ ps
```

That will show you what unix shell you're using.

---

### Permissions:

Hidden files:

```bash
$ sudo chmod -R g+w *.*
```

Everything else:

```bash
$ sudo chmod -R g+w *
```

Change user/group for everything in `www/`:

```bash
$ sudo chown -R apache:apache www/*
```

Change group for `.htaccess` file:

```bash
$ sudo chown apache:apache html/.htaccess
```

You could also:

```bash
$ sudo bash
```

... then just drop "sudo" from those other commands.

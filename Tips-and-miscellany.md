### Find:

Traverse entire machine to find a file name:

```bash
$ sudo find / -name Xcode
```

`sudo` will suppress barking when trying to read directories where your ordinary login wouldn't have adequate privileges.

`/` starts the search at the machine root and starts working its way down.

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

Change user/group for everything in `html/`:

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

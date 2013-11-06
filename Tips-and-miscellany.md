###Traverse entire machine to find a filename

```bash
$ sudo find / -name Xcode
```

`sudo` will suppress barking when trying to read directories where your ordinary login wouldn't have adequate privileges.

`/` starts the search at the machine root and starts working its way down.

---

Find keyword in file:

```bash
$ grep -i error /etc/php.ini
```

---

This will print environmental variables "right now":

```bash
$ env
```

It shows you the useful ones, that you need need to know right now.

---

The ps (i.e., process status) command is used to provide information about the currently running processes, including their process identification numbers (PIDs):

```bash
$ ps
```

That will show you what unix shell you're using.

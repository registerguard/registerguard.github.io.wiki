###Traverse entire machine to find a filename

    $ sudo find / -name Xcode

`sudo` will suppress barking when trying to read directories where your ordinary login wouldn't have adequate privileges.

`/` starts the search at the machine root and starts working its way down.

---

Find keyword in file:

```bash
$ grep -i error /etc/php.ini
```

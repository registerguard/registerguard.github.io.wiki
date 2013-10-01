**What is this?** This is the script that pulls Register-Guard obituaries from legacy.com and creates the two includes that are part of the obituary page. It runs daily at 5:50 a.m.

Login to `go` as `newsoper`.

```bash
$ ssh newsoper@projects.registerguard.com
 [ ... buncha login homescreen stuff ... ]
$ /rgcalendar/newsoper/scripts/get_legacies_new.py
```
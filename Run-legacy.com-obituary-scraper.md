**What is this?** This is the script that pulls Register-Guard obituaries from legacy.com and creates the two includes, `/rgcalendar/assets/cron/obitsLegacy.csp` and `/rgcalendar/assets/cron/obitsLegacyLinksByDate.csp`,
that are included in the DT obituary page, http://registerguard.com/rg/news/obituaries/. It runs daily at 5:50 a.m.

Login to `go` as `newsoper` and run the Python script from the command line.

```bash
$ ssh newsoper@projects.registerguard.com
 [ ... buncha login homescreen stuff scrolls by ... ]
$ /rgcalendar/newsoper/scripts/get_legacies_new.py
```

Done!
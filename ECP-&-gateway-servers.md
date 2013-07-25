For a broad brush look at a server's load average, logon to your gateway server and run (Solaris):

```
# uptime
 11:57pm up 44 mins(s), 2 users, load average: 0.08, 0.13, 0.14
```

**Note:** Look at load average section; if the set of three numbers are at, or above, the `3`, `4`, or `5` average, then you're servers are probably in trouble and it's probably time for a restart.

The load average numbers can be translated to: `[1 minute load average]`, `[5 minute load average]`, `[15 minute load average]`

To see a report on active process statistics, run:

```bash
$ prstat -a # Solaris, use "top" for unix systems.
```

In its simplest form, `prstat` reports statistics about processes currently on the system, sorted by cpu usage and updated every 5 seconds. By default, it will show as many processes as fit in the window or terminal where it is being run.
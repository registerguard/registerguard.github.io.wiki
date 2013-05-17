##### View logs:

```bash
$ cd /your/log/location
```

... `tail` the error log:

```bash
tail -f foo.error.log
tail foo.error.log
```

... or `tail` the access logs:

```bash
tail -f foo.access.log
tail foo.access.log
```

---

##### Restart:

Nginx:

```
sudo service nginx restart
```

Varnish:

```bash
sudo service varnish restart
```

If ya got Varnish running, you'll probably want to restart both if you're gonna restart one.
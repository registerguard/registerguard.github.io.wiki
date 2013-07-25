**Note:** This below information is from our head/senior DBA/SA/NA.

---

The script I use to check `/var/adm/messages` file for error lines is called `msgscheck`:

```
#!/bin/bash
#
# Checks the /var/adm/messages file for error lines and forwards and
# email if it finds any.

grep -n "`date +%b\ %d`" /var/adm/messages | grep -i error > /tmp/msgerrs.today

mailx -s"Errors" recipient1@site.com recipient2@site.com < /tmp/msgerrs.today
```

It is run via a crontab on our Caché data server. I run it three times a day. At `07:55` to get any error occurring since midnight; at `15:55` to get any that popped up during the day; and finally, at `23:55` to get a summary of all of the errors occurring during the day.

### About the script:

* `#!/bin/bash` determines the shell used to run the script. In this case the bash shell.
* `grep -n "``date +%b\ %d``" /var/adm/messages` returns all lines in the file with the current day's date.
	* The `grep` command searches the files for the string that follows.
	* The `"``date +%b\ %d``"` concatenates the Month and the Day from the date command into the search string. The `"-n"` flag puts line numbers in front of the error line in case we want to go back and see what lines are around the error line.
* The result is piped to `grep -i error`; this Returns all lines that have the current days date that also contain the word "Error."
	* The `-i` switch tells grep to ignore the case of the letters so it returns lines containing "Error" or "error"
* `> /temp/msgerrs.today` creates a file containing the lines with the error messages.
* The "mailx" program creates the email.
	* The `-s` switch adds a subject to the email.
	* The "To:" is handled by the space separated email addresses.
	* The `< /tmp/msgerrs.today` file feeds the body of the message to the email program.

If there were no errors the `msgerrs.today` file is empty and you get a blank email. **No news is good news when dealing with error messages.**

---

**Important:** On a Solaris system, the log files should be located in `/var/adm/messages`; on a Unix/Linux system, the logs are kept in `/var/logs`. YMMV.
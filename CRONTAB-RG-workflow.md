1. Put script in scripts folder under that user's home directory.
1. Make sure script has owner executable permissions: `chmod u+x my_script.py`
1. Go to that user's cron and make a backup using: `crontab -l > crontab/crontab.YYYYMMDD.txt` (this creates a backup).
1. God to backup in `/crontab` and duplicate it.
1. Edit the duplicate to your liking.
1. Once your ready, load your cron text file by: `crontab crontab/crontab.YYYYMMDD-duplicate.txt`
1. For testing's sake, sometimes you can set the cron to run sooner than later for testing. Or, you can wait.
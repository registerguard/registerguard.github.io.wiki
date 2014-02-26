This came from http://support.apple.com/kb/TS5237, which, technically, is telling you how to remove a pre-release version of OS X Server, but it worked for a release version.

Remove:

* The `Server app`.
* `/Library/Preferences/com.apple.serverd.plist`
* `~/Library/Preferences/com.apple.serverd.plist`
* `/Library/Preferences/com.apple.servermgrd.plist`
* `~/Library/Preferences/com.apple.servermgrd.plist`
*  ... and basically anything else `com.apple.serve*.plist` in yours and the System's `/Library/Preferences`
* The folder `/Library/Server`
* Check for `~/Library/Server`; don't think there was one, but just to be sure ... 

====

Instead of going through the above, I wonder if [vagrant](http://www.vagrantup.com/) ("Create and configure lightweight, reproducible, and portable development environments.") is a better deal.
This came from http://support.apple.com/kb/TS5237, which, technically, is telling you how to remove a pre-release version of OS X Server, but it worked for a release version.

Remove:

* The pre-release version of `Server app`.
* `/Library/Preferences/com.apple.serverd.plist`
* `~/Library/Preferences/com.apple.serverd.plist`
* `~/Library/Preferences/com.apple.serverd.plist`
* `/Library/Preferences/com.apple.servermgrd.plist`
* `~/Library/Preferences/com.apple.servermgrd.plist`
*  ... basically anything `com.apple.serve*.plist` in yours and System `/Library/Preferences`
* The folder `/Library/Server`
* Check for `~/Library/Server`; don't think there was one, but just to be sure ... 


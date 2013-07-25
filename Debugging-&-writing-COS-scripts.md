## My typical code development workflow

The below information applies to both our test and production servers. It goes without saying, but it's always best to develop and test new code on your test server before bringing over to a production machine.

With that said, when I start a new script, I usually create a "test" CSP file and put it in a `/demos` folder at the root of my publication. I like to start fresh scripts in this folder, outside of a defined Lightning "Section", because I can really focus on the code and see the errors that normally are hidden due to the way DTI has setup the system setup to display errors.

Once I create a new `csp` page, I start simple. I focus on all the small bits and pieces that will eventually make up the larger part of my code. Even if the code isn't for a larger script/project, I still like to use these standalone `csp` pages to test even the smallest bit of code. 

## Argumentless `zwrite`:

When I'm developing COS, I always put this code at the bottom of my test page:

```
<script language="cache" runat="server">
	
	; Debug:
	write !, "<pre>"
	try {
		set currIO = ##class(%SYS.NLS.Device).SetIO("HTML")
		zwrite
	}
	catch {
		write "ERROR: ", $ZERROR
	}
	if ($get(currIO) '= "") {
		do ##class(%SYS.NLS.Device).SetIO(currIO)
	}
	write "</pre>"
	
</script>
```

Without any other code on the page, this should be similar to the output you'll see:

```
%CSPsc=1
%request=<OBJECT REFERENCE>[1@%CSP.Request]
%response=<OBJECT REFERENCE>[2@%CSP.Response]
%session=<OBJECT REFERENCE>[3@%CSP.Session]
currIO="UTF8"
```

The above code is extremely useful for when it comes to catching leftover variables (e.g., variables you forgot to `kill`) and/or when there's an error in the code.

External links:

* [Caché, Ensemble, DeepSee › Applying ..EscapeHTML to argumentless write OR zwrite?](https://groups.google.com/d/topic/intersystems-public-cache/-CmAIWmtHdY/discussion)
* [2013.1: Caché ObjectScript Reference: ZWRITE: ZWRITE Without an Argument](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=RCOS_czwrite#RCOS_C64246)
* [2013.1: Caché ObjectScript Reference: WRITE: WRITE without an Argument](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=RCOS_cwrite#RCOS_C63372)
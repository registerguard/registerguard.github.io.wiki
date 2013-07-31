Not everyone may have access to the SMP, but if you do, there's a few tips and areas that you might find useful.

### Documentation

* **SMP docs:** [2013.1: Caché System Administration Guide: Using the Management Portal](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=GSA_using_portal)
* [InterSystems Online Documentation: Caché System Administration](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=SETSysAdmin)
* [2013.1: Monitoring Log Files](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=GCM_dashboard#GCM_dashboard_logs)

### How to access

Access the SMP using a URL similar to this:

<http://DATASERVER:12345/csp/sys/UtilHome.csp>

You may need to convert `http` to `https` and you'll need to know the correct port number and a login/password.

Once logged in, you'll see several sections to look at.

**Note:** Each ECP server has its own System Management Portal. Normally, FWIK, if you make a change on the data server SMP, you'll want to make that same change on the ECP SMP's as well.

### Useful sections

Here's a few that I find interesting (we're on 2009.1 system):

1. **Data Management:** Database management tasks. 
	* **Classes:** Browse through the Caché/DTI/custom code documentation found on your system.
	* **SQL:** Most useful tools here are the "Browse SQL Schemas" and "Execute SQL Statement" sections.

2. **Operations:** System operation tasks.
	* **System Logs:** View activity and error logs.
		* **View Application Error Log:** Namespaces that contain application errors.
		* **View Console Log:** Lots of cryptically good information can be found here.
		* **View xDBC Error Log:** Namespaces contain ODBC or JDBC errors.
	* **Journals:** View system journal information.
		* Click on "View" to view the details of a database journal files.

Really, just poke around the SMP and [read the docs](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=SETSysAdmin). You'll find a ton of really useful and interesting information in this area of your system.

### More on Journal logs

When view journal logs ([Home] > [Journals] > [View Journal]), here's a few tips:

1. The differing colors a single process; each process can contain many actions.
2. You can determine the owner of a process (specifically, the lower-numbered processes) by noting the process number and visiting [Home] > [Processes]. From there, type-in the process number into the "filter" field.
Not everyone may have access to the SMP, but if you do, there's a few areas that you might find useful.

* **SMP docs:** [2013.1: Caché System Administration Guide: Using the Management Portal](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=GSA_using_portal)
* [InterSystems Online Documentation: Caché System Administration](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=SETSysAdmin)

Access the SMP using a URL similar to this:

<http://DATASERVER:12345/csp/sys/UtilHome.csp>

You may need to convert `http` to `https` and you'll need to know the correct port number and a login/password.

Once logged in, you'll see several sections to look at. Here's a few that I find interesting (we're on 2009.1 system):

1. **Data Management: Database management tasks** 
	* **Classes:** Browse through the Caché/DTI/custom code documentation found on your system.
	* **SQL:** Most useful tools here are the "Browse SQL Schemas" and "Execute SQL Statement" sections.

2. **Operations: System operation tasks**
	* **View activity and error logs**
	* **View Application Error Log:** Namespaces that contain application errors
	* **View Console Log:** Lots of cryptically good information can be found here.
	* **View xDBC Error Log:** Namespaces contain ODBC or JDBC errors.

Really, just poke around the SMP and [read the docs](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=SETSysAdmin). You'll find a ton of really useful and interesting information in this area of your system.

For example, here's 2013.1 [docs on "Monitoring Log Files"](http://docs.intersystems.com/cache20131/csp/docbook/DocBook.UI.Page.cls?KEY=GCM_dashboard#GCM_dashboard_logs).
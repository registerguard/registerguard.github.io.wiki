1. **Create GitHub personal account.**

	<https://github.com/>

1. **Create an "Organization" account.**

	This step is optional, but If you plan doing this for your newspaper company, then you might consider creating an "organization" account:

	<https://github.com/blog/674-introducing-organizations>

1. **Privatize.**

	Because you probably don't want anyone seeing your Publication's code, I'd highly recommend you buy a plan that allows for "private" repositories:

	<https://github.com/plans>

	We're on the "Small $12/mo" plan.

1. **Get the app.**

	Install GitHub for Windows:

	<http://windows.github.com/>

1. **Repo creation.**

	Now, create a repository on GitHub:

	<https://help.github.com/articles/create-a-repo>

	1. Name it (I gave it the same name as our publication).

	1. Add a description.

	1. Make it private.

	I typically don't initialize the repository with a `README` as I have my own set of boilerplate files I like to grab from:

	<https://github.com/registerguard/gh-boiler>

1. **Clone the newly created repository onto your local computer.**

	1. Open GitHub for Windows
	1. Find the repository in list of repositories and click on the blue link that says "clone" (if this is your first time using GitHub then there should only be one repository to clone).
	
	By default, GitHub for Windows will put cloned repos in a "GitHub" folder in your documents folder.
	
	Example: `~/Documents/GitHub/rg/`
	
	... where "rg" is the name of our publication, and repository.

	1. Minimize GitHub for Windows.

7.

Add boilerplate files to your local repository folder.

In my case, I created a .gitattributes, .gitignore and README.md file.

Contents of the two dot files:

<https://github.com/registerguard/gh-boiler/blob/master/.gitattributes>
<https://github.com/registerguard/gh-boiler/blob/master/.gitignore>

Put anything in the README.md you want and have fun using GitHub flavored MarkDown:

<https://help.github.com/articles/github-flavored-markdown>

8.

In Dreamweaver, edit your publication's site definition.

In the "Site Setup" dialog, Go to "Advanced Settings" and turn on "Cloaking":

* Check "Enable Cloaking"
* Check "Cloak files ending with:".

... and add these to the list:

.git .gitattributes .gitignore .md

Next, edit the "Local Site Folder" field and point it to:

C:\Users\Administrator\Documents\GitHub\rg\

9.

Now that your local site is pointing to the new repo, in the Dreamweaver local file view, click the publication folder and then click the green arrow "Get files from remote" button.

Download your entire publication.

Wait for the download to complete.

10.

Minimize Dreamweaver and open up GitHub for Windows.

From the repositories view, click on the blue arrow for you publication's repository.

From there, you should see a yellow box that says "uncommitted changes" (in this case, because it's the first time you've committed anything, your whole site should need to be committed).

Type-in
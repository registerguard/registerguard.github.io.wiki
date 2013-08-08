### ... in 10 easy steps:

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

1. **Hot cloning action.**

	Clone the newly created repository onto your local computer.

	1. Open GitHub for Windows
	1. Find the repository in list of repositories and click on the blue link that says "clone" (if this is your first time using GitHub then there should only be one repository to clone).

		By default, GitHub for Windows will put cloned repos in a "GitHub" folder in your documents folder.

		Example: `~/Documents/GitHub/rg/`

		... where "rg" is the name of our publication, and repository.

	1. Minimize GitHub for Windows.

1. **Boilerplate files.**

	Add boilerplate files to your local repository folder.

	In my case, I created a `.gitattributes`, `.gitignore` and `README.md` file.

	Contents of the two dot files:
	1. <https://github.com/registerguard/gh-boiler/blob/master/.gitattributes>
	1. <https://github.com/registerguard/gh-boiler/blob/master/.gitignore>
	
	--
	
	**Update Aug. 8, 2013:** I opted to ignore those stinkin' `_notes` folder (and their pesky `dwsync.xml` children files). To do this, you'll want to add `_notes` to your `.gitignore file. For example:
	
	```
	# Project-specific: #
	#####################
	
	# Ignore scattered _notes directories that Dreamweaver uses to keep track
	# of its edits and concurrency:
	
	*/_notes
	```
	
	**Note:** If you've already committed the `_notes` folder & `dwsync.xml` files to your repo, they you'll want to read [this](http://www.lazydada.com/2011-08-30/remove-and-ignore-dreamweaver-dwsync-xml-files-from-your-git-repo/) or [this](http://stackoverflow.com/a/3469805/922323) (don't stress if you remove the files from your local disk, as Dreamweaver will just re-create them as needed).
	
	**See also:** [Preventing the _notes folders from being created](http://forums.adobe.com/docs/DOC-1671)
	
	--
	
	Put anything in the `README.md` you want, and don't forget to have fun using GitHub flavored MarkDown:
	
	<https://help.github.com/articles/github-flavored-markdown>

1. **Update Dreamweaver site.**

	In Dreamweaver, edit your publication's site definition:

	1. **IMPORTANT STEP:** In the "Site Setup" dialog, Go to "Advanced Settings" and turn on "Cloaking":
		* √ "Enable Cloaking"
		* √ "Cloak files ending with:", and add these file/folder types: `.git` `.gitattributes` `.gitignore` `.md` (this makes it so the DTI Dreamweaver plugin doesn't sync these files to the remote).
	1. Next, edit the "Local Site Folder" field and point it to:

		```txt
		C:\Users\Administrator\Documents\GitHub\rg\
		```

1. **Get files.**

	Now that your local site is pointing to the new repo:

	1. In the Dreamweaver local file view, click the publication folder and then click the green arrow "Get files from remote" button.
	1. Download your entire publication.
	1. Wait for the download to complete.

1. **First GitHub commit.**

	Minimize Dreamweaver and go back to (or open) GitHub for Windows.

	1. If you are not already viewing your repo's "detail" view, then from the main window's "repositories" view click on the blue arrow for you publication's repository ...
	1. ... once you are in the repository's "detail" view, you should see a yellow box that says "uncommitted changes" (in this case, because it's the first time you've committed anything, your whole site should need to be committed). Type-in a "commit message" (because I'm a complete nerd, I like to type "Hello world!" for first time commits).
	1. Click the small gray "<b>publish</b>" link/button.
	1. Wait for the "<b>publish</b>" link to change to "<b>√ in sync</b>".

	**That's it!** Visit your publication's repository on the net:
	
	<https://github.com/USER-OR-ORGANIZATION-NAME/REPO-NAME>

---

### Some tips:

1. Discussion: [DTI: Lightning-dev (English) › Tip: Simple Git version control for a DTI Publication](https://groups.google.com/d/topic/dti-lightning/Lxl6jJvD5EE/discussion)
1. Now that you have your site in version control, you can edit it using your normal DTI workflow. At the end of the day, I like to sync my DW site and commit the latest changes to GitHub.
1. Alternatively, you can use GitHub for Windows to commit changes throughout the day and then do a GitHub sync at end of day.
1. At The Register-Guard, we have two or three people that edit edit Dreamweaver publication files and my computer is the only machine setup with GitHub version control. In order to maintain a hassle-free workflow, I follow these simple guidelines:
	* I make it a point to synchronize GitHub files before I start work in Dreamweaver.
	* I do a Dreamweaver "sync" before editing any files for the day. I do another sync at the end of the day.
	* At the end of the day, I push all of my day's changes to GitHub.
1. ~~Sync Dreamweaver's `_notes` folders and files? Good question! I'm contemplating on adding `_notes` and `_notes/*` to my `.gitignore` file. After all, are the `_notes` files really needed for anything mission critical?~~ **Update:** I've added notes about the `_notes` folder (no pun intended) in the steps above. Goodbye `_notes`, it was nice knowin' ya (NOT).
The InVEST User's Guide is maintained in `RST` (reStructured Text) files that are rendered into the html pages seen here: http://releases.naturalcapitalproject.org/invest-userguide/latest/. This wiki explains the options for editing the User's Guide.

Option C requires that you are a member of the NatCap Github organization. If you are not a member but would still like to contribute changes, we welcome that. You must use Option A or B.

## Option A: Clone a fork of this repository and make changes locally
If your edits are substantial such that you might want more than one sitting to complete them, and/or want to save your progress incrementally along the way, then this is a good option. 

See this repository's `readme` file for notes on building the documentation locally in order to review changes before pushing them back to github. If you are a member of NatCap, you may also choose to setup your fork to run GitHub Actions workflows that will build and deploy a dev build of the User's Guide that you may preview. See more details under Option B. After making your changes, open a Pull Request back to the `natcap/invest.users-guide` repository.

## Option B: Fork this repository and edit `rst` files on your forked github repository
If your edits are substantial such that you might want more than one sitting to complete them, and/or want to save your progress incrementally along the way, then this is a good option. 

1. Go to https://github.com/natcap/invest.users-guide and click the "Fork" button at the top-right. This will create a copy of the repository at `https://github.com/<your username>/invest.users-guide`. (If you have already forked the natcap repo in the past, you may want to go to your fork and "sync forks" now).
2. Go to your fork and find the branches menu (`https://github.com/<your username>/invest.users-guide/branches`) and create a "New Branch" based on your fork's `main`, assuming you already synced with the "upstream" natcap repo.
3. Go back to the "<>Code" tab of your repo, make sure to select your new branch from the dropdown menu near the top of the page.
4. Now edit `rst` files in the same manner described under Option C. Make as many incremental commits as you wish along the way in order to save the changes.
5. If you have setup your fork to do so, each commit you make will trigger a GitHub Actions workflow that builds a development build of the User's Guide. This is a convenient way to preview your changes before they go live. Find the URL of this "dev build" in the "sw-invest-ug" Slack channel. Ask Dave about how to get these workflows setup.
6. When all your changes are finished, find the "New Pull Request" button near the top of `https://github.com/<your username>/invest.users-guide`.  "base repository" should be `natcap/invest.users-guide` and "head repository" should be `<your username>/invest.users-guide`.
7. Write a note and click the green pull request button. Use the right-hand sidebar to request a maintainer of the natcap/invest-users-guide repository to review and merge your pull request. 

## Option C: Directly edit `rst` files in this github repository

If the changes you wish to make are very small and quick (e.g. fixing a typo, adding/removing a few sentences), this is an acceptable option. This is *not* a good option if the changes are substantial, will take time to complete, involve things like embedded content, or math equations. See Options A & B.

1. Go to https://github.com/natcap/invest.users-guide/tree/main/source and click on the `rst` file you wish to edit.
2. Once you are on a page such as https://github.com/natcap/invest.users-guide/blob/main/source/delineateit.rst, click the pencil icon to edit the file. 
3. At this point you see the raw rst file, and can make your edits. Use the "Preview Changes" tab to view your changes before saving them. Note that not all of the rst content can be previewed here. But it's useful for previewing text and headings. If you are changing more complicated content, you should probably use Option A or B.
4. If the changes look good, fill in the form at the bottom to "Commit Changes". If the changes were very minor, you may choose "commit directly to the main branch". If the changes are significant and you would like someone else to review them before they go live, choose "create a new branch and start a pull request" (although honestly you should probably be working with Option A or B in this case).
5. Any changes committed directly to the `main` branch will trigger an automated build of the User's Guide. Once complete, the new version will be live at http://releases.naturalcapitalproject.org/invest-userguide/latest/. You may use the "Actions" tab at the top of this github page to view the status of the build.

## Extra: Guidance on reStructuredText syntax.
Here's a cheatsheet to help with commonly used formatting: 

https://github.com/ralsina/rst-cheatsheet/blob/master/rst-cheatsheet.rst

And here's an online tool for generating the rst for tables. It's even possible to import a CSV using this tool. Be sure to choose the `reSturcturedText` tab, there are ton of other formats available here. 

https://truben.no/table/

Note that the User's Guide is built with [Sphinx](https://www.sphinx-doc.org/en/master/index.html), and so there are a number of non-standard RST "directives" that are also present in the User's Guide but are not part of the official ReStructuredText language.

https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html
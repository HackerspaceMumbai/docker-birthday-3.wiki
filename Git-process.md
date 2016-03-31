Welcome to the docker-birthday-3 wiki!

All Pull Requests need to be made against the stage branch. Pull Requests made against master will be REJECTED.

We follow feature based development. If you are making major changes, create a new issue (or comment on the existing issue) and tell that you are working on it (we might already be working on it). And work on a new branch. For example,

`git checkout -b large-bug-fix-issue-19`

Please make sure you merge the latest commits from stage into your pull request at the time of creating it. If there are conflicts while merging your pull request we will ask you to pull the latest changes, resolve conflicts, and come back. To do this:

`# add remote repo if you haven't already`
`git remote add upstream git@github.com:MumbaiHackerspace/docker-birthday-3.org.git`

`# fetch and incorporate upstream changes`

`git fetch upstream`

`git checkout stage`

`git pull --rebase upstream stage`

`# go back to your branch and resolve the issues`

`git checkout large-bug-fix-issue-19`

`git rebase stage`
Optional: Install editorconfig plugin on your editor/IDE, in order to maintain consistence file formatting.

'How to run it locally

`cd app_directory`
`npm install`
`npm start`

To check which branch you are currently on:
`git branch`
will list all the branches and place a star next to the one you are on.

To switch to an existing branch:
`git checkout branch-name`

To create a new branch and switch to it:
`git checkout -b branch-name`

To get a new branch from remote:
`git checkout -b branch-name origin/branch-name`

When you `git push`, you must be on the branch that you want to push. If you created a new branch, then to push that branch, you will need to do:
`git push -u`

For a visual guide to get started with branches, check out [http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
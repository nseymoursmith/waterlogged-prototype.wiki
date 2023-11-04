# What is this page?

The idea is to keep a log of simple git commands that are useful for the project
- ideally minimising the amount of 'damn you, git!' moments.

## Squash commits

Let's say you've done 5 commits with hashes a, b, c, d, e. The commit messages
for b, c, d are like 'gaaah why...' or 'work in progress'. Ideally, you don't
want to have unhelpful commit messages.

In this instance, you can squash commits. This will take the commits between a-e
and put them into a single commit, with a useful message.

* `git reset a --soft` (This resets to hash a but keeps your changes and
  uncommited files)
* `git add .` (adds the files from commits b, c, d, e)
* `git commit -m "My new message here"` (commits those files)
* `git push --force` (forces the next commit from hash a to be the files from b,
  c, d, e, removing hashes b, c, d, e from the git log)

## Create branch / merge branch

If two people are working on the same project, it's often useful to create a
branch - this means that you can diverge from the main branch, work on your
code, and then bring it back in line at your convenience.

`git checkout -b my-branch-name`

From there if you add / commit / push as normal, your work is on a separate
branch.

That separate branch can be brough inline with the main branch with:

`git merge main-branch-name-here`

When you're ready to merge, go to [this page](https://github.com/nseymoursmith/waterlogged-prototype/pulls),
click 'new pull request'. The 'base' is the branch that will have the code
pulled into it, and the 'compare' is the branch that you've been working on.
The UI should walk you through that - and you can squash commits here as well
(which makes for cleaner code).



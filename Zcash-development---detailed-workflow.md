These are the typical steps to get a change incorporated into the Zcash source code base. All code changes must be reviewed. At a high level:
1. Create a local source code clone (sometimes called a sandbox)
1. Make code changes and test them
1. Copy code changes to GitHub to be reviewed
1. Create a pull request (request for others to review your changes)
1. Loop: while there are suggested changes, make them, get them reviewed
1. Changes are committed to the official source repository _XXXXXXX need to document this better_

_It is required to use the pull review process, even for a trivial change, even if you're fixing a typo in a comment or a document._

# one-time setup: Create your private repository on GitHub
If you don't already have a personal GitHub account, create one. Throughout what follows, substitute your GitHub private name for YourName.) Then visit https://github.com/zcash/zcash and click on `Fork` near the upper-right corner. This will create https://github.com/YourName/zcash

This repository will store your changes while they're being reviewed. Even if you have permission, _do not_ create branches within zcash/zcash.

Clone your repository to create a copy on your local machine and set some things up:
```
$ git clone git@github.com:YourName/zcash.git
$ cd zcash
$ git remote set-url origin git@github.com:YourName/zcash.git
$ git remote add upstream git@github.com:zcash/zcash.git
$ git remote set-url --push upstream DISABLED
$ git fetch upstream
$ git branch -u upstream/master master
```
Your `.git/config` should look like the following:
```
[core]
	repositoryformatversion = 0
	filemode = true
	bare = false
	logallrefupdates = true
[remote "origin"]
	url = git@github.com:YourName/zcash.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
	remote = origin
	merge = refs/heads/master
[remote "upstream"]
	url = git@github.com:zcash/zcash.git
	fetch = +refs/heads/*:refs/remotes/upstream/*
	pushurl = DISABLED
```
If it doesn't look like that, it may be advisable to ask for help. The most important line is the last one that disables upstream pushes.

Most people use this single clone (sandbox) for all their work, even if working on multiple projects at the same time. It is easy to switch between projects (using `git checkout`). But there is nothing wrong with having multiple clones (other than requiring more disk space).

## making a code change

Now you want to work on a change. To make this description concrete, let's say you want to fix this issue: https://github.com/zcash/zcash/issues/2984. Go to your zcash repository on GitHub, click on _Branch: master_ and type in the name of your new branch, such as `2984-libsnark-debug-logging` (issue number and a concise form of the issue title, separated by dashes or underscores).

Back at your shell window:
```
$ git checkout 2984-libsnark-debug-logging
```
Now make your code changes. If the changes take days or weeks, you may want to periodically synchronize with github. This will bring changes others have made to `zcash/zcash` into your repository (both your `master` branch and your issue-branch, both locally and on github):
```
$ git checkout master
$ git fetch upstream
$ git merge upstream/master
$ git push origin master
$ git checkout 2984-libsnark-debug-logging
$ git rebase master
$ git push origin master
```
When you're ready for your changes to be reviewed, follow the previous steps to synchronize with `zcash/zcash`, then commit your change all the way to GitHub:
```
$ git add [files...] # default is all files, be careful not to add unintended files
$ git commit -m 'Disable libsnark debug logging in Boost tests'
$ git push
```
Common practice is to make the commit message the same as the title of the issue, or something close to that (keep it concise, no more than about 75 characters). Your commit comment can be multi-line, but the first line should stand alone as a concise summary of the change.

Now go to your GitHub page, and you should see that GitHub has magically noticed that you have a new commit, and there is a big green `Compare & pull request` button; click on it. Write a brief summary comment for your PR -- this first comment should be no more than a few lines because it ends up in the merge commit message. This comment should mention the issue number preceded by a hashtab (for example, `#2984`).

_Advanced technique:_ https://help.github.com/articles/closing-issues-using-keywords/

Add a second comment if more explanation is needed. If you click on Commits, then your specific commit (in this example, we're assuming there will be only one, but there can be many), you can see  the diff of that commit; it's advisable to verify it's what you expect. You can also click on the small plus signs that appear when you hover over the lines on either the left or right side, and add a comment specific to that part of the code. This is very helpful, as you don't have to tell the reviewers (in a general comment) that you're referring to a certain line in a certain file.

If you do want to add a bunch of comments, do so _before_ adding reviewers. Otherwise they will get a separate email for each comment you add. Once you're happy with the documentation you've added to your PR, select reviewers along the right side. For a trivial change (like the example here), one reviewer is enough, but generally you should have at least two reviewers, one of whom should be experienced. It may be good to add one inexperienced engineer as a learning experience for that person.

## review time passes by...
By the time you get review comments, the main code base may have advanced. To get your branch back in sync with `zcash/zcash` follow the steps explained earlier. If you make review changes and follow the normal procedure to push these changes, there will be a separate commit that would be nice to avoid so that the history is cleaner. To avoid this second commit:
```
$ git reset HEAD~
```
Your change will be "popped" back out into modified files that no longer appear to be committed. Make your (further) changes. Then:
```
$ git commit -m 'Disable libsnark debug logging in Boost tests'
$ git push -f
```
Most people use the same commit message, because it usually takes too many characters to describe what exactly this review comment change is. The `reset` and `push -f` (for "force") magic cause your previous commit (that others reviewed) to be _replaced_ by this new commit (which will also include the changes for the previous commit), so both sets of changes (pre- and post-review) will be included in the same commit.

Then add a comment to the PR to the effect, "made suggested changes, force-pushed" (which will let people understand why there's not a separate commit for the review changes).

Sometimes enough time has passed while the review was in progress that there will be merge conflicts; in this case you can't use force-push.

This procedure can be repeated any number of times.

_XXXXXXXX now should explain what happens when second ACK occurs, I think automatic merge to master?_
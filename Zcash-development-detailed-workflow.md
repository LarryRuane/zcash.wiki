These are the typical steps to get a change incorporated into the Zcash source code base. All code changes must be reviewed. This article does not attempt to document all workflows, only the most common one in which one developer is making a simple change. At a high level:
1. Create a local source code clone (sometimes called a sandbox)
1. Make code changes and test them
1. Copy code changes to GitHub to be reviewed
1. Create a pull request (request for others to review your changes)
1. Loop while there are suggested changes: make changes, get them reviewed
1. One of the experienced reviewers ensures the changes are committed to the official source repository (see the [main Zcash development article](https://github.com/zcash/zcash/wiki/Zcash-development))

_You are **required** to use the pull-request review process, even for a trivial change, even if you're fixing a typo in a comment or a document._

# One-time setup: Create your private repository on GitHub
If you don't already have a personal GitHub account, create one. Throughout what follows, substitute your GitHub private name for YourName.) Then visit https://github.com/zcash/zcash and click on `Fork` near the upper-right corner. This will create https://github.com/YourName/zcash and your browser will take you to that page.

This repository will store your changes while they're being reviewed. Even if you have permission, _do not_ create branches within zcash/zcash.

Clone your repository to create a copy on your local machine and set some things up:
```
$ git clone git@github.com:YourName/zcash.git
$ cd zcash
$ git config user.email youremail@z.cash
$ git config user.name 'Your Name'
$ git remote set-url origin git@github.com:YourName/zcash.git
$ git remote add upstream git@github.com:zcash/zcash.git
$ git remote set-url --push upstream DISABLED
$ git fetch upstream
$ git branch -u upstream/master
```
These commands should cause your `.git/config` to look like the following:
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
	remote = upstream
	merge = refs/heads/master
[remote "upstream"]
	url = git@github.com:zcash/zcash.git
	fetch = +refs/heads/*:refs/remotes/upstream/*
	pushurl = DISABLED
```
(Instead of executing the commands, you may simply edit your `.git/config` file to have this content.) If it doesn't look like that, it may be advisable to ask for help. The most important line is the last one that disables upstream pushes.

Most people use this single clone (sandbox) for all their work, even if working on multiple unrelated changes at the same time. But there is nothing wrong with having multiple clones (other than requiring more disk space).

## Making a code change

Now you want to work on a change. To make this description concrete, let's say you want to fix this issue: https://github.com/zcash/zcash/issues/2984. Create a new branch:
```
$ git checkout master
$ git pull
$ git checkout -b 2984-libsnark-debug-logging
$ git branch -u upstream/master
```
(The first command may cause git to tell you that you are in a detached head state; that's okay.) Now make your code changes. For the purposes of this document, let's assume your changes are simple enough that they don't justify multiple commits (before the review); your changes simply exist as (unstaged) modified files. You can use `git stash` to save your changes in a lightweight way if you want to switch to a different branch to work on something else (`git checkout`).

It may take days or weeks to make changes (or wait for reviews), so you may want to periodically synchronize with github. This will bring changes others have made to `zcash/zcash` into your repository:
```
$ git stash
$ git rebase upstream/master
$ git push -f origin
$ git stash pop
```
When you're ready for your changes to be reviewed, follow the previous steps to synchronize with `zcash/zcash`, then commit your change all the way to GitHub:
```
$ git add [files...] # default is all files, be careful not to add unintended files
$ git commit -m 'Disable libsnark debug logging in Boost tests'
$ git push origin
```
Common practice is to make the commit message the same as the title of the issue, or something close to that (keep it concise, no more than about 75 characters). Your commit comment can be multi-line, but the first line should stand alone as a concise summary of the change.

Now go to your GitHub page, and you should see that GitHub has magically noticed that you have a new commit, and there is a big green `Compare & pull request` button; click on it. Write a brief summary comment for your PR -- this first comment should be no more than a few lines because it ends up in the merge commit message. This comment should mention the issue number preceded by a hash symbol (for example, `#2984`).

_Advanced technique:_ https://help.github.com/articles/closing-issues-using-keywords/

Add a second comment if more explanation is needed. It's important to explain why this pull request should be accepted. State whether the proposed change fixes part of the problem or all of it; if the change is temporary (a workaround) or permanent; if the problem also exists upstream (Bitcoin) and, if so, if and how it was fixed there. The PR will have an initial title, but it's often good to adjust it. If the PR is going to take some time to create, prepend `[WIP]` (work-in-progress) to the title; that tells others that you're still creating the PR.

If you click on `Commits`, you should see the diff of that commit; it's advisable to verify it's what you expect. You can also click on the small plus signs that appear when you hover over the lines on either the left or right side and add a comment specific to that part of the code. This is very helpful, as you don't have to tell the reviewers (in a general comment) that you're referring to a certain line in a certain file.

Add comments _before_ adding reviewers, otherwise they will get a separate email for each comment you add. Once you're happy with the documentation you've added to your PR, remove `[WIP]` from the title, and select reviewers along the right side. For a trivial change (like the example here), one reviewer is enough, but generally you should have at least two reviewers, at least one of whom should be experienced. It may be good to add one less experienced engineer as a learning experience for that person.

In your PR, you will see this tempting button:
![big green button](images/github-merge-button.png)
_Do **not** click on this button!_ We use a different process (`zkbot`, `Homu`) to merge code.

## Review time passes by...
By the time you get review comments, the main code base may have advanced. To get your branch back in sync with `zcash/zcash` follow the steps explained earlier. If you make review changes and follow the normal procedure to push these changes, there will be a separate commit that would be nice to avoid so that the history is cleaner. To avoid this second commit (that's a tilde character after `HEAD` with no space):
```
$ git reset HEAD~
```
Your change will be "popped" back out into modified files that no longer appear to be committed. Make your (further) changes. Then:
```
$ git commit -m 'Disable libsnark debug logging in Boost tests'
$ git push -f origin
```
Most people use the same commit message, because it usually takes too many characters to describe what exactly this review comment change is (besides, that information is available in the PR). The `reset` and `push -f` (for "force") magic cause your previous commit (that others reviewed) to be _replaced_ by this new commit (which will also include the changes for the previous commit), so both sets of changes (pre- and post-review) will be included in the same commit.

Then add a comment to the PR to the effect, "made suggested changes, force-pushed" (which will let people understand why there's not a separate commit for the review changes).

Sometimes enough time has passed while the review was in progress that there will be merge conflicts; in this case you can't use force-push.

This procedure can be repeated any number of times.

Usually you don't need to be concerned about your change getting committed to `zcash/zcash: master`; one of the reviewers will make that happen (see the [main Zcash development article](https://github.com/zcash/zcash/wiki/Zcash-development)).

## Reviewing pull requests (other people's changes)

Suppose you want to review and test a PR for Alice, which she has in her branch `1234-fix-bug`. You can look at the diffs on github, but to build and test:

```
$ git remote add alice git@github.com:alice/zcash.git
$ git remote set-url --push alice DISABLED
$ git fetch alice
$ git checkout alice/1234-fix-bug
```
(The `alice/` qualifier is only needed if you have fetched another repository that has a branch with the same name.)
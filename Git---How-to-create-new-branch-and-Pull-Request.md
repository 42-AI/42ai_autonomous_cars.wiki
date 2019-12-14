# GIT : Getting Started


## New branch

To create a new branch:

* Base your branch on the development branch: `git checkout dev` (if your not already on **dev**)
* Be sure your dev branch is up to date with the remote : `git pull`
* Then create a new branch _yi/feature/learn_-_git :_ `git checkout -b yi/feature/learn-git`
* Branch name rule: _your-initial/type/name-of-the-branch_ (branch type: feature | fix | refactoring)


## Your work

* Do your work on that branch
* Your branch should be related to a trello card and your work also.
* Do not do multiple card on a same branch (Split the card in two instead)

Commit your work often (at least every day, several time a day is better)
* `git add .`
* `git commit -m "wip: what I did since last commit"`

Push your work on the repository at least every day:
* `git push -u origin yi/feature/learn-git` (for the 1st push of your new branch)
* `git push yi/feature/learn-git` (if not the 1st push of this branch)


## Submit your work

The recommanded way of working :
1. Check where your branch is compare to the dev branch: `git rev-list --left-right --count dev...branch_name`
You will get the following output:
`13 2`
This output means: "Compared to **dev**, **your-branch** is 2 commits ahead and 13 commit behind". In other word, the **dev** branch has been changed by 13 commits since you created (or rebased) your branch.
If your branch is 0 commit behind **dev** (output would be like `0 2`) then you can directly create the Pull Request (go to step xx). Otherwise, you can't auto merge into **dev**. You have to first rebase your branch on **dev** and then create a pull request.

2. Squash your commits into one with interactive rebase: `git rebase -i HEAD~${number_of_commits_on_your_branch}`. It will make the rebase on the dev branch easier. The _number_of_commit_on_your_branch_ is provided in the output at previous step (2 in this exemple)._
You will have something like this:

![Rebase interactive initial state](https://s3.amazonaws.com/dev.beautifulatlas.com/uploads/142d57d6-aa79-4003-bb2a-3c34bca4eb0e/be57d982-0251-4f75-bbd0-e66778743964/image.png)
Pick the last commit and replace **pick **by **squash **or **s **on all other commit

![Rebase interactive after changing pick to s (for squash)](https://s3.amazonaws.com/dev.beautifulatlas.com/uploads/142d57d6-aa79-4003-bb2a-3c34bca4eb0e/241839b3-b38f-40f6-9aae-f2e9fe66fda0/image.png)

3. Then `git push -f` to rewrite your remote commit history. It's ok to push force since it's your branch: no one else is working on this branch. There is no alternative to push force, if try normal `git push`, you will have an error saying that the tip of your branch is behind. Which is normal since you squashed your commit into one.
4. Fetch the commits done on **dev** that are ahead of your branch: `git fetch --all`
5. Then rebase your branch on the tip of **dev** branch: `git rebase origin/dev`
6. Resolves your conflicts if you have : . This is where it can be tricky. If you don't know how to solve git conflicts, RTFM.
7. Once all conflict are solved :`git add . && git rebase --continue` (Do not `git commit` after add, never git commit in the middle of rebase!)
8. When all is done you do a last `git push -f`
9. You can run again a the `git rev-list ...` command from step 1. to check all is good. You should the following output : `0 1`

Some additional remarks:
* Why did we use the interactive rebase at step 2. ? If you don't, you will have to resolve the conflict for every commits of your branch. Trust me, when you have lot of commits, you don't want to do that.
* NEVER PUSH FORCE ON ANY BRANCH THAT IS NOT 100% YOURS !

## Pull Request

Now that your branch is rebased and ahead of **dev** you can create the Pull Request.
Please refer to github documentation for how to create a Pull Request.

When you create the PR, be sure that the target branch is **dev** and not master.

### That's all folks

➜  tuto_git vim getting_started.md
➜  tuto_git cat getting_started.md
# GIT : Getting Started


## New branch

To create a new branch:

* Base your branch on the development branch: `git checkout dev` (if your not already on **dev**)
* Be sure your dev branch is up to date with the remote : `git pull`
* Then create a new branch _yi/feature/learn_-_git :_ `git checkout -b yi/feature/learn-git`
* Branch name rule: _your-initial/type/name-of-the-branch_ (branch type: feature | fix | refactoring)


## Your work

* Do your work on that branch
* Your branch should be related to a trello card and your work also.
* Do not do multiple card on a same branch (split the card in two instead)

Commit your work often (at least every day, several time a day is better)
* `git add .`
* `git commit -m "wip: what I did since last commit"`

Push your work on the repository at least every day:
* `git push -u origin yi/feature/learn-git` (for the 1st push of your new branch)
* `git push yi/feature/learn-git` (if not the 1st push of this branch)


## Submit your work

The recommanded way of working :
0. Push your work to the repository: `git add .` then `git commit -m "your_message_here"` then `git push`
1. Check where your branch is compare to the dev branch: `git rev-list --left-right --count dev...branch_name`
You will get the following output:
`13 2`
This output means: "Compared to **dev**, **your-branch** is 2 commits ahead and 13 commit behind". In other word, the **dev** branch has been changed by 13 commits since you created (or rebased) your branch.
If your branch is 0 commit behind **dev** (output would be like `0 2`) then you can directly create the Pull Request (go to the next chapter). Otherwise, you can't auto merge into **dev**. You have to first rebase your branch on **dev** and then create a pull request.

2. Squash your commits into one with interactive rebase: `git rebase -i HEAD~${number_of_commits_on_your_branch}`. It will make the rebase on the dev branch easier. The _number_of_commit_on_your_branch_ is provided in the output at previous step (2 in this exemple)._
You will have something like this:

![Rebase interactive initial state](https://s3.amazonaws.com/dev.beautifulatlas.com/uploads/142d57d6-aa79-4003-bb2a-3c34bca4eb0e/be57d982-0251-4f75-bbd0-e66778743964/image.png)
Pick the last commit and replace **pick **by **squash **or **s **on all other commit

![Rebase interactive after changing pick to s (for squash)](https://s3.amazonaws.com/dev.beautifulatlas.com/uploads/142d57d6-aa79-4003-bb2a-3c34bca4eb0e/241839b3-b38f-40f6-9aae-f2e9fe66fda0/image.png)

3. Then `git push -f` to rewrite your remote commit history. It's ok to push force since it's your branch: no one else is working on this branch. There is no alternative to push force, if try normal `git push`, you will have an error saying that the tip of your branch is behind. Which is normal since you squashed your commit into one.
4. Fetch the commits done on **dev** that are ahead of your branch: `git fetch --all`
5. Then rebase your branch on the tip of **dev** branch: `git rebase origin/dev`
6. Resolves your conflicts if you have : . This is where it can be tricky. If you don't know how to solve git conflicts, RTFM.
7. Once all conflict are solved :`git add . && git rebase --continue` (Do not `git commit` after add, never git commit in the middle of rebase!)
8. When all is done you do a last `git push -f`
9. You can run again a the `git rev-list ...` command from step 1. to check all is good. You should the following output : `0 1`

Some additional remarks:
* Why did we use the interactive rebase at step 2. ? If you don't, you will have to resolve the conflict for every commits of your branch. Trust me, when you have lot of commits, you don't want to do that.
* NEVER PUSH FORCE ON ANY BRANCH THAT IS NOT 100% YOURS !

## Pull Request

Now that your branch is rebased and ahead of **dev** you can create the Pull Request.
Please refer to github documentation for how to create a Pull Request.

When you create the PR, be sure that the target branch is **dev** and not master.

### That's all folks
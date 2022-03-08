Welcome to the John NASA Asteroid Near Earth Objects wiki!

#git commands

To find .gitconfig

`git config --list --show-origin`

[This showed how to make Windows git use the branch main automatically](https://melix.github.io/blog/2020/06/updating-git.html)

Running into this error:
```
PS john-nasa-asteroid> git status --verbose
On branch main
nothing to commit, working tree clean

git pull
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (3/3), 683 bytes | 4.00 KiB/s, done.
From https://github.com/EncompassingResidential/john-nasa-asteroid
 * [new branch]      main       -> origin/main
There is no tracking information for the current branch.
Please specify which branch you want to merge with.

    git pull <remote> <branch>

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream-to=origin/<branch> main

git branch -a
* main
  remotes/origin/main
PS john-nasa-asteroid> git branch --set-upstream-to=origin/main main    
branch 'main' set up to track 'origin/main'.
PS john-nasa-asteroid> git pull
fatal: refusing to merge unrelated histories
PS john-nasa-asteroid> git status
On branch main
Your branch and 'origin/main' have diverged,
and have 2 and 1 different commits each, respectively.  
  (use "git pull" to merge the remote branch into yours)

nothing to commit, working tree clean
PS john-nasa-asteroid> git pull
fatal: refusing to merge unrelated histories
PS john-nasa-asteroid> git merge
fatal: refusing to merge unrelated histories

```
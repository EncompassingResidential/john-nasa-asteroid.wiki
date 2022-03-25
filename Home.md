Welcome to the John NASA Asteroid Near Earth Objects wiki!

[You can find my CV Resume here at Linked In www](https://www.linkedin.com/in/johntritz/)

[click here for my personal Life Coach website](https://www.soberjourneycopilot.com/)

# React code to remember

```
Spinner code
    - www options
    : CSS display:'none' https://til.hashrocket.com/posts/9d7e8e1a65-invisible-components-in-react-native
    : this.setState {isActive: true} https://reactgo.com/react-show-hide-elements/
```

# React and Bootstrap learnings

I tried to just install Bootstrap
`npm install bootstrap`

but then `import { Card } from 'react-bootstrap'` didn't work.

I tried `import { Card } from 'bootstrap'` but that didn't work either.

used `npm install react-bootstrap` which installed fine then `import { Card } from 'react-bootstrap'` worked!


# git commands

To show how to temproarily go back to a previous commit's code base see at bottom of this wiki for detailed command list and summary of how to use `git switch` ....

To find .gitconfig

`git config --list --show-origin`

[This showed how to make Windows git use the branch main automatically](https://melix.github.io/blog/2020/06/updating-git.html)

Running into this error when pulling from Github :

```
PS john-nasa-asteroid> git status --verbose
On branch main
nothing to commit, working tree clean

PS john-nasa-asteroid> git pull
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

manually DeleteD my john-nasa-asteroid\.git directory

STARTED over
PS john-nasa-asteroid> git init

Then 
PS john-nasa-asteroid> git remote add origin "https://github.com/EncompassingResidential/john-nasa-asteroid.git"

PS john-nasa-asteroid> git status
On branch main

No commits yet

Untracked files:
        .gitignore
        README.md
        package-lock.json
        package.json
        public/

nothing added to commit but untracked files present (use "git add" to track)

PS john-nasa-asteroid> git status remote
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)

PS john-nasa-asteroid> git pull
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
Unpacking objects: 100% (3/3), 683 bytes | 0 bytes/s, done.0Unpacking objects: 100% (3/3), 580 bytes | 0 bytes/s

 * [new branch]      main       -> origin/main
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>
If you wish to set tracking information for this branch you can do so with:
    git branch --set-upstream-to=origin/<branch> main

fatal: 'main' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.

PS john-nasa-asteroid> git pull origin main
From https://github.com/EncompassingResidential/john-nasa-asteroid
 * branch            main       -> FETCH_HEAD
error: The following untracked working tree files would be overwritten by merge:
        README.md
Please move or remove them before you merge.


I manually moved the README.md up a directory. git couldn't because that was "outside" the repository


PS john-nasa-asteroid> git pull origin main
From https://github.com/EncompassingResidential/john-nasa-asteroid
 * branch            main       -> FETCH_HEAD
On branch main
Untracked files:
        .gitignore
        package-lock.json
        package.json
        public/
        src/

nothing added to commit but untracked files present (use "git add" to track)

PS john-nasa-asteroid> git push
fatal: The current branch main has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin main

PS john-nasa-asteroid> git push --set-upstream origin main
Everything up-to-date
branch 'main' set up to track 'origin/main'.

PS john-nasa-asteroid> git add --all

PS john-nasa-asteroid> git commit -m "I think I have local git and remote Github origin connected."

PS john-nasa-asteroid> git push

PS john-nasa-asteroid> git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

```

## How to use git switch to temporarily go back to previous code version / code base

```
See below for git commands to temporarily go to previous commit location.

Summary:

git status

git checkout 96699ec....

[In VSC all the files are now at the 96699ec commit.  
   I think npm React automatically recompiled and ran.
   IF that didn't work was going to stop and start the npm command.]

[If made any changes either stash to save or branch to make a new branch of code which starts at 96699ec code base.]
git stash
OR
git branch [name of new branch]

[ This works, but it's technically back at where your main or master branch are so...]
git checkout c1d0a08....

git status

[ This is what is needed to "get back" to where you were before the original checkout ]
git checkout main  [or master if that is your central branch]


Detailed commands and results:

PS john-nasa-asteroid> git log -15  
commit c1d0a08a37f93c668acfec13b9cfc2f62aa01e5c (HEAD -> main, origin/main)
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 19:46:44 2022 -0400

    YES, Submitting App - README.md update, Added Asteroid Web Browser icon or Tab icon.

commit 9f195a17abde75a07b671b813ad54c5382be9b86
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 14:39:36 2022 -0400

    YES, Submitting App - 2 README.md formatting is correct.

commit c894121430691d4d25fc91d408e4f95b0815b9dc
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 14:37:16 2022 -0400

    YES, Submitting App - I think README.md formatting is correct.

commit 87c45d947196fc5dcc94de0deb902b2efd7dfc11
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 14:33:10 2022 -0400

    YES, Submitting App - 4 testing README.md formatting.

commit 356192dc1beffe11dc7b348bf1981accb8b9dbef
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 14:31:15 2022 -0400

    YES, Submitting App - 3 updating README.md formatting.

commit 9268dc25809fa5ae6fbac30de48b3ecd7f00b451
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 14:29:53 2022 -0400

commit aa8068b2c6d6beacead2a3bb30f8170c01e15f3a
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 14:28:23 2022 -0400


commit e7e243b9b9283e7b54f08f1e923529a77e814292
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 13:54:12 2022 -0400
    YES, Submitting App for review to SDMM teachers.  Took out debug statements and updated the README.md file.

commit dab21b6a5284b655dc3385091c3dfe80b3b2c486
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 13:49:17 2022 -0400

    YES, Submitting App for review to SDMM teachers.  Took out debug statements and updated the README.md file.

commit f1c78581797e2ec7762451d40b830f5462766132
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 12:54:44 2022 -0400

    Moved Pagination buttons.  Added Total # of rows and the date the data starts on.

commit 96699ec08e23defd50db0155435f3bda0ce53173
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 11:12:25 2022 -0400

commit 76a1fdf19f1d96f3d42b1aa383824c0f0cec6880
Author: encompassingresidential <encompassing.residential@gmail.com>


PS john-nasa-asteroid> git checkout 96699ec08e23defd50db0155435f3bda0ce53173
Note: switching to '96699ec08e23defd50db0155435f3bda0ce53173'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

HEAD is now at 96699ec Tried to add 3 image logic to Sorting Button in each column.  Lags behind or different way trying to use Hook call couldn't get that to work.    


PS john-nasa-asteroid> git status
HEAD detached at 96699ec
nothing to commit, working tree clean

[Now log history shows ONLY previous to where HEAD is now which is the previous to "main" "current"]

PS john-nasa-asteroid> git log -15
commit 96699ec08e23defd50db0155435f3bda0ce53173 (HEAD)
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 11:12:25 2022 -0400

    Tried to add 3 image logic to Sorting Button in each column.  Lags behind or different way trying to use Hook call couldn't get that to work.

commit 76a1fdf19f1d96f3d42b1aa383824c0f0cec6880
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 09:49:42 2022 -0400

    Added key to each table row so React would be happy. Fixed subtle issue with Pagination Forward and Backward.  Tried in vain to move elements around with Bootstrap.


PS john-nasa-asteroid> get-date

Thursday, March 24, 2022 9:12:06 AM


PS john-nasa-asteroid> git status
HEAD detached at 96699ec
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   src/components/NASANeoMainContent.js

no changes added to commit (use "git add" and/or "git commit -a")


PS john-nasa-asteroid> git checkout c1d0a08a37f93c668acfec13b9cfc2f62aa01e5c
error: Your local changes to the following files would be overwritten by checkout:
        src/components/NASANeoMainContent.js
Please commit your changes or stash them before you switch branches.
Aborting


PS john-nasa-asteroid> git stash
Saved working directory and index state WIP on (no branch): 96699ec Tried to add 3 image logic to Sorting Button in each column.  Lags behind or different way trying to 

PS john-nasa-asteroid> git checkout c1d0a08a37f93c668acfec13b9cfc2f62aa01e5c
Previous HEAD position was 96699ec Tried to add 3 image logic to Sorting Button in each column.  Lags behind or different way trying to use Hook call couldn't get that 
HEAD is now at c1d0a08 YES, Submitting App - README.md update, Added Asteroid Web Browser icon or Tab icon.


PS john-nasa-asteroid> git status
HEAD detached at c1d0a08
nothing to commit, working tree clean


PS john-nasa-asteroid> git status -v
HEAD detached at c1d0a08
nothing to commit, working tree clean
PS john-nasa-asteroid> git log
commit c1d0a08a37f93c668acfec13b9cfc2f62aa01e5c (HEAD, origin/main, main)
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 19:46:44 2022 -0400

    YES, Submitting App - README.md update, Added Asteroid Web Browser icon or Tab icon.


PS john-nasa-asteroid> git branch -v
* (HEAD detached at c1d0a08) c1d0a08 YES, Submitting App - README.md update, Added Asteroid Web Browser icon or Tab icon.
  main                       c1d0a08 YES, Submitting App - README.md update, Added Asteroid Web Browser icon or Tab icon.


PS john-nasa-asteroid> git branch -a
* (HEAD detached at c1d0a08)
  main
  remotes/heroku/main
  remotes/origin/main


PS john-nasa-asteroid> git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
PS john-nasa-asteroid> git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean


PS john-nasa-asteroid> git log
commit c1d0a08a37f93c668acfec13b9cfc2f62aa01e5c (HEAD -> main, origin/main)
Author: encompassingresidential <encompassing.residential@gmail.com>
Date:   Wed Mar 23 19:46:44 2022 -0400

    YES, Submitting App - README.md update, Added Asteroid Web Browser icon or Tab icon.


[ Had to use `git checkout main` to return back to location I was at in local repository git. ]

```
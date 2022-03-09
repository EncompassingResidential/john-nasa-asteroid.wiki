Welcome to the John NASA Asteroid Near Earth Objects wiki!

[You can find my CV Resume here at Linked In www](https://www.linkedin.com/in/johntritz/)

[click here for my personal Life Coach website](https://www.soberjourneycopilot.com/)

# React and Bootstrap learnings

I tried to just install Bootstrap
`npm install bootstrap`

but then `import { Card } from 'react-bootstrap'` didn't work.

I tried `import { Card } from 'bootstrap'` but that didn't work either.

used `npm install react-bootstrap` which installed fine then `import { Card } from 'react-bootstrap'` worked!


# git commands

To find .gitconfig

`git config --list --show-origin`

[This showed how to make Windows git use the branch main automatically](https://melix.github.io/blog/2020/06/updating-git.html)

Running into this error:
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
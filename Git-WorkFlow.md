Git workflow

1. Fetch and merge changes from the remote
1. Create a branch to work on a new project feature
1. Develop the feature on your branch and commit your work
1. Fetch and merge from the remote again (in case new commits were made while you were working)
1. Push your branch up to the remote for review

following commands

* 'git clone' : Creates a local copy of a remote.
* 'git remote -v' : Lists a Git project’s remotes.
* 'git fetch' : Fetches work from the remote into the local copy.
* 'git merge origin/main' : Merges origin/master into your local branch.
* 'git push origin <branch_name>' : Pushes a local branch to the origin remote.
* 'git log --oneline --graph --decorate --all' : nice view of commit history

As a golden rule, it’s important to only use 'git rebase' on a local branch that we’re working on individually.

1. `git rebase`
1. solve conflicts
1. `git rebase --continue` once you are satisfied with your changes

A .gitignore file lets Git know which files, folders, and patterns to ignore, and not track them.

1. create a '.gitignore' file in the root folders
1. add comments '# my comment'
1. file names 'thumbs.db'
1. folder names 'node_modules/' to exclude all entire files in it ... for more see [patterns](https://git-scm.com/docs/gitignore#_pattern_format)

Update local feature branch from remote main

1. `git stash` hide the generated changes in the branch
1. `git checkout main`
1. `git fetch`
1. `git merge origin/main`
1. `git checkout <local_feature_branch>`
1. `git merge main`
1. `git stash pop`

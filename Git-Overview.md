# Git Overview

## Tips

Should generally branch from master.  Always pull master before creating a new branch.

Can handle merge conflicts by merging master into your branch before merging branch into master.

## Quick Command Reference
git clone "url" - Clone the repository linked.

git branch - List all branches.

git status - List current status of changes in selected branch.

git fetch "remote" - Get current state of remote repository.

git pull - Update local repository with current state of remote repository.

git checkout - Switch branches.

git checkout -b "branch name" - Create new branch and switch to it.

git add - Add changes to stage.

git commit -m "commit message" - Commit currently staged changes with message.

git push - Push current branch's commits to remote repository.

git merge "repository" - Merges repository into working directory.
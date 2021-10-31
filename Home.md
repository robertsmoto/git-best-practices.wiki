# My Git Best Practices
I normally develop projects on my own. These practices work for me, but may not be appropriate for working on development teams and sharing repos.

# Clone
Cloning a repo is pretty straight forward. Here are the steps for cloning a repo you intend to access via ssh:
1. create the repo at github.com
2. copy the code such as git@github.com:robertsmoto/git-best-practices.git
3. navigate to ~/dev which is my development dir
4. at the terminal use ```git clone git@git...s.git <directory>```

Note: <directory> does not need to exist. The clone command will mkdir and clone into it.

## Cloning Wiki
It is possible to clone a wiki.
1. grab the wiki code: https://github.com/robertsmoto/git-best-practices.wiki.git
2. modify it to for ssh git@github.com:robertsmoto/git-best-practices.wiki.git
3. clone with the modified string as above

# Branch
Github uses the default ```main``` branch now instead of ```master```.
1. use ```git checkout <branch>``` to move to another branch
2. use ```git branch <name>``` to create a new branch
3. to track a branch upstream use ```git push -u origin <branch>```
4. use the following tree structure

* -- main
* ---- dev
* ------ wip-feature01
* ------ wip-feature02
* ------ debug-images
* ------ debug-somefunction

## Cleaning a main branch with too much commit history
ref: https://stackoverflow.com/questions/13716658/how-to-delete-all-commit-history-in-github
1. Checkout ```git checkout --orphan latest_branch```
1. Add all the files ```git add -A```
1. Commit the changes ```git commit -am "commit message"```
1. Delete the branch ```git branch -D main```
1. Rename the current branch to main ```git branch -m main```
1. Finally, force update your repository ```git push -f origin main```

4. to track a branch upstream use ```git push -u origin <branch>```


# Merge
Here is how I keep a clean commit history:
1. use ```git checkout <branch>``` to do work on a feature branch
2. save and commit this branch as much as you like
3. when it it tested, change to the dev branch ```git checkout dev```
4. merge the feature branch using ```git merge <feature branch> --squash```
5. you will need to commit and push the dev branch most likely to a staging server
6. after developing a feature, and merge --squash into dev, the feature branch can be safely deleted

Note same proceedure for the main branch:
1. use ```git checkout main```
2. ```git merge dev --squash```
3. commit and push the main branch to the production server

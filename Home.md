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
1. use ```git branch``` to 

# Merge
here is how to merge

Git is a distributed version control system (DVCS) that makes it much easier for large numbers to work on the same codebase efficiently than a lot of the centralized versions that used to be used instead.

The original creator of Git is Linus Torvalds, who if you aren't familiar with him is also the name behind the Linux kernel that has become so popular today. Below is a quote that captures a little bit of his personality.

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/linus-git.jpg" width="500" />

In order to install the Git client on your machine, please follow the official instructions [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git). Note that if you are one Windows, you'll need to install the Git client as a separate program in order to be able to run all the commands used later. GitHub does provide a graphical interface as well which you're free to use, though we won't assume you'll be using it and encourage you to pick up some command line basics.

Although you should also go through the [official tutorials](https://git-scm.com/doc) on the Git website (they even provide a free ebook named "Pro Git"), below are some of the most used commands that you can use to get started. If you need to know something more about Git you can either consult the man page or look it up online.

```bash

# Create a local version of a remote repository given by the
# project url (in this case the one for the workshop).
# By default a remote repository by the name of origin is
# created with the given url.
git clone https://github.com/tgdiriba/nurc-workshop

# Get a succinct view of the different changes that have
# been made since the last commit.
git status

# View all of the branches both locally and remotely
# (removing the -a queries only the local branches).
git branch -a

# Checks out the branch B. If B doesn't exist yet you can
# use -b to create it as well.
git checkout [-b] B

# View all of the remote repositories, their names, and
# their push/pull settings (removing -v only lists the
# names of the remote repositories).
git remote -v

# Adds all of the changes that you've made to the current local
# branch in the current folder (given by .) to the local branch to the
# "stage" (which is used to determine what changes to actually commit).
git add . -A

# Commits all the changes that have been added to stage for the
# current branch.
git commit -am "Possibly short or long but useful commit message"

# Pulls in the changes from the same branch in remote repository, origin
# into the local master branch.
git pull origin master

# Pushes the committed changes in the local master branch to the remote
# master branch in origin.
git push origin master

# Merges the local branch B into the currently checked-out local branch.
git merge B

# View the git man page which enumerates the meaning of all the command
# line flags.
man git

```
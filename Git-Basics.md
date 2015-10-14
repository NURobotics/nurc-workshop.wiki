Git is a distributed version control system (DVCS) that makes it much easier for large numbers to work on the same codebase efficiently than a lot of the centralized versions that used to be used instead.

The original creator of Git is Linus Torvalds, who if you aren't familiar with him is also the name behind the Linux kernel that has become so popular today. Below is a quote that captures a little bit of his personality.

<img src="https://github.com/tgdiriba/nurc-workshop/blob/master/res/linus-git.jpg" width="500" />

In order to install the Git client on your machine, please follow the official instructions [here](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git).

Although you should also go through the [official tutorials](https://git-scm.com/doc) on the Git website (they even provide a free ebook named "Pro Git"), below are some useful commands that you can use to get started and as a cheat sheet.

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

# View all of the remote repositories, their names, and
# their push/pull settings (removing -v only lists the
# names of the remote repositories).
git remote -v

```
Git is often enough unintuitive but in general super logically structured.
Git mostly uses two analogies for its naming scheme, the tree- and the river-analogy.
Git is basically usable with a few commands when you work of your own. But becomes far more complex collaborating with others!
An important issue is to keep your git repository up-to-date since problems are easier to fix when not too much has happened yet.

I write this text while assuming the reader has understood the basic principles of git but has not understood how to work with github properly. I describe not the perfect way to do things but the way I prefer to keep track of the workflow. Which is to reduce misunderstandings and keep a clean repository.

First of all lets get into how your local machine is related to GitHub. There are basically 2 distinct entities: your local machine which has a set of files and the remote GitHub server which has a set of files. Usually they do not communicate by themselves but by commands you put in your terminal (part of which are learned in basically every git tutorial.
All work is based on the EOS main-repository eos/eos. The first thing you did was to create a fork on GitHub. A fork is basically a cloned repository just on only the github-servers located somewhere. GitHub keeps track between the fork and original repository such that you can easily see that.
The next step is to clone that fork to your local machine via, for example:
git clone dummy https://github.com/dummy/eos.git
or better via ssh:
git clone dummy git@github.com:SKuerten/eos.git
but this can also be changed later.
checking your remote repositories now on your local machine via:
git remote -v
shows you only one repository "origin"
Now we add again the eos-main repository via ssh
git remote add upstream git@github.com:eos/eos.git

Now it gets to where a lot of people stumble about. We have both our repositories which are usually structured in the tree analogy (There is a git-tree with branches). With the remote branches we added now origin and upstream. Origin is usually the default name for our own remote repository. In a collaboration where a lot of people add new information to a repository like in EOS we call the EOS main-repository upstream because in the river-analogy the information from others flows down to our repository such that it is upstream in reference to our repository.
Still it does not flow by itself. If we start a working day - or also in between, after commiting our own work locally - we can get new information from the upstream repository by using
git fetch upstream
this only loads the information to our local machine but then we need to pull this up into our own branches from the upstream branch to our local branch for one master branch to another for example:
git pull upstream master:master
now our masterbranch is equal to the upstream repositories master branch.
To update our origin's master branch we now need to push this information with
git push origin master
where one can choose a branch to push to. This should mostly work smoothly. The output message then shows "Fast-Forward".
If you know you have changed something (which on the master branch you should not to but only on feature branches) you can use
git push --force origin master
which overwrites everything in your origins master branch with the branch you currently have checked out.

After updating your local master branch you can rebase your feature branch (as long as nobody else has worked on the same files as you) by using
git checkout featurebranch
git rebase master
to keep your remote featurebranch in origin up to date with your local feature branch you need to do
git push origin featurebranch
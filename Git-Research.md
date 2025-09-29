# History of Git

Since we talked a lot about Wikipedia in our first class and it is also a software management system, I wanted to start my research by checking Wikipedia first. Under the "[Git](https://en.wikipedia.org/wiki/Git)" title on Wikipedia, it is described as the de facto standard version control system, used by most developers.

It was originally created by Linus Torvalds for the development of the Linux kernel. Git had these implementation choices: lightweight branching, a fully distributed model, compatibility with existing systems, fast handling of large projects. I read that Torvalds began developing Git after the license for BitKeeper was revoked for Linux. To understand the background, I looked [BitKeeper](https://en.wikipedia.org/wiki/BitKeeper) up and found an [email](https://lkml.org/lkml/1998/9/30/122) that explained how Larry McVoy (the founder of BitKeeper) proposed it in 1998 as a solution to Linux kernel "growing pains". He suggests a distributed source management system where patches could be passed along by maintainers before reaching Linus. I wondered if this was the first version management tool ever and started looking around. I've found out that there were many predecessors. However, tools such as RCS and CVS (which was built on top of RCS) relied on a central repository. In contrast, BitKeeper allowed each developer to maintain their own complete copy of the repository (and the history). It was the first widely used distributed version control system.

# Difference Between Git and Other Version Management Systems

I went to the official Git website. While looking around, I read a few chapters of the [Pro Git book](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F). That’s where I learned that Git works differently from older systems like CVS. Traditional tools save changes as file by file differences. However, Git saves snapshots of the project at each commit. If files don’t change, Git just links back to the previous identical file. Another huge difference is that Git operates locally. Full history is stored on your computer. Committing or viewing history are almost instant.

# Guides and Tutorials

I started by watching "[How Git Works](https://www.youtube.com/watch?v=e9lnsKot_SQ)" and "[Git MERGE vs REBASE](https://www.youtube.com/watch?v=0chZFIZLR_0)". The first video explains Git by breaking it down into four places. Working directory is where you edit your files, the staging area is like a checkpoint before committing, the local repository is a record of commited snapshots and the remote repo is for sharing.

The workflow moves code between these zones: you **clone** a repository, edit files in your working directory, **add** changes to the staging area, **commit** them to the local repo and push them to the remote. To bring in updates from you teammates, you **pull**, which combines **fetching** and **merging**.

The second video compares three ways of integrating changes.

Using **merge** ties the two histories together with a merge commit. **Rebase** shifts your feature commits so they sit directly on top of main, creating a clean history. **Squash** takes all the feature commits and combines them into one.

Git commands I've reviewed so far:

* git clone – copy a repository locally with full history

* git add – stage changes (move files into the staging area)

* git commit – save staged changes into the local repository

* git push – upload commits to the remote repository

* git pull – fetch and merge updates from the remote into your local repo

* git fetch – download changes from remote without merging

* git merge – combine changes from one branch into another

* git checkout – switch between branches

* git branch – create or list branches

* git merge – bring another branch’s changes into the current one 

* git rebase – reapply commits from one branch onto another

After these I watched [Git For Ages 4 And Up](https://www.youtube.com/watch?v=1ffBJ4sVUb4&t=1941s). In the video Michael Schwern uses children’s toys to represent the components of a Git repository. It was mostly stuff that I already knew but I still learned some pretty cool things. I previously did not know that Git IDs were generated as a checksum of the content, ID, date, log, and previous commit.  The section on rebasing was short but it actually helped me understand the concept much better. Interactive rebase doesn’t actually go back and change old commits. It takes the changes and applies them on top of a new base, this became especially clear in the squash example in the very end of the video. I also realized that **squashing** isn’t its own Git command, it’s an option during interactive rebasing. Until now, I have never used this functionality.




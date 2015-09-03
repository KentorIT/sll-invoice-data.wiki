## Introduction
The following model (Git branching & merging) is practiced: [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)

In short there are two branches that exists forever:

* **master** (the main branch)
* **develop** (the development branch)
Developer checks out develop branch and only the most stable versions are merged into master.

## Production bug
At this stage develop branch might be unstable then

* A hotfix branch is created from master branch
* Bug is fixed
* Exported to develop and master branch
* Branch is deleted on successful merge!

***

## For release
Please look at the [Release](Release) page
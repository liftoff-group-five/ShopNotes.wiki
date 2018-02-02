# Git branching and merging management system

### Modeling our version control through git branches throughout the development process

We will be adapting the branching model from [this article](http://nvie.com/posts/a-successful-git-branching-model/) to map out our version control process for all stages of development and deployment.  Learn more in detail by visiting its source article.

For our purposes however, we may not be following this model exactly, but we will be incorporating a development branch to push individual and feature branches to, and then each week in class during our sprint planning meetings, we will branch off a release candidate version after consolidating all finished features from our development branch.  After integrating and debugging our release candidate branch, we will finally merge it back into our master branch and increment our version by one.

![Git Branching Model](http://nvie.com/img/git-model@2x.png)
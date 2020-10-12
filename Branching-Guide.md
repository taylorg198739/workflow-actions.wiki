In this repo, We use the [Driessen Model](https://nvie.com/posts/a-successful-git-branching-model/) . Please read through his article outlining the branching strategy.

There are two main branches
* `master`
* `develop`

Then there are `feature branch`s which branch only from the `develop` branch. 

Rules
1. The `master` branch reflects what is on the production environment.
1. There is never direct modification of the `master` nor `develop` branches. These branches are updated only through pull requests.
1. A `feature branch` must branch from the `develop` branch
1. A `feature branch` in merged into `develop` by a pull request -> deployed to development environment
1. The `develop` in merged into `master` by a pull request -> deployed to production environment


To create a `feature branch`
```
$ git checkout develop
$ git pull
$ git checkout -b <issue number>/<keywords description>
$ git push --set-upstream origin <issue number>/<keywords description> # git will provide this command for you if you push the code without setting the upstream
```

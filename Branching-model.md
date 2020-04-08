The development of the GAPT software uses a Gitflow style workflow almost identical to the one described in the article [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/). This page summarizes the workflow and describes variations of the branching model that are proper to GAPT. 

The Gitflow workflow uses two _main branches_ `master` and `develop`, both of which have an infinite lifetime, and _supporting branches_ with a limited lifetime for features, releases, and hotfixes. Below we outline the purpose of the different types of branches.

### The `master` branch

The state of `master` on `origin` always reflects a production-ready state so that in principle a release could automatically be created whenever a commit arrives on `origin/master`. In particular we commit to `master` only when we merge a release branch into `master` or when integrating a new hotfix into `master`.

### The `develop` branch

The second of the two main branches is used for the development of the next release. The state of the `develop` branch on `origin` thus represents the changes that will be part of the next release. The head of the development branch is used to build the nightly development builds. Minor changes such as refactoring, cleaning up, etc. can be made directly on `develop`. Major features, however, are developed in separate feature branches.

### The supporting branches

Supporting branches are used for the development of features, the preparation of releases and hotfixes. These branches have a limited lifetime and do not necessarily exist in `origin`.

#### Release branches

These branches are used to prepare a new release. Release branches follow the naming scheme `release-<...>` where `<...>` is some version number that is fixed upon creation of the branch. Release branches branch off from the `develop` branch. From this point on the branch does not receive any new commits from `develop` anymore. The branch is now only used to implement bugfixes and to prepare a release (bumping version numbers, updating release notes, etc.). Once the release is ready this branch is non-fast-forward merged into `master` and `develop`. The merge commit in `master` represents the new release and is usually tagged.

#### Feature branches

Feature branches are used for the development of major features. These branches branch off from `develop` and eventually merge back into `develop`. Names for these branches can be chosen (almost) freely but must not collide with the names `develop`, `master`, names reserved for release branches and hotfix branches. In order to keep the history clean we also tend not to merge develop into feature branches that are not public yet. Instead we rebase the feature branch on `develop`, whenever `develop` contains changes that are to be used in a feature branch. Once a feature is completed the corresponding branch is merged back into `develop` using a non-fast-forward merge. The use of non-fast-forward merges allows us to keep track of the feature in the history.

#### Hotfix branches

This type of branch is similar to release branches. These branches are used for unplanned releases that contain fixes for problems that need to be fixed immediately. They usually branch off from `master` and are non-fast-forward merged into `develop` and `master`. The merge commit in `master` results as usual in a new release that is tagged. These branches are usually named `hotfix-<...>` where `<...>` is the release number for the hotfix.

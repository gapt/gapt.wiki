The following steps outline the procedure to release the version `<version>` of the GAPT software. For the sake of simplicity the steps describe how to create an official release. The procedure to create a patch release differs only slightly from these steps (see section "**Creating a patch release**" for further information).

For the sake of simplicity we assume that the remote `origin` refers to `git@github.com:gapt/gapt.git`.
Moreover the working directory `.` is assumed to be the root of the GAPT repository.
We furthermore assume that the repository is in a clean state, that is, the branches `master`, `develop`, and the release branches are up to date with `origin`, and there are no local changes or untracked files.
This state can be obtained by a fresh checkout or by the method described in the section "**Cleaning the repository**".

## Starting a new release

* Create the release branch.

  When `origin/develop` contains all the commits that are to be part of the next release, we can branch off the new release branch.
  ```
  > git checkout develop
  > git checkout -b release-<version>
  ```
   Bump the version numbers to `<version>`.
   ```
   > ./bump-version.sh release <version>
   ```
   The script is very sensitive to changes in the files that contain version numbers, so make sure the version numbers are set correctly.
   ```
   > git commit -am "bump version number to <version>"
   ```
   Now the branch can remain open for some time until the release date has arrived. During this time the release branch may only receive minor changes such as bugfixes.

* Bumping versions on develop
  ```
  > git checkout develop
  > ./bump-version.sh snapshot <next-version>
  > git commit -am "bump version number to <next-version>-SNAPSHOT"
  ```
  where `<next-version>` is the next planned version.
  Unless the release is to be finished immediately, the changes can now be published so that other developers may see the current state of the release.
  ```
  > git push origin develop release-<version>
  ```

## Finishing the release

* Make sure to checkout the release branch
  ```
  > git checkout release-<version>
  ```

* Update the release notes and commit the changes

* Set the release date
  ```
  > sed -i "s/Version <version> (unreleased)/Version <version> (released on `date +%Y-%m-%d`)/" RELEASE-NOTES.md
  > git commit -am "set release date"
  ```
* Test the release.
  ```
  > sbt format evalUserManual test
  ```
  At this point all files should be formatted, no test should fail anymore and the user manual should not change.
  Now package GAPT and check that `gapt.sh` in the resulting tarball works 
  ```
  > sbt releaseDist
  > cd ./target/
  > tar xvzf gapt-<version>.tar.gz
  > cd gapt-<version>
  > ./gapt.sh
  ```
* Merge the release branch into master
  ```
  > git checkout master
  > git merge --no-ff -m "release <version>" release-<version>
  > git tag -a -m 'gapt <version>' v<version>
  ```
* Publish the release

  This step requires the file `~/.sbt/1.0/sonatype.sbt` to contain:
  ```
  credentials += Credentials(
    "Central Repository",
    "central.sonatype.com",
    "<central user token username>",
    "<central user token password>"
  )
  ```
  Make sure you're in the repository root directory.
  Now run the following command to publish GAPT to the Maven repository. 
  ```
  > sbt publishSigned sonatypeCentralRelease
  ```
  This step can take a long time and might time out. In that case check 
  [https://central.sonatype.com/publishing/deployments](https://central.sonatype.com/publishing/deployments) whether validation/publishing is in progress or failed.
  If you encounter the error `Error creating bundle zip directory. <your-local-path-to-gapt-directory>/gapt/target/sonatype-staging/0.1.0-SNAPSHOT-bundle` this can likely be fixed by deleting the directory `<your-local-path-to-gapt-directory>/gapt/target/sonatype-staging/0.1.0-SNAPSHOT-bundle` (seems to be a bug in sbt-sonatype)

* Merge into develop

  This merge will have some conflicts because of the changes to the version numbers.
  ```
  > git checkout develop
  > git merge --no-ff release-X.Y.0
  ```
* Push to remote
  ```
  > git push origin master develop
  > git push --tags
  ```
* [Make a release on github](https://github.com/gapt/gapt/releases/new)
* Upload to website
  * upload the binary
* Update the [website](https://github.com/gapt/website)
  * Update link to binary in main page
  * Update release date
  * Update release archive
  * Update last change dates in main page and release archive
* Announce to [mailing list](https://groups.google.com/g/gapt-group)

## Creating a patch release

Creating a patch release is similar to creating a new release except that the release branch branches off from `master` (not from `develop`) and the version numbers do not need to be bumped on `develop`.

## Cleaning the repository

These commands will delete any untracked files, uncommited changes and reset the branches `b1`, ..., `bn` to their state in `origin`.
```
> git fetch origin
> git checkout -f
> git clean -d -x -f .
> git branch -f b1 origin/b1
...
> git branch -f bn origin/bn
```
for the branches that we need to be reset to the state in `origin`.

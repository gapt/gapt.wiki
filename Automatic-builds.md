We are using [Jenkins](http://jenkins-ci.org/) on http://clogic92.dmg.tuwien.ac.at for automatic builds.  We also run automated tests using Travis on all github commits and PRs.

Every new revision of the `develop` branch is built and tested automatically (using `sbt test`).  In case the build (or a test, scalariform, or the user manual) fails, a message is sent to the mailing list.

Each weekend, we run regression tests on a large amount of input data (mainly prover9 proofs of TPTP problems from the TSTP).  These take a bit over a day to complete and it is not expected that all test cases work.  You can check which tests changed their status (from passing to failing, for example) by running the `gapt/testing/jenkins_test_diff.py` script:
```
$ ./testing/jenkins_test_diff.py 140 141
Comparing jenkins build 140 and 141
...
```
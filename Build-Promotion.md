Build Promotion is the process of promoting builds through various stages - Dev, QA & Prod. The diagram below shows the ideal build promotion cycle.

![](https://docs.google.com/drawings/d/1G6j2co7dQDUVku4TY3hKpkQELQHhNAorV63MgKnp2OU/pub?w=960&amp;h=720)

## Build Stages

### Build Stage
In the "build" stage an artifact, i.e. an archive of files to be deployed, and test cases to be run is created. This stage is ideally set up such that the GIT repo for the project is polled every few minutes, and if changes are found, a build is triggered.

### Functional Testing (FT) Stage
In this stage the artifact created in the previous step is deployed to the FT environment and tests are run against the environment. If all the tests pass, the artifacts are marked as "stable" and available for downstream builds to deploy. The FT Stage is auto-triggered upon completion of the Build Stage.

### Dev Stage
The Dev stage serves as an integration testing environment for the Dev team. This stage should be set to be deployed automatically once the FT stage passes and the build is stable. Only the latest stable build should be deployed to this environment.

### QA Stage (Also called as staging, sandbox etc)
The QA stage is an area where the QA Team does manual testing of features to be delivered. If the QA team approves the release, then the same artifact is deployed to production. If the QA team rejects the release or part of it, the Build > FT > Dev > QA cycle will need to be repeated till QA approves the build. Only the latest stable build should be deployed to this environment. The QA Build is triggered manually by the QA/Release team.

### Production Stage
That's it. Showtime!
Only the latest stable build should be deployed to this environment. The Production Build is triggered manually by the QA/Release team.


## Using Jenkins for CI

To avoid expending developer effort on these activities, it is recommended to set up Jenkins CI server to automate these tasks. Separate Jobs need to be set up for each stage. 
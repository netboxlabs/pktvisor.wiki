pktvisor uses a modified Gitflow workflow.

1. There are three main branches: `master`, `develop`, and `release`
1. For in-repo development (not forks), development happens in ephemeral `feature/*` branches, for example `feature/FEATURE-NAME` or `feature/ISSUE-ID`, which should be branched from `develop`
1. For extra-repo development (forks), development can happen directly in `develop` branch of the fork
1. Upon feature completion, a PR is created against the `develop` branch; CI will integrate, test, and build packages. If CI is green and the PR is approved, the change lands into `develop` branch.
1. Pushes to `develop` branch we'll build and push packages with the `-develop` suffix on the version.
1. When a new version is ready for release, a `release` branch is created from `develop` which only exists during the release-candidate process. Once branched, `develop` may continue to receive new features for the next version.
1. Pushes to `develop` branch we'll build and push packages with the `-rc` suffix on the version.
1. Once `release` is prepared and tested
1. Once in `master`, the version you should be updated to remove version suffix, and the Build workflow is run manually to create the official artifacts. 
1. Once official artifacts are created, a new Github Release is created with these artifacts and the change log.

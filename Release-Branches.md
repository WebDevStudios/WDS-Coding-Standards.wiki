Also see [Release Procedures](https://github.com/WebDevStudios/WDS-Coding-Standards/wiki/Release-Procedures)

# Where to start

The latest release branch in the repository e.g. `release-x.x` (there should be only one) should be the right branch to start off from e.g. `git checkout release-x.x && git checkout -b my-change`. If there are more than one release branches, an old one is still around, and once a release is merged in, the branch should have been deleted and we need to clean it up.

# Why?

We use release branches to keep the codebase clean and full of approved fully-tested code. Because we all don't have time to be updating our local repo every time a new standard comes in PR to PR, groups of them will be released/merged into `master` via release branches. Each new PR will end up in the _latest_ release branch and that final release branch will be thoroughly tested as a whole in common editors (and CLI) for errors. In our daily development lives, we don't want to be having to ignore any errors we may introduce. 

This introduces a slow patient process for all new rules and forces collaboration as new rules require 5 votes (2 leads) to be included (see [CONTRIBUTING.md](https://github.com/WebDevStudios/WDS-Coding-Standards/blob/master/CONTRIBUTING.md), testing in common editors, etc to make it in. 
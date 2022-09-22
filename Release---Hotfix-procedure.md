For the release versions of Tchap-Android, we use [git-flow](https://danielkummer.github.io/git-flow-cheatsheet/index.fr_FR.html).

# Release

TODO

# Hotfix

### /!\ Be sure to always be up to date in your local git repository with develop and main branches.

1. Create and push to origin a hotfix branch `hotfix/tchap_vX.Y.Z` using git-flow.
2. Add a commit to increment the minor version number (`Z`) of Tchap-Android in `build.gradle` and `towncrier.toml`.
3. Cherry-pick the potential commits already merged in develop that you want for the hotfix.
4. Create a PR against this hotfix branch for each new bugfix related to the hotfix. Merge them once approved.
5. When the hotfix is ready, generate and commit the changelog by running `towncrier build`.
6. Create a new PR from the hotfix branch against `main`.
7. Once approved, **DO NOT MERGE THE PR**.
8. Finish the git-flow LOCALLY and DO NOT REMOVE the hotfix branch, do not push anything to origin for the moment.

### /!\ To continue, you must have the right to push on develop and main to finish the git-flow process.

9. If there is no error, add a tag `tchap_vX.Y.Z` on the merge commit against main, push the tag, the main branch and develop to origin.
10. The hotfix PR on Github should be automatically merged and the hotfix branch deleted.
11. You can now create the version on GitHub and copy past the changelog.
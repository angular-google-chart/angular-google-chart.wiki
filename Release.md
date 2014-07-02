# Release Procedure

1. Create `release` Branch from `gh-pages` Branch.
2. Increment version numbers in the following files:
    * /ng-google-chart.js
    * /bower.json
    * /package.json
    * /README.md
3. Merge `release` into `master` branch.
4. Tag commit to `master` with the version number using the release page on github.
5. Delete `release`.
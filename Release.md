# Release Procedure

1. Create `release/#.#.#` Branch from `development` Branch.
2. Increment version numbers in the following files:
    * ~~/ng-google-chart.js~~ Building files with grunt adds version from package.json to built file.
    * ~~/bower.json~~ Bower just ignores this version number and uses git tags instead.
    * /package.json
    * /README.md
3. Build release files with `grunt release`.
4. Roll *unreleased* section of CHANGELOG.md into a release and add fresh *unreleased* section.
3. Merge `release/#.#.#` into `master` branch.
4. Tag commit to `master` with the version number using the release page on github.
5. Merge `release/#.#.#` into `development`.
5. Delete `release/#.#.#`.
6. Make new version folder in _docs collections on `gh-pages`. Roll *latest* into the new version. Update version list and latest_version in _config.yml. Make any necessary changes to docs pages.
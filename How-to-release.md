Hot to make a new release:

* Checkout a new branch `release_v_X.Y.Z`
* Update files:
    * Update CHANGELOG.md
    * Update __init__.py → bl_info → version
    * Update version in build_release.py script
    * Update README, edit version and link to the download file
* Build and test the release
* Make PR, add details, merge
* Pull latest main locally
* git tag vX.Y.Z
* git push origin vX.Y.Z
* Build new zip file
* Draft a new release in GH releases:
    * Choose this new tag
    * Add details (use the generate release notes to add all PRs + authors)
    * Attach the zip file
    * Mark as "Set as the latest release"
    * Save as draft and check
* Publish release

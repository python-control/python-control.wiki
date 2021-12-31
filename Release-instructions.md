This page contains the information that you need in order to make a release of the python-control package.  The page is under construction.

## Test release candidate

We assume that the release candidate is in the master branch, with all pull requests associated with the release merged.

1. Verify that all unit tests execute properly (GitHub Actions + local)
   * Linux: check build status at https://github.com/python-control/python-control/actions: look at conda-based test with and without slycot to make sure there are no unexpected warnings
   * MacOs: check that tests pass on local machine using `pytest` for Python 3.x, with and without Slycot.
   * Verify that all checks pass for all variants
2. Verify that documentation builds properly (ReadTheDocs)
   * Check build status at https://readthedocs.org/projects/python-control/builds/
   * Inspect documentation for [latest release](http://python-control.readthedocs.io/en/latest/) to verify that it looks OK
3. Update the release description in [[release notes]] to capture major changes
   * Summarize major changes since last release
   * Last summary entry should contain links to pull requests that are part of the release, as well as list of all issues that were included in the release

## Tag release

1. Create an annotated tag in git (in master branch in GitHub repository): 
   * git tag -a x.y.z -m "python-control version x.y.z"
   * git push --tags
   * Note: don't use the GitHub release mechanism at this stage (you need an annotated tag, which requires this step)
2. Mark all pull requests contained in the release with the milestone associated with the release
3. Update [[release notes]] page:
   * Move release description from `Current release` to `Past releases`
   * Move release documentation for specified release from `Upcoming releases` to `Current release`
   * If `Upcoming releases` is empty, create a new entry titled `python-control TBD`

## Deploy release

1. **pypi**
   * Create the source distribution and upload to PyPI: 
      - git clean -xfd
      - python make_version.py
      - python setup.py sdist --formats=gztar
      - upload to PyPi using [twine](https://github.com/pypa/twine): twine upload dist/*
      - log in to PyPi.org as admin and grab the sha256 hash from the download page for later use
2. **readthedocs**: Log in to the [python-control project page](http://readthedocs.org/projects/python-control/) and go to the `Admin` tab and choose `Versions` from the sidebar.  Make sure the release version is "active" and "public" and that it builds properly (new build will trigger when release version is marked as active). One the build is complete, set the the default version (Admin -> Advanced Projects Setting) to be the version just released and remove "active" setting from older versions.
    * Currently maintaining the last version (0.x), last major release (0.x.y), and last minor releases (0.x.y.z)
3. **conda-forge**: Send a PR with the new version number and sha256 hash of the source release to https://github.com/conda-forge/control-feedstock.
    * Fork control-feedstock to your account and make changes in your fork
       - If you already have the forked code, then 'git pull upstream master'
    * Update `recipe/meta.yml`: change the version number, sha256 hash, and reset the build number to 0
    * If there have been changes to the conda build process, you may need to do more extensive edits to `meta.yaml`
    * Push changes back to your github account and generate a pull request.
    * Once checks are complete (and successful), merge pull request
4. **github**: On the project’s GitHub page, click the releases tab and then press the “Draft a new release” button to create a release from the appropriate tag.
    * Note: github will apparently do this automatically when it sees the tag get posted
    * Make sure to copy the release information to the github release page
5. Verify ability to install `slycot` and `control` via pip and conda on your local machine (just to make sure everything "took")
    * It can sometimes take a while (minutes to hours) for the `control` package to show up on conda-forge
6. **python-control-announce**: Send release announcements to python-control-announce@sourceforge.com
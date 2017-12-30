This page contains the information that you need in order to make a release of the python-control package.  The page is under construction.

## Test release candidate

We assume that the release candidate is in the master branch, with all pull requests associated with the release merged.

1. Verify that all unit tests execute properly (Travis CI)
2. Verify that documentation builds properly (BuildTheDocs)
3. Update the release description in [[release notes]] to capture major changes

## Tag release

1. Create an annotated tag in git: `git tag -a x.y.z -m "python-control version x.y.z"
2. Update [[release notes]] page:
  * Move release description from `Current release` to `Past releases`
  * Move release documentation for specified release from `Upcoming releases` to `Current release`
  * If `Upcoming releases` is empty, create a new entry titled `python-control TBD`

## Deploy release

1. pypi
2. conda
3. readthedocs

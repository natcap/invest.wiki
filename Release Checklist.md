* Create an issue for this release so you have something to commit to as you do the following tasks.
* On a fork:
    * Create a release branch of `natcap/invest` with the name `release/<version>`, branching off of `develop`.  Use the release branch for cleaning up the release.
    * Specific items to check:
        1. If necessary, update `invest_natcap/__init__.py` to indicate the required version of PyGeoprocessing.  Also update this in `requirements.txt`.
        2. Verify `HISTORY.rst` is up-to-date with the latest changes.  Compare this against the features merged into develop since the last release.
        3. Check the static API docs for correctness.
        4. Verify the requirements are correct in `README_PYTHON.rst`. (`python setup.py --long-description`)
        5. Check the user's guide version in `Makefile`.  Is it up-to-date?
    * When ready to test a build:
        * Tag the invest repository on the `release/<version>` branch when ready for a pre-release (alpha, beta, rc).
        * Trigger a build on [builds.naturalcapitalproject.org](http://builds.naturalcapitalproject.org) for the tag.
        * On Windows, do an automated runthrough:
            * Download the Windows build to test
            * Install the build along with ALL sample data.
            * At a CMD prompt:
                * `cd C:\InVEST_<version>\invest-3-x86`
                * `.\invest-autotest.bat`
                    * NOTE: This uses whatever python is on the PATH.  Must be Python >= 2.7
                    * NOTE: Use `cmd` or something comparable.  Running in powershell will cause it to hang, and I haven't had the time to debug why.
                * Ensure that there were no failures or crashes when running the test operation.
        * Have one other engineer test the release.
        * Continue work on the release branch as needed, committing against the release issue.


* When ready to do a full release:
    * Merge the release branch into master
    * Tag the master branch with the full release version.
    * Merge master into develop
    * Make a Pull Request from your fork from `(fork):develop -> (natcap/invest):develop`.  This will capture all changes from the `release`, `master`, and `develop` branches that happened on your fork.


* Post-release:
    * From a **fresh clone** of `natcap.invest`, build and upload `natcap.invest` sdist and wheels to PyPI.
        * Option 1: `python setup.py sdist bdist_wheel upload`
        * Option 2: `twine upload <file> --repository-url="https://upload.pypi.org/legacy/"`
    * Upload the InVEST Windows installer and documentation to `dataportal/invest-releases`
    * Update the installer download link on the download page of the natcap website.
    * Email `natcap-staff (natcap-staff@lists.stanford.edu)` with the news and post to forum.
    * Go over any relevant changes with the Communications Team (currently Victoria)
    * Tweet it!  And be sure to mention `@natcapproject`.
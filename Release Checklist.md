* Create an issue for this release so you have something to commit to as you do the following tasks.
* On a fork:
    * Create a release branch of `natcap/invest` with the name `release/<version>`, branching off of `develop`.  Use the release branch for cleaning up the release.
    * Specific items to check:
        1. Verify `HISTORY.rst` is up-to-date with the latest changes.  Compare this against the features merged into develop since the last release.
        2. Check the static API docs for correctness.
        3. Verify the requirements are correct in `README_PYTHON.rst`. (`python setup.py --long-description`) (requirements used to be listed statically in this readme, but now are dynamic, so this check is not so critical)
        4. Tag the latest revision of the InVEST User's Guide with the InVEST version we're working on releasing.  Make sure that the `Makefile` UG version has this correct version.
    * When ready to test a build:
        * Trigger a `win32-installer` pipeline build on BitBucket for the tag.
        * On Windows, do an automated runthrough:
            * Download the Windows build to test
            * Install the build along with ALL sample data.
            * At a CMD prompt:
                * `cd C:\InVEST_<version>\invest-3-x86`
                * `.\invest-autotest.bat`
                    * NOTE: This uses whatever python is on the PATH.  Must be Python >= 2.7 and 32-bit
                    * NOTE: Use `cmd` or something comparable.  Running in powershell will cause it to hang, and I haven't had the time to debug why.
                * Ensure that there were no failures or crashes when running the test operation.
        * On Mac, run `ci/mac_mini_build_process.sh` on the Mac mini build agent
            * unzip and launch the application inside `dist/` and test models
            * run the autotest script e.g.: `python invest-autotest.py --cwd ../data/invest-sample-data --binary ../dist/invest/invest`
        * Have one other engineer test the release.
        * Continue work on the release branch as needed, committing against the release issue.


* When ready to do a full release:
    * Merge the release branch into master
    * Tag the master branch with the full release version.
    * Merge master into develop
    * Make a Pull Request from your fork from `(fork):develop -> (natcap/invest):develop`.  This will capture all changes from the `release`, `master`, and `develop` branches that happened on your fork.


* Post-release:
    * From a **fresh clone** of `natcap.invest` (updated to the release tag), build and upload `natcap.invest` sdist and wheels to PyPI.
        * Step 0: Make sure you're on the correct version (`python setup.py --version`)
        * Step 1: Build the python distributions with either:
            * `make python_packages`
            * `python setup.py sdist bdist_wheel`
        * Step 2: Upload the wheels to PyPI-Test.`twine` (`python -m pip install twine`) is recommended for this.
            * `python -m twine upload <file> --repository-url="https://test.pypi.org/legacy/"`
            * Create virtual environment(s) locally to make sure you can pip install the packages as expected from these packages.
                * `pip install --index-url https://test.pypi.org/simple/ natcap.invest`
        * Step 2: Upload the wheels to PyPI.  
            * `python -m twine upload <file> --repository-url="https://upload.pypi.org/legacy/"`
    * ~~On jenkins, trigger a build of the new version from the `natcap/invest` repo.  This will put the InVEST binaries onto the InVEST releases page.~~
        * ~~SSH into dataportal and update `index.html` in `public_html/invest-releases` directory there to include the latest release version.  Files should have been copied into this directory as part of the jenkins build.~~
    * Confirm that an appveyor build was triggered and completed after the merge into natcap/invest. Also confirm the build artifacts are present at http://releases.naturalcapitalproject.org/?prefix=invest/
    * In the User's Guide repo, tag the revision used in the release with the release version.
        * `hg tag -r <UG repo version used in release> <release version>`
        * Push the changes back and make sure the latest revision is built correctly via pipelines.
    * Update the installer download link on the download page of the natcap website.
    * Email `natcap-staff (natcap-staff@lists.stanford.edu)` with the news and post to forum.
    * Go over any relevant changes with the Communications Team (currently Sarah) to make sure website and related comms-managed materials are up-to-date.
    * On the natcap slack channel, announce the package version update to natcap.invest on `#softwareteam`.
    * Tweet it!  And be sure to mention `@natcapproject`.
    * Close all merged branches: https://bitbucket.org/natcap/invest/branches/?status=merged
    * Scrub any new/open issues that have otherwise been resolved/merged in the release: https://bitbucket.org/natcap/invest/issues?status=new&status=open
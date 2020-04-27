
# Releases

The release processes below assume that the InVEST repository is using a few branches
to separate content by when we intend to deliver software to our users.

* `master` is for features or fixes (usually small in size) that should be released
  quickly.
* `release/*` is for features or fixes (usually larger in size, or breaking changes)
  that are staged until the release is ready.  The `*` in the example filename would
  be the minor version (such as `3.9` or `3.14`).

## Automated Bugfix Releases

InVEST uses GitHub Actions to (mostly) automatically release bugfix releases on a
schedule.  The specific configuration for this can be found at
`.github/workflows/auto-release-bugfix.yml`, but as of writing this, the workflow
automates a few steps on a weekly schedule.

### Check to see if there are changes to be released.

There are 4 cases where a release should not be triggered:

1. If the `HEAD` of `master` already points to a tag, then nothing has been
   staged for a bugfix release since the last bugfix release, and so there is
   nothing new to release.
2. If there is already a release PR in progress from a prior release workflow,
   then we assume that there is some special case being handled and we should
   not trigger another release *even if* more changes have been merged into
   `master` since the bugfix release PR was created.
3. If tests are not passing on `master`, an automated release should not be
   triggered.
4. The latest tag on `master` does not conform to `^major.minor.bugfix$`
   versioning (such as with alpha, beta or release candidate tags).  These
   tags should not be used under this automated release scheme, so if we
   do end up using these tags on `master`, then some manual release
   management is happening that this program is not designed to handle.

If none of these three cases are triggered, we start the release process.

### The automated release process

The release process itself automates the following steps:

1. We determine the next bugfix version by incrementing the bugfix version from
   the latest tag.  `3.9.0` becomes `3.9.1`.
2. The latest user's guide commit SHA is fetched from the User's Guide repository
   and updated in `Makefile`.  This is done with a python script.
3. `HISTORY.rst` is updated so that the `Unreleased Changes` header is replaced
   with the new bugfix version number and today's date in YYYY-MM-DD format.
4. The changes made locally are committed to a new branch,
   `autorelease/$BUGFIX_VERSION`, tagged with `$BUGFIX_VERSION`, and pushed
   to the main InVEST repository.
5. A new GitHub release is created for the tag `$BUGFIX_VERSION`, using the
   changes noted in `HISTORY.rst` for this release (but converted to markdown).

    * Note that creating the release object causes python wheels and InVEST
      Mac and Windows binaries to be built and attached to the release object.

6. A pull request is opened for the new `autorelease/$BUGFIX_VERSION` branch to
   be merged into `master`.  The body of the PR includes instructions for what
   to do if the PR should not be merged, and the release
7. A new issue is created in the InVEST issue queue to remind us to upload the
   python distributions to PyPI once the wheels are created.

Note that there is some additional automation on the User's Guide repository to
tag itself with the appropriate version when a release is done in InVEST.

Once this process is complete, a few things still need to be done by hand (but could
be automated later):

1. Communicating changes to the appropriate audiences as needed:
    1. Emailing `natcap-staff@lists.stanford.edu`
    2. Updating the Communications Team (currently Sarah) with any changes to make
       sure that the website and comms-managed materials are up-to-date.
    3. On the natcap slack workspace, announce the package version update on `#softwareteam`.
    4. Tweet the release!  Be sure to mention `@natcapproject`.
2. Updating download links on the NatCap website.
3. Check to make sure that any merged branches from the release have been closed/deleted.
4. Scrub any new/open issues that have otherwise been resolved or merged into
   the release.


## Manual Bugfix Release

If needed, we can always do a bugfix release by hand, without the automation.  The best
use case I can think of for this is if it becomes critical to issue a bugfix before
the automation kicks in on its regular schedule.

To do the release, follow the above steps by hand (the ones under "The
automated release process"), and feel free to use the bugfix workflow file as a
reference!  It seems silly to repeat here the manual steps that are already
documented (and, presumably, functional) in the workflow file, so I'll leave it
at that.


## Doing a Minor Release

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

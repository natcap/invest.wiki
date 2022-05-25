# Bugfix Release Checklist

This checklist is meant to ensure that we accomplish the required steps when
doing a release.  It is _not_ meant to make decisions for us.

## Pre-Release: Should a release happen?

**Goal:** Determine whether a release should happen at this time.

Consider these questions as a group to come to a decision.

- Are there unreleased changes on `main`?
- Is there a critical bugfix to distribute to users?
- Are tests passing on `main`?
- Are there any bugfix PRs that are about to be merged that should be
  included in the release?
- Is there already an outstanding, unfinished bugfix release?

## Run `invest-autotest` on the latest dev build

Before going through with the release process, run `invest-autotest` to make sure 
that binaries work as expected. This is to make sure we aren't releasing any 
changes that inadvertently break the user experience of running models through the UI.

### Windows
Run the `invest-autotest.bat` script from a fully-installed 
(with sample data!) copy of the latest dev build from the branch we're releasing.

### MacOS
For MacOS, the installation doesn't include sample data so you need to run 
`invest-autotest.py` directly, telling it where the binaries and sample data are:
```
QT_MAC_WANTS_LAYER=1 QT_QPA_PLATFORM_PLUGIN_PATH=/Applications/InVEST.app/Contents/MacOS/invest_dist/PySide2/Qt/plugins python ~/invest/scripts/invest-autotest.py --cwd=~/invest-sample-data/ --binary=/Applications/InVEST.app/Contents/MacOS/invest_dist/invest 
```
The QT variables are the same ones that we set in the app bundle. 
Replace `/Applications/InVEST.app` with the path to the app bundle being tested 
(if it's different) in both the `QT_QPA_PLATFORM_PLUGIN_PATH` and `--binary` values. 
Replace the `--cwd` value with the path to the sample data corresponding to the release.
Make sure you test with the version of the sample data corresponding to the release 
(check the commit hash in the Makefile).

Note that if testing with a downloaded binary, you'll need to right click > open > open anyway to get around the unidentified developer warning before running `invest-autotest.py`. Otherwise the tests will fail to open the app.

## Test the Workbench
Install and open the latest Workbench builds for Windows & MacOS. Run a model.

## Prepare changes for release

**Goal:** Make local updates to the `invest` repository for the release

To be executed by the Release Manager when we decide to do a bugfix release.

This should be done on the appropriate branch to be released.  Under
most circumstances, this will be `main`.

```shell
$ git checkout main
$ git pull main
$ ./scripts/release-1-initiate.sh <version>
```

<details>
<summary>Alt: Manual Steps</summary>

- [ ] Edit `HISTORY.rst` for release
  - [ ] Update the version string
  - [ ] Add today's date
  - [ ] Leave the "Unreleased Changes" section commented out for later
- [ ] Update `Makefile` so that the UG rev matches the latest on UG `main`.

</details>


## Commit changes for release

**Goal:** Commit local updates

To be executed by the Release Manager when local changes have been prepared.

For a bugfix release, this will usually be based off of the latest changes
on `main`.

```shell
$ ./scripts/release-2-commit.sh <version>
```

<details>
<summary>Alt: Manual Steps</summary>

- [ ] Create, check out a new branch `autorelease/<version>`
  - Special-case branch that we can push to on `natcap/invest`
- [ ] Stage the edited local files for commit
- [ ] Commit the edited local files
- [ ] Tag the commit with the release version
- [ ] Push the new branch and tag to the target repository.

</details>


## Wait for builds to complete

On push, github actions will run tests and build artifacts.  If needed, re-run
actions jobs and/or make changes to the release.  Artifacts are pushed to GCS
and also saved to GH Actions.

While waiting, run `make apidocs`. The docs only build during PRs on github Actions.
So do this to catch issues with HISTORY.rst syntax, etc.

Proceed when:
- [ ] All binary artifacts created without error
- [ ] Binary artifacts uploaded to GCS without error

If something went wrong and more commits are needed, we need to move the tag:
- [ ] Make changes and commit
- [ ] delete the remote tag: `git push git@github.com:natcap/invest.git :refs/tags/<release version>`
- [ ] move the tag: `git tag -f <release version>`
- [ ] push again, as in the last step of `release-2-commit.sh`

## Publish the release

**Goal:** Make the release available to the world.

To be executed by the Release Manager when binaries are ready for release.

**NOTE:** This script requires `gsutil`, `hub`, `twine` and `pandoc` to be installed and configured in order to work. Running through the steps by hand is often easier.

```shell
$ ./scripts/release-3-publish.sh <version>
```

<details>
<summary>Alt: Manual Steps</summary>

- [ ] Download release artifacts
  * **NOTE:** If downloading from GitHub Actions, artifacts downloaded are zipped into a containing zipfile and must be unzipped first.
  - [ ] InVEST sample data (complete archive)
  - [ ] InVEST Windows Installer
  - [ ] InVEST Windows Installer - Workbench
  - [ ] InVEST Mac binaries archive
  - [ ] InVEST Mac binaries archive - Workbench
  - [ ] InVEST User's Guide archive
  - [ ] `natcap.invest` binary distributions
  - [ ] `natcap.invest` source distribution
- [ ] [Create a release object](https://github.com/natcap/invest/releases/new) on the target github repo using the tag for the `<version>` we're releasing.  Use the `<version>` as the release name.
  - [ ] Use notes in `HISTORY.rst` for this release, converted to markdown

    <details>
    <summary>Script for pandoc/sed conversion</summary>

    ```shell
    # Requires Pandoc, sed
    $ ./ci/release/build-release-text-from-history.sh <version>
    ```

    </details>

  - [ ] Attach the downloaded release artifact to the release objects
- [ ] Create a pull request from `autorelease/<version>` into `main`
- [ ] Use [`twine`](https://twine.readthedocs.io/en/latest/) to upload python distributions to PyPI.
  <details>
  <summary>Example of twine usage</summary>

  ```shell
  # Requires twine, `pip install twine`
  # Check that the long-description for the distributions will render correctly on PyPI
  $ python -m twine check dist/natcap.invest.*.*
  # Upload the distributions to PyPI
  $ python -m twine upload dist/natcap.invest.*.*
  ```

  </details>

**NOTE:** The natcap website will update download links automatically, but cron is configured to only do this 1x/day.

<details>
<summary>Updating InVEST download links on the NatCap website on demand</summary>

TODO: finish this.  Waiting on https://github.com/natcap/invest/issues/49


1. [Log in to the NatCap website](https://naturalcapitalproject.stanford.edu/user/login), authenticating with your SUNetID:

<img width="384" alt="Screen Shot 2022-05-25 at 9 43 56 AM" src="https://user-images.githubusercontent.com/4583897/170316741-0e51100c-4b05-4058-b2dc-d0152d5f65ec.png">

2. Browse to https://naturalcapitalproject.stanford.edu/invest-software-tool-release-links-import-node-14056

<img width="1193" alt="Screen Shot 2022-05-25 at 9 41 40 AM" src="https://user-images.githubusercontent.com/4583897/170316270-ee04bd79-252c-40b3-9387-77c96cdfa8d1.png">

3. Edit the page: 

<img width="147" alt="Screen Shot 2022-05-25 at 9 36 56 AM" src="https://user-images.githubusercontent.com/4583897/170315579-3b3a8d0b-2db1-42be-a797-a6f2ccbc5d9a.png">

4. Go to the "Import" tab: 
<img width="908" alt="Screen Shot 2022-05-25 at 9 37 50 AM" src="https://user-images.githubusercontent.com/4583897/170315850-7ff8b492-e458-4cb8-8aff-2f81e8328422.png">

5. Click the "Import" button: 

<img width="446" alt="Screen Shot 2022-05-25 at 9 38 20 AM" src="https://user-images.githubusercontent.com/4583897/170315915-ac5215c9-89f7-4127-af08-03384e0ea670.png">

6. If everything imports successfully, you should see a big green status box with interesting information like this: 

<img width="1206" alt="Screen Shot 2022-05-25 at 9 39 00 AM" src="https://user-images.githubusercontent.com/4583897/170315991-e7d2d58e-43e0-4ed9-8a0d-721559096e61.png">




</details>
</details>

## Release cleanup

**Goal:** Tidy up the repository after the release.

- [ ] Delete branch `autorelease/<version>` after the release PR is merged
- [ ] Scrub any resolved issues included in the release

## Communicate any changes needed

**Goal:** Inform people of the new release if it makes sense to do so.

Consider the following common items, and use your best judgement about whether
it makes sense to communicate changes to each channel.

* Emailing `natcap-staff@lists.stanford.edu`
* Updating the Communications Team (currently Sarah) with any big changes so she
  can update website content and comms materials as needed.
* Announce the release on #softwareteam on our slack workspace
* Tweet the release, mention `@natcapproject`
* Post to the forums

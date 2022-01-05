# Minor Release Checklist

This checklist is meant to ensure we accomplish the required steps when doing
a minor release.  It is _not_ meant to make decisions for us.

## Pre-Release: Is the release ready?

**Goal:** Determine whether the minor release is ready for public distribution.

Consider these questions as the group comes to a decision.

- Are all issues on the release milestone resolved?
- Are there any issues on the release milestone that no longer make sense?
- Have the latest changes from `main` been merged into this release branch?
- Are there any known outstanding issues (tracked or untracked)?
- Are there any outstanding PRs against `release/<version>`?

## Prepare changes for release

**Goal:** Make local updates to the `invest` repository for the release

To be executed by the Release Manager when we decide to do the minor release.

- [ ] Create an issue for this release on `natcap/invest`
- [ ] On your fork:
  - [ ] Pull the latest changes from `release/<version>` upstream
  - [ ] create a new branch based off of `release/<version>` for these changes
- [ ] Commit changes needed for the release
  - [ ] Edit `HISTORY.rst` for release
    - [ ] Update the version string
    - [ ] Add today's date
  - [ ] Update `Makefile` so that the UG, sample data, and test data revisions are correct for the minor release
  - [ ] Verify API docs for correctness (`make apidocs`)
  - [ ] Verify requirements are correct in `python setup.py --long-description` (generated from `README_PYTHON.rst`
release artifacts
- [ ] Push your new branch to your fork to trigger builds.
- [ ] Verify the [InVEST JSON download link handler](https://github.com/natcap/invest-download-links) naming conventions match the generated InVEST 

Note that as additional changes are needed in preparation for the release, they
may be added to the branch, pushed and tested.

## Wait for builds to complete

On push, github actions will run tests and build artifacts.  If needed, re-run
actions jobs and/or make changes to the release.  Artifacts are pushed to GCS
and also saved to GH Actions.

Proceed when:
- [ ] All binary artifacts created without error
- [ ] Binary artifacts uploaded to GCS without error

## Test the release binaries

**Goal:** Verify (by hand) the release builds work as expected.

To be executed by the Release Manager when binaries for the above changes have
been built.

- [ ] Test this
- [ ] Have one other engineer test the release as well

### Test the Windows binary

- [ ] Download the windows installer
- [ ] Install the build and ALL sample data
- [ ] Run the `invest-autotest` script and verify no crashes.
  * Uses python on `PATH`; Python must be >= 3.7 AND a 64-bit build.
  * Use `cmd.exe`.  Running in powershell will hang.

<details>
<summary>Script for launching `invest-autotest`

```shell
cd C:\InVEST_<version>\invest-3-x86
./invest-autotest.bat
```

</details>

### Test the Mac binary

Must be done by a natcapper with a mac.  James and Emily are happy to help :)

- [ ] Download and install the mac binaries
- [ ] Run the autotest script using the unzipped binaries

<details>
<summary>Run the autotest script</summary>

This is how the `invest-autotest` script would be run if the binaries were
unzipped into the `dist` directory within the checked-out `invest` repo.

This also assumes that the sample data have been checked out to the correct
revision for this release.

```shell
$ cd scripts
$ python invest-autotest.py \
        --cwd ../data/invest-sample-data \
        --binary ../dist/invest/invest
```

</details>


## PR changes into `release/<version>`

When changes on the Release Manager's branch are ready for release (everything's there
except for the tag), submit a PR into `release/<version>` and have it reviewed by
another engineer.

Continue to make any changes if necessary.

## Publish the release

**Goal:** Make the release available to the world

To be executed by the Release Manager when binaries are ready for release.

- [ ] Create a release object on the target github repo
  - [ ] Use notes in `HISTORY.rst` for this release, converted to markdown
  <details>
  <summary>Script for pandoc/sed conversion</summary>

  ```shell
  # Requires Pandoc, sed
  $ ./ci/release/build-release-text-from-history.sh <version>
  ```

  </details>
  
  - [ ] Use the `release/<version>` branch as the target.

When the release object is created, `release/<version>` will be tagged and the tag
will be pushed.  Binaries will be created and uploaded to GCS in response.

When binaries finish uploading:

- [ ] Download release artifacts
  - [ ] InVEST sample data (complete archive)
  - [ ] InVEST Windows Installer
  - [ ] InVEST Mac binaries archive
  - [ ] InVEST User's Guide archive
  - [ ] `natcap.invest` binary distributions
  - [ ] `natcap.invest` source distribution
- [ ] Attach the release artifacts to the release objects
- [ ] Use `twine` to upload python distributions to PyPI.

## Release cleanup

**Goal:** Tidy up the repository after the release.

- [ ] PR the `release/<version>` branch into `main`
- [ ] Delete the `release/<version>` release branch
- [ ] Create a new branch for the next minor release if needed
- [ ] Scrub any unresolved issues included in the release
- [ ] If other repos (User Guide, sample-data, test-data) had `release/<version>` branches,
      this is a good time to merge them into `main/master`.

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

## Celebrate!

Do _something_ fun!

:sunglasses:

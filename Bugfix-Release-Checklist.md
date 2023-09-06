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

## Pre-release
- [ ] Create an issue for this release on `natcap/invest`
- [ ] Make sure that the UG, sample data, and test data revisions in the Makefile are correct
- [ ] Verify API docs for correctness (`make apidocs`)
- [ ] Verify requirements are correct in `python setup.py --long-description` (generated from `README_PYTHON.rst`)
- [ ] (Minor releases only) PR the release branch into `main`

## Run the automated release process
> **Note**
> The release process is intended to be atomic. Once the release process is initiated on a particular commit, it should either run to completion on that commit, or roll back to the pre-release state. No one should make changes in the autorelease branch, it is to be used by the release automation bot only. If any last-minute issues are discovered during the release process, stop, roll back, fix the issue through our routine development process, and then restart the release over from the beginning.

[Release process flow chart](https://www.figma.com/file/Ku5P8z8V6MJF0KZTquIuHn/Software-release-flowchart?node-id=0-1)

- [ ] Initiate the release by manually triggering the "Release (Part 1 of 2)" Github Action: 
    - Navigate to the [Actions tab](https://github.com/natcap/invest/actions)
    - Select "Release (Part 1 of 2)" in the sidebar
    - Click the "Run workflow" dropdown
    - Leave the "Use workflow from" dropdown set to the `main` branch
    - In the `version` box, enter the version to be released
    - Click "Run workflow"
    - Wait for the workflow to succeed. If the workflow fails for any reason, it will automatically roll back. Fix any problems and then re-initiate the release.
- [ ] Navigate to the release PR created by the release workflow. This is the final checkpoint for human review of the release. Follow the instructions in the PR comment:
  - [ ] Make sure that the automated changes look correct
  - [ ] Wait for BOTH the PR checks AND the tag checks to complete
  - [ ] Test the workbench. The release should be tested by at least 2 people and on both Mac and Windows:
    - [ ] Download the workbench
    - [ ] Install the build and all sample data
    - [ ] Try running a few models and interacting with anything that changed in this release.
    
  **If there is a bug**, decline the PR. Follow the usual bugfix process (create an issue, submit a fix in a separate PR into `main`, request review). Once the fix has been merged, restart the release process from the beginning.
  **If either workflow fails due to an intermittent problem**, rerun it through the GitHub UI. Proceed to approve and merge the PR once it succeeds.

- [ ] When everything looks good, approve and merge the release PR. This will trigger the "Release (Part 2 of 2)" Github Action, which publishes the release on Github and PyPI.
- [ ] Verify that the PyPI release and Github release look correct.
  The PyPI release should contain:
    - One wheel for each combination of supported python version and operating system
    - One sdist tar archive
      
  The Github release should contain the above, plus:
    - InVEST sample data zip archive
    - InVEST User's Guide zip archive
    - InVEST Workbench - Windows
    - InVEST Workbench - Mac
    - Source code zip archive _(automatically added by Github)_
    - Source code tar archive _(automatically added by Github)_

## Post-release
- [ ] Verify the [InVEST JSON download link handler](https://github.com/natcap/invest-download-links) naming conventions match the generated InVEST
- [ ] Scrub any unresolved issues included in the release
- [ ] If other repos (User Guide, sample-data, test-data) had `release/<version>` branches,
      this is a good time to merge them into `main/master`.
- [ ] Create a new branch for the next minor release if needed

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


**NOTE:** As of 2023-02-30, the website's cron executes **daily** at about 4:30am PT. Remember to factor this in to the timing of announcements.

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

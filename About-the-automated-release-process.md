## Running the automated release process
> **Note**
> The release process is intended to be atomic. Once the release process is initiated on a particular commit, it should either run to completion on that commit, or be rolled back to the pre-release state. No one should make changes in the autorelease branch, it is to be used by the release automation bot only. If any last-minute issues are discovered during the release process, stop, roll back, fix the issue through our routine development process, and then restart the release over from the beginning.

[Release process flow chart](https://www.figma.com/file/Ku5P8z8V6MJF0KZTquIuHn/Software-release-flowchart?node-id=0-1)

- [ ] Initiate the release by manually triggering the "Release (Part 1 of 2)" Github Action: 
    - Navigate to the [Actions tab](https://github.com/natcap/invest/actions)
    - Select "Release (Part 1 of 2)" in the sidebar
    - Click the "Run workflow" dropdown
    - Leave the "Use workflow from" dropdown set to the `main` branch
    - In the `version` box, enter the version to be released
    - Click "Run workflow"
    - Wait for the workflow to succeed. If the workflow fails for any reason, manually trigger the "Release Rollback" action. Fix any problems and then re-initiate the release.
- [ ] Review the automated changes made on the auto-release branch, and wait for the tag checks to complete. This is the final checkpoint for human review of the release. Links to the diff and the tag checks are printed out in the final step of the Release Part 1 action.
  - [ ] Make sure that the automated changes look correct
  - [ ] Wait for the tag checks to complete and for binaries to be signed. Signed binaries for the tag builds will post to Slack #sw-invest
  - [ ] Test the workbench. The release should be tested by at least 2 people and on both Mac and Windows:
    - [ ] Download the workbench
    - [ ] Install the build and all sample data
    - [ ] Try running a few models and interacting with anything that changed in this release.


  **If the workflow fails on `git checkout`, check the `AUTORELEASE_BOT_PAT` token, it may have expired.**
    
  **If there is a bug**, manually run the Release Rollback action. Follow the usual bugfix process (create an issue, submit a fix in a separate PR into `main`, request review). Once the fix has been merged, restart the release process from the beginning.

  **If the workflow fails due to an intermittent problem**, rerun it through the GitHub UI. Proceed once it succeeds.

- [ ] When everything looks good, manually trigger the "Release (Part 2 of 2)" Github Action, which publishes the release on Github and PyPI.
  - If Part 2 Workflow fails, consider completing the steps in that workflow manually.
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
- [ ] The Release Part 2 action will also have created a PR to merge the autorelease branch into main. Merging this PR is a manual step that should happen after the release is already complete. All the changes should have already been reviewed, and the PR is just a formality to bring the main branch up to date.


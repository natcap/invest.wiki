# Deprecation Checklist

* Remove the model's source code
    * `hg rm` the model's source code from `src/natcap/invest/`
    * `hg rm` the model's tests from `tests/`
    * `hg rm` the model's UI file from `src/natcap/invest/ui`
    * `hg rm` any related sections/pages from the InVEST API documentation at `doc/api-docs`
    * Edit the `_MODEL_UIS` dict in `src/natcap/invest/cli.py` to remove the model's define entrypoints.
    * Remove the model from `setup.py` (not all models will need this)
* Update the tests
    * `hg rm` any test files and/or classes associated with the model
    * `svn rm` any test data from `invest-test-data` subversion repository and update `Makefile` with the new svn rev.
    * Make sure the remaining tests run through!
* Remove the model from the InVEST distribution
    * Remove the model's datastack (`.invs.json` or `.invest.json`) file from the root of the `data/invest-data` repository and update `Makefile` with the commit.
    * Remove any start menu links from the installer at `installer/windows/invest_installer.nsi`
    * Remove the model's datastack entry/entries from `scripts/invest-autotest.py`
    * Remove the user's guide chapter from the User's Guide repository and update the User's Guide revision in the Makefile accordingly.
* Update `HISTORY.rst` to note the change.
* Do a pull request on all this!


When the source code is all set and PRed in,

* Update the deprecated models page http://data.naturalcapitalproject.org/invest-releases/deprecated_models.html to link to the last full release with this model.
* Email Henry (as training coordinator) and Sarah (as communications manager) with the deprecations

# Workflow

### Feature Development

- Create and discuss issue
- Assign issue to person or group
- Fork repository or update forked repository
- Create new branch on forked repository
- [Setup](http://pythonhosted.org//setuptools/setuptools.html#development-mode) development [environment](https://virtualenv.readthedocs.org/en/latest/)
- Write unit tests
- Implement feature / enhancement / bug-fix
- Verify correctness with tests
- Merge develop branch into new branch, resolve conflicts
- Update change-log
- Create pull request, cite motivating issue
- Conduct code review with peer-reviewers
- Pull request approved or declined

### Feature Integration

- Merge develop branch into branch with changes, resolve conflicts
- Verify correctness with tests
- Merge new branch into develop branch within original repository
- Close branch with changes
- Close related, outstanding issues

### Release (see [here](https://bitbucket.org/natcap/invest/wiki/Release%20Checklist) for a detailed release checklist for InVEST)

- [Setup](http://pythonhosted.org//setuptools/setuptools.html#development-mode) development [environment](https://virtualenv.readthedocs.org/en/latest/)
- Run all tests
- Bump semantic version
- Update change-log
- Create repo tag, branch for version
- Create python distribution ([wheel](http://pythonwheels.com/)) ([wheel vs egg](http://python-packaging-user-guide.readthedocs.org/en/latest/wheel_egg/))
  - [Create](https://docs.python.org/2/distutils/sourcedist.html) and push source distribution
  - [Create](https://docs.python.org/2/distutils/builtdist.html) and push binary distributions
- Create platform distributions
  - Create binary
  - Run binary tests (acceptance tests?)
  - Create and push installation package to distribution server ([GitHub](https://github.com/blog/1547-release-your-software))
  - Update and push package manager files to servers

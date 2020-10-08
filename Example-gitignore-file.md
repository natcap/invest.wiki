The InVEST repository does not currently track a `.gitignore` file so it is important that the developer has an individual one setup to avoid committing and pushing unwanted files. Below is an example of a basic `.gitignore` file that would be useful when developing for InVEST. More help with gitignore can be found here in this [gitignore tutorial](https://www.atlassian.com/git/tutorials/saving-changes/gitignore)

```
# Ignore the gitignore file!
.gitignore

# Ignore all files with specific extensions
*.gpkg
*.orig
*.cpp
*.eggs

# Ignore the python cache directories
__pycache__

# Ignore all files in any directory named dist or build
dist/
build/
```
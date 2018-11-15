## Forgetting to checkout the transforms ##

```bash
# Go into transforms directory
cd transforms
# And update it
git submodule update --init --recursive
```

## Pointing to an unadvertised version of the transfroms submodule ##
Taken from here:
https://stackoverflow.com/questions/36301758/git-fatal-reference-is-not-a-tree-local-submodule-directory-deleted
$_variable_ refers to a value in your specific case.

```bash
# View recent history
git log -- transforms
# Pick recent version of project that worked
git show $commit-of-major-project -- transforms
# Pick a version of the transforms that worked
# Go into transforms
cd transforms
# Checkout that version
git checkout $commit-of-transforms
# Update to latest
git pull origin master
```
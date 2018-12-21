## Forgetting to checkout the transforms ##

```bash
# Go into transforms directory
cd transforms
# And update it
git submodule update --init --recursive
```

## Pushing changes to the transforms submodule ##
There's a couple of different ways to make changes to the transforms project.
One way is to clone it in isolation, and make changes as you would for a normal github project.
To test it, you'd have another PP project somewhere and just point the TRANS variable to the transforms project:

```bash
TRANS=/path/to/tranforms make
```

The other way is to tinker with it when it's treated as a submodule in another project (this is probably a better way).
It's pretty simple, you'd make your edits to the transforms sudmodule and test it as part of the larger project.
Then when you want to push the changes, you'd do  the following:

```bash
cd transforms &&\
git checkout master &&\
git commit -a &&\
git push
```

Don't worry too much (but do worry some) about messing up other people's project:
other developers have to actually pull the changes transforms into their project before using the updated transforms 
and they should test their project before pushing their project with the link to the new transforms.

## Pointing to an unadvertised version of the transforms submodule ##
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
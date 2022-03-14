# Instructions
Publishing a document is fairly straight-forward.
Before, NIAP plucks the documents from the main publishing page [main build site](https://commoncriteria.github.io), 
there's one other action that must be taken:
you *must* create a dedicated branch for the release.
For instance, if you're releasing version 2.0 or a document, you should create a new branch called "release-2.0".

Making a dedicated branch ensures that the XML that defines the document is also preserved while allowing it to be modified to account for any changes to the schema (and thus allow it to be used by the automation tools).
Running the following script inside the project folder should make the necessary changes

```
read -p "Enter the version number version" ver
git checkout -b release-$ver
git push --set-upstream origin release-$ver
```

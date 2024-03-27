To create a new Project in the Commoncriteria github you need to access to the github repo and you need a command line interface to a local git installation.

1. Create a new repo using the web interface
 - Go to ```github.com/orgs/commoncriteria```
- Select the Repositories tab
- New Repository
- Name it (e.g. widget)
- Make it public
- add a README file



. To continue, you need a command line interface. This can be your local Linux subsystem, or using a tool such as Git Extensions.

. Clone the pp-template repo 

....
# Make a bare clone of the pp-template repository
git clone --bare https://github.com/commoncriteria/pp-template.git
cd pp-template.git

# This can also be done through the Git Extentions GUI by cloning
# the pp-template repo and selecting the --bare checkbox
....

. Push the pp-template contents into your new repo

```
# Mirror-push to the new repository (where widget is the name of
# the repo you created in step 1).
# In Git Extensions use the Console to do this.
git push --mirror http://github.com/commoncriteria/widget.git
```

. Optionally remove the local copy of the pp-template repo

```
cd ..
rm -rf pp-template.git
...

[arabic, start=3]
. Do a full clone of your new project

```
git clone --recursive http://github.com/commoncriteria/widget.git
```
Or use Git Extensions to clone the repo

. Rename your local copy of the main XML file in the input directory
from pp-template.xml to widget.xml (or whatever the name of your project is).
+
If something was the project name it would be,
+
```
git mv input/pp-template.xml input/something.xml
```

. If creating a PP-Module, edit the Makefile in the main directory and replace
```
include $(TRANS)/Helper.make
```
with 
```
include $(TRANS)/module/Module.make
```

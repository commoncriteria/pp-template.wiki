# Protection Profile Development Getting Started
## Environment Preparation
### Requirements
* A _git_ client
* An XML editor (preferably one that can validate against Relax NG schemas)
* Optional (but highly recommended)
  * The _make_ utility
  * An XSL Engine
  * The [_hunspell_](https://github.com/hunspell/hunspell) spellchecker

### UNIX-derivative distribution

Creating the right environment on a UNIX-derivative platform, such as macOS, Solaris, or Linux-based, is relatively straight-forward---you just need to install the packages that correspond to the requirements listed above.
For example, on a yum-based distribution, you would simply enter the following command:
    sudo yum install git make emacs hunspell xsltproc

### Windows 10

There are a couple of options for installing the necessary requirements on a Windows 10 platform, but the easiest is probably using the Linux subsystem.
Installation instructions are described [here](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide).
Once this is successfully installed you need to follow the instructions listed above in the UNIX-derivative distribution section.


## Editing
To edit an existing product, you must first clone the project locally.
Click the green clone button on the desired project's page, as illustrated in the picture below.
![Clone Button Picture](wiki/Clone.png)



#### Tweaking Make values

### Editing

6. And start editing. The template project contains some boilerplate text. Besides adding the content, several values that are project specific are called out with the _QQQQ_ character sequence.

### Common Make Targets
* _empty_ : Builds all HTML documents
* clean : Deletes all HTML documents
* spellcheck : Runs _hunspell_ spellchecker
* git-safe-push : Pulls changes from the master copy (github). Builds document and if successful pushes your changes to master.

### Starting a New Project From Scratch
#### Cloning the Skeleton
1. To make a new protection profile create a new repo on the git server (i.e. github.com), probably through the web interface. Note the value of its git URL which is displayed when you click the _Clone or Download_ button on the upper left. We refer to this value as **_$NEW_REPO_GIT_URL_**.

2. Run the following script (with the appropriate value for $NEW_REPO_GIT_URL).
````
git clone --bare https://github.com/commoncriteria/pp-template.git
# Make a bare clone of the repository

cd pp-template.git
git push --mirror $NEW_REPO_GIT_URL
# Mirror-push to the new repository

cd ..
rm -rf pp-template.git
# Remove our temporary local repository
````

3. Do a full clone of your new project

4. Rename the input file, currently named, input/pp-template.xml to the name
of the project with xml added to it; for example, operatingsystem and application
have operatingsystem.xml and application.xml input files respectively. If **_something_** was the project name it would be,
````
git mv input/pp-template.xml input/something.xml
````


## Examples
If you get into trouble, it might be helpful to view other examples such as:
* [Mobile Device](https://github.com/commoncriteria/mobile-device/blob/master/input/mobile-device.xml)
* [Application Software](https://github.com/commoncriteria/application/blob/master/input/application.xml)

## References
* [RelaxNG Homepage](http://relaxng.org/) - It's a little dated, but lists lots of good Relax NG resources.
* [Protection Profile XML Structure Description](http://common-criteria.rhcloud.com/operatingsystem/transforms/schemas/CCProtectionProfile.html) - This is a _Javadoc_ style documentation for all the CommonCriteria XML elements that we defined. 
* [Protection Profile Automatic Builds](http://common-criteria.rhcloud.com) - This server continuously builds known github projects. To get yours on the list please notify our team.
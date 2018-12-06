# DIFFing #
## Automated Builds ##
The Git PP Development Framework now has the ability to 'diff' previous tagged (see [here](https://git-scm.com/book/en/v2/Git-Basics-Tagging) for more information about tagging) releases against the current development release, but it takes a couple of tiny, but significant steps to add it to your project. 

There are basically two files that must be edited, the *.travis.yml* and the *Makefile*.


The .travis.yml must have the line
````
  - git clone https://github.com/AndroidKitKat/ExecuteDaisy.git
````
added to the *before_script* target(probably at the end) and the line
````
  - DAISY_DIR=ExecuteDaisy  make diff
````
added to the *script* target.
It must be put above the 
````
  - ./ci-scripts/generate_pdfs.sh
````
line. 
Putting it after the other make targets is preferable.

The Makefile should be edited to specify which tags the current development should be diffed against.
To do this, set the make variable, *DIFF_TAGS*, to string space-separated with the appropriate tags.
Make sure it is before the 
````
include $(TRANS)/Helper.make
````
line.
For instance, 
````
DIFF_TAGS="v4.1 v4.0"
````
would cause make to automate the build process to diff against the v4.1 and v4.0 tagged releases.

## Manual Builds ##
The manual process is similar to the automated process.
The edits that should be made to the Makefile are identical as those described above.
Instead of edits to .travis.yml, you'll just need to clone 
````
https://github.com/AndroidKitKat/ExecuteDaisy.git
````
somewhere (not in your project).
Then set the *DAISY_DIR* variable to the path to the *ExecuteDaisy* directory created by this clone. 
This could be done by editing a LocalUser.make file, if your project's Makefile has the line 
````
-include LocalUser.make
````
Or by setting it on the command line. For example, :
````
DAISY_DIR=/path/to/ExecuteDaisy make diff
````
## Converting To PDF ##
When printing diffed html representations make sure that the "Include Background Graphics" option is selected or you won't get the colors that indicate whether text has been added or removed.


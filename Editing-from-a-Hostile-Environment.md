## Editing in a Hostile Environment

Many users are known to have severely restricted, almost completely unusable environments.
Modifying documents in this scenario is tough, but not impossible thanks to Cloud IDEs.
There are many Cloud IDE providers. 
One that has been found to offer decent support is [codenvy](https://codenvy.com).

The free account comes with like a 10 Gig limit and should work just fine for editing PPs.
You can sign up with your GitHub account.
After logging in, *do not* explicitly import the PP projects.
Instead use the terminal and issue the regular git instructions to clone your project 
and commit/push your modifications.


### Setup

To build PP projects (which is really the point of using codenvy, otherwise you'd just 
edit in the editor GitHub provides), download and unzip the codenvy-tools:
> wget -O - https://github.com/commoncriteria/codenvy-tools/releases/download/v1.2/CodenvyTools.zip | jar -x

(You'll need to do this b/c codenvy does not come with _make_ or _xsltproc_).
After unzip, change into the directory and source the _setup.sh_ file:
> cd codenvy-tools && source setup.sh

After doing this, you should be able to invoke the tool by running

> build-module path/to/input/file.xml

If all goes correctly, this should build your project's HTML file and put it in the output directory of you project.
You can then download the directory by right-clicking on the output folder, then pressing escape to clear away the browser's right-click menu, and selecting the _download_ menu item from _codenvy_'s menu.

### Schema Validation

Unfortunately Codenvy's editor is limited and does not support live schema validation, so
you have to use a separate validation tool: _jing_.
To install _jing_ run the following command from the _/projects_ directory:

> wget -O - https://github.com/relaxng/jing-trang/releases/download/V20181222/jing-20181222.zip | jar -x

Then you should set the JING_JAR in your config.sh file in codenvy-tools to the absolute path to the jing jar file in 

> echo "JING_JAR=/path/to/jing/bin/jing.jar" >> /path/to/codenvy-tools/config.sh

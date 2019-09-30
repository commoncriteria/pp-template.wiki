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

(You'll need to do this b/c codenvy does not come with _xsltproc_).
After unzip, change into the directory and source the _setup.sh_ file:
> . /path/to/codenvy-tools/setup.sh

After this, you're almost ready to begin making projects.
You just have to ensure that _make_ knows how to run the codenvy-tools xslt engine.
To do this, copy the _User.make_ in codenvy-tools directory to your projects root directory.
Ensure that it is included by the project's makefile.
Usually it has a line like
> -include User.make
in it.

You may have to tweak the XSL_EXE and JING_JAR values to point to the codenvy-tools/bld directory and where jing.jar is respectively (though the JING_JAR values is only used for optional validation and isn't required.).

After doing this, you should be able to invoke _make_ as normal.

### Schema Validation

Unfortunately Codenvy's editor is limited and does not support live schema validation, so
you have to use a separate validation tool: _jing_.
To install _jing_ run the following command from the _/projects_ directory:

> wget -O - https://github.com/relaxng/jing-trang/releases/download/V20181222/jing-20181222.zip | jar -x

Then you should set the JING_JAR in your config.sh file in codenvy-tools to the absolute path to the jing jar file in 

> echo "JING_JAR=/path/to/jing/bin/jing.jar" >> /path/to/codenvy-tools/config.sh

### Editing in a Hostile Environment

Many users are known to have severely restricted, almost completely unusable environments.
Modifying documents in this scenario is tough, but not impossible thanks to Cloud IDEs.
There are many Cloud IDE providers. 
One that has been found to offer decent support is [codenvy](https://codenvy.com).

The free account comes with a 3 Gig limit and should work just fine for editing PPs.
You can sign up with your GitHub account.
After logging in, *do not* explicitly import the PP projects.
Instead use the terminal and issue the regular git instructions to clone your project 
and commit/push your modifications.

To build PP projects (which is really the point of using codenvy, otherwise you'd just 
edit in the editor GitHub provides), clone the codenvy-tools project:

> git clone https://github.com/commoncriteria/codenvy-tools

(You'll need to do this b/c codenvy does not come with _make_ or _xsltproc_).
The executable to build the tools is codenvy-tools/bin/build-module (right now you can only build modules).
You'll probably need to make it an executable

> chmod u+x codenvy-tools/bin/*

and add it to your path

> PATH+=:$(pwd)/codenvy-tools/bin

After doing this, you should be able to invoke the tool by running

> build-module path/to/input/file.xml

If all goes correctly, this should build your project's HTML file and put it in the output directory of you project.
Unfortunately, I haven't found a way to display it nicely in a browser (but there's probably an easy solution), so you just have to inspect the raw html with your eyes.
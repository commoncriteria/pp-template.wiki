## Spacing around selections and assignments
Q: Why do I get spurious spacing around selections and assignments?

A: Because you put them there! 
Actually, it's not all your fault, basic XML formatting is to blame.
The simple solution is to make sure there is no whitespace (unless you want one) after the
```xml
<selectable>
```
start tags and before the
```xml
</selectable>
```
end tags.
For example, this 
```xml
 <selectable>This is the correct 
 way to do this even if it looks ugly in
 the input xml document</selectable>
```
is correct and this
```xml
 <selectable>
    This looks better, but
    will cause extra spaces
    when transformed to html.
  </selectable> 
```
is [probably] **wrong**.

## Style Guide
Q: What style guide is used for Protection Profiles?

A: [Wikipedia's style guide](https://en.wikipedia.org/wiki/Wikipedia:Manual_of_Style)

## HTML Entity References
Q: How can an HTML non-breaking space (and other HTML Entity References) be entered in the input XML document? `&nbsp;` doesn't work.

A: HTML references (e.g. `&nbsp;`, `&lt;`) are only valid in HTML. 
You're editing XML.
You'll have to use the raw entity reference (hex or decimal).
For non-breaking spaces, it's `#x90;`.
For less-than characters, it's `#x3c;`.

## Expand/Collapse All Assurance Activities Boxes
Q: How can you expand/collapse all assurance activities in a PP

A: Append 
> ?expand=on

to show all assurance activities or
> ?expand=off

to hide all assurance activities. For example,
* https://commoncriteria.github.io/pp/operatingsystem/operatingsystem.html?expand=on
* https://commoncriteria.github.io/pp/operatingsystem/operatingsystem.html?expand=off

## Per-person Makefile Settings
Q: Helper.make provides many hooks. Is there a way that I could make hooks specific to my system?

A: Yes. In your project's Makefile add `-include _SomeMakefile_` before the `include $TRANS/Helper.make`
It should look something like the following:
```
TRANS?=transforms
-include LocalUser.make
include $(TRANSFORMS)/Helper.make
```
In this case there should exist a file LocalUser where your system-specific settings should go.
It should also be added to the .gitignore file so that your settings are not pushed out to everyone.

## Different Transformer
Q: I don't have `xsltproc` on my system. Can I use a different XSL transformer?

A: Yes, it requires some additional configuration. We'll demonstrate it below with the free Apache Xalan XSL Engine (https://xalan.apache.org).

### Wrap the engine
The PP projects expect that the engine be called using the `xsltproc` calling convension namely
> _command_ [--stringparam _paramname1_ _paramvalue1_  [--stringparam _paramname2_ ... ]] -o _outputpath_ _xslpath_ _inputpath_

but other engines are called with different calling conventions, so if you want to use those, you'll have to wrap them appropriately. 
Currently this is far from trivial.

For example, Xalan(Java) uses the following calling convention:
> java [-param _paramname1_ _paramvalue1_ [ -param _paramname...]] -xsl _xslpath_ -in _input_ -out _output_

Thus the Xalan wrapper might look something like the following:

```
#!/bin/sh
# xalan-transform
while [ "$#" != 2 ]; do
    if [ "$1" == "--stringparam" ];then
	parametizer="-param $2 $3"
	shift
	shift
    elif [ "$1" == "-o" ]; then
	OUT=$2
	shift
    fi
    shift
done

java -cp /opt/xalan/xalan-j_2_7_2/xalan.jar:/opt/xalan/xalan-j_2_7_2/xercesImpl.jar org.apache.xalan.xslt.Process -param debug p $parametizer -xsl $1 -in $2 -out $OUT
```

You'd then put this wrapper in your path and set the _XSL_EXE_ variable to point to the wrapper (either in an environment variable or in the makefile).

Obviously you'd still need a `make` utility AND, not so obvious, you still need some sort of Unix shell emulation as the paths are all formatted with Unix slashes('/').

## Section Ordering
Q: How are sections, requirements, components, ordered?

A: Besides special categorizations (like grouping optional components together in an appendix), items are generally ordered in the same order as the input XML document.
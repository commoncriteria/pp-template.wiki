## Live Build Validation
Q: How do I add a validation as a step in the Live Build process

A: Add the following lines to your build file located in your project's _.github/workflows_ directory:

```yml
      - name: Install Jing
        run: wget -O - https://github.com/relaxng/jing-trang/releases/download/V20181222/jing-20181222.zip | jar -x

      - name: Schema Validation
        run: JING_JAR=jing*/bin/jing.jar make validate
```
These lines should probably be inserted right after the project is downloaded.
If you want the live build to continue even after a failure simply convert the second run line to:
```yml
        run: JING_JAR=jing*/bin/jing.jar make validate || true
```

For more information, see 
[here](https://github.com/commoncriteria/operatingsystem/blob/c70afc8300a2750aeff378b87e175925a5a18a35/.github/workflows/build.yml#L22)



## Stop the automatic discovery and linking
Q: Is there a way to stop text from being turned into a link

A: If there is text you don't want to be turned into a link, surround it with *no-link* tags:

```xml
<no-link>TOE</no-link>
```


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

## Section Ordering
Q: How are sections, requirements, components, ordered?

A: Besides special categorizations (like grouping optional components together in an appendix), items are generally ordered in the same order as the input XML document.
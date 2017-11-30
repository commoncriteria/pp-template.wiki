## HTML Entity References
Q: How can an HTML non-breaking space (and other HTML Entity References) be entered in the input XML document? `&nbsp;` doesn't work.

A: You'll have to use the raw entity reference (hex or decimal). For non-breaking spaces, it's `#x90;`

## Expand/Collapse All Assurance Activities Boxes
Q: How can you expand/collapse all assurance activities in a PP

A: Append 
> ?expand=on

to show all assurance activities or
> ?expand=off

to hide all assurance activities. For example,
* https://commoncriteria.github.io/pp/operatingsystem/operatingsystem.html?expand=on
* https://commoncriteria.github.io/pp/operatingsystem/operatingsystem.html?expand=off

## Different Transformer
Q: I don't have `xsltproc` on my system. Can I use a different XSL transformer?

A: Yes, it requires some additional configuration. We'll demonstrate it below with the free Apache Xalan XSL Engine (https://xalan.apache.org).

### Wrap the engine
The PP projects expect that the engine be called using the `xsltproc` calling convension namely
> _command_ [--stringparam _paramname1_ _paramvalue1_ ] [--stringparam _paramname2_ ... ] -o _outputpath_ _xslpath_ _inputpath_

but other engines are called 


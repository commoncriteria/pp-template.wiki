# Killing Chapters and subsections
The schema has expunged all references to "chapter" and "subsection" elements.
They're all now sections: either the tradition "cc:section" element or the new form described below.

# _sec:section_ elements
An xml document with a singled, deeply nested element quickly can become unreadable by humans and difficult to manage.
The following is valid, but (a little) discouraged:
```xml
<section title="abc" id="abc">
   <section title="def" id="anId">
     <section title="with space">
       ...
     </section>
   </section>
 </section>
```

The following is functionally equivalent to the snippet above, but more readable.
```xml
<cc:PP xmlns:sec="https://niap-ccevs.org/cc/v1/section"...>
...
<sec:abc>
   <sec:anId title="def">
     <sec:with_space> The title of this section is "with space"
       ...
     </sec:with_space>
   </sec:anId>
</sec:abc>
```

In this form, the ID of the section is the local-name of the element (i.e. the part following the colon).
The title of the section, if not explicitly assigned with a title attribute, is derived from the ID, by replacing every underscore with space.

# _xref_ elements
All specific cross-reference elements--_fig-ref_, _secref_, _ctr-ref_, _appref_, etc-- have been converted to the generic _xref_.
Similiarly the _linkref_ attribute was converted to the _to_ attribute or the _g_ attribute.
The _to_ attribute references things in the PP that have an _id_ attribute in the XML form.
The _g_ attribute references items that are dynamically **g**enerated by the framework.
The schema should help you out with what's allowable, but it doesn't list everything currently. 
Let us know if we overlooked a value.





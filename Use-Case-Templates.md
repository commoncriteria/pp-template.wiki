18 January 2024

Use cases are defined in the Introduction. See [Use Cases Section](https://github.com/commoncriteria/pp-template/wiki/Use-Cases-Section).

If a document contains at least one Use Case with a ```<config>``` element, then the Use Cases are displayed in the Use Case Template Appendix as well as in the Use Cases Section in the Introduction.

It appears that for a PP-Module, the PP Author must insert an empty Appendix near the end of the document, which is then auto-populated. E.g.:

     <appendix title="Use Case Templates" id="appdx-use-case-templates"/>

The _title_ attribute must match those words exactly.

Apparently, you don't need to do this for PPs, but it probably wouldn't hurt to do it anyway.

See also, [Introduction](https://github.com/commoncriteria/pp-template/wiki/Introduction-Section), [Use Cases](https://github.com/commoncriteria/pp-template/wiki/Use-Cases-Section).
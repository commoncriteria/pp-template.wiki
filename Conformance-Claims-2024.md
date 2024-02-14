14 February 2024

The Conformance Claims section of most documents should be mostly boilerplate text. There is a new XML construct that automatically generates a Conformance Claims section based on information provided by the PP Author in the ```<CClaimsInfo>``` element. This construct is mandatory for Direct Rationale documents, and will soon be mandatory for CC:2022 documents. 

Currently, the schema and transforms support either the old way or this new way, or both!

The old ways:
* [Conformance Claims Section for PPs: ](https://github.com/commoncriteria/pp-template/wiki/Conformance-Claims-Section)
* [Conformance Claims Section for PP-Modules: ](https://github.com/commoncriteria/pp-template/wiki/Conformance-Claims-for-PP%E2%80%90Modules)
* [Conformance Claims Section for FPs: ](https://github.com/commoncriteria/pp-template/wiki/Conformance-Claims-for-Functional-Packages)

## The New Way
### Declaring the Conformance Claims section
The Conformance Claims section should defined using the ```<section>``` element:
```xml
  <section title="Conformance Claims" id="sec-unique-id" boilerplate="no">
```
If you are using the ```<CClaimsInfo>``` element, you should set _boilerplate_ to "no" to avoid boilerplate conflicts.



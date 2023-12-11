11 December 2023

### Removes the ```<implemented>``` element from the appendixes.

This element should now appear in a section in the introduction for PPs or Modules that have implementation-dependent SFRs.

See [Optional, Objective, and Implementation‐Dependent SFRs](https://github.com/commoncriteria/pp-template/wiki/Optional,-Objective,-and-Implementation%E2%80%90Dependent-SFRs) for details. 


### Changes "Security Problem Description" to "Security Problem Definition"

The "Security Problem Description" section has been changed to "Security Problem Definition" as is required by the Common Criteria. This breaks all protection profiles. 

The solution is to change:

```xml
  <sec:Security_Problem_Description> to <sec:Security_Problem_Definition>
```
or
```xml
  <section title="Security Problem Description"> to <section title="Security Problem Definition">
```
depending on which form you use in your document.
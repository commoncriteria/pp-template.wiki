11 December 2023

The "Security Problem Description" section has been changed to "Security Problem Definition" as is required by the Common Criteria. This breaks all protection profiles. 

The solution is to change:

```xml
  <sec:Security_Problem_Description> to <sec:Security_Problem_Definition>
```
and
```xml
  <section title="Security Problem Description"> to <section title="Security Problem Definition">
```
 
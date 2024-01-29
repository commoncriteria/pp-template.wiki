Updated 29 January 2024

CC:2022 requires that all PP and PP-Modules include a Security Problem Definition (SPD) that includes Threats, Organizational Security Policies, and Assumptions. An SPD section is optional for Functional Packages.

In XML, this section can be defined using any of the following three elements:

```xml
  <section title="Security Problem Description" id="sec-uniqueId">

  <sec:Security_Problem_Description>

  <sec:spd title="Security Problem Description">
```

The Security Problem Definition Section should be structured as follows:

* Section tag
* * Arbitrary introductory text
* * [Threats Section](https://github.com/commoncriteria/pp-template/wiki/Threats-Section)
* * [Assumptions Section](https://github.com/commoncriteria/pp-template/wiki/Assumptions-Section)
* * [Organizational Security Policies Section (optional)](https://github.com/commoncriteria/pp-template/wiki/Organizational-Security-Policies-Section)


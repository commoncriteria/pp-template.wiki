** Proposed changes to the XML schema for Modified SFRs in PP-Modules

*** Purpose
To support automation. Currently modified SFRs are expressed as text. Unless the entire modified SFR is specified, there is no way to automate the modifications in an ST-Generation tool.

*** Solution
The solution is to separate the display of the description of the modification in the PP-Module from the specification of the modification. Modifications will be specified using XPath expressions.


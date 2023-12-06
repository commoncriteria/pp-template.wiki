6 December 2023

The Conformance Claims section is used to express the linkages between the Protection Profile and the Common Criteria. Eventually this section should be automatically generated from XML data structures (for example, the ```<included-packages>``` and ```<modules>``` elements). But for the time being, the simplest thing is to write this as free text within the Conformance Claims section, or as a series of  ```<cclaim>``` elements containing ```<description>``` elements with free HTML text.

The Conformation Claims section can be defined in one of two ways:

```xml
  <section title="Conformance Claims" id="sec-unique-id" boilerplate="no">
```
or
```xml
  <sec:Conformance_Claims>
```

According to CC:2022 

```xml
    <cclaims>
      <cclaim name="Conformance Statement">
        <description> An ST must claim exact conformance to this PP, as defined in the CC and CEM
          addenda for Exact Conformance, Selection-Based SFRs, and Optional SFRs (dated May 2017).<htm:p/>
          The following PP-Modules are allowed to be specified in a PP-Configuration with this PP.
          <htm:ul>
                <htm:li>PP-Module for VPN Client, Version 2.2</htm:li>
                <htm:li>PP-Module for Bluetooth, Version 1.0</htm:li>
                <htm:li>PP-Module for MDM Agent, Version 1.0</htm:li>
              </htm:ul>
        </description>
      </cclaim>
      <cclaim name="CC Conformance Claims">
        <description>This PP is conformant to Parts 2 (extended) and 3 (extended) of Common
          Criteria Version 3.1, Revision 5.</description>
      </cclaim>
      <cclaim name="PP Claim">
        <description>This PP does not claim conformance to any Protection Profile.</description>
        <!-- TODO: Need to deteremine how to reference the Biometric cPP-->
      </cclaim>
      <cclaim name="Package Claim">
        <description>This PP is TLS Package Conformant.</description>
      </cclaim>
    </cclaims>
```
Updated 15 February 2024
to conform with C:2022 errata

The Conformance Claims section is used to express the linkages between the PP-Module and the Common Criteria. Eventually this section should be automatically generated from XML data structures (for example, the ```<included-packages>```). 
But for the time being, the simplest thing is to write this as free text within the Conformance Claims section, or as a series of  ```<cclaim>``` elements containing ```<description>``` elements with free HTML text.

The Conformance Claims section should defined using the ```<section>``` element:

```xml
  <section title="Conformance Claims" id="sec-unique-id" boilerplate="no">
```
The Conformance Claims section should include five sub-sections: CC Conformance Claims, PP Claims, Package Claims, Conformance Claim Rationale, and Conformance Statement. 

### CC Conformance Claims
According to CC:2022 (Part 1, Section 11.2.3.3), the Conformance Claims section of a PP-module:
```
  a) shall state the edition of relevant parts of the CC to which the PP-Module claims conformance;
  b) shall describe the conformance to CC Part 2 as either:
     — “CC Part 2 conformant”;
       A PP-Module is CC Part 2 conformant if all SFRs in that PP-Module are based only upon
       functional components in CC Part 2; or
     — “CC Part 2 extended”.
       A PP-Module is CC Part 2 extended if at least one SFR in that PP-Module is not based upon
       functional components in CC Part 2.
                  . 
                  .
  d) shall include a conformance claim in respect to CC Part 3. The conformance claim to CC Part
       3 shall be either:
     — “CC Part 3 conformant”;
       A PP-Module is CC Part 3 conformant if all SARs in that PP-Module are based only upon
       assurance components in CC Part 3; or
     — “CC Part 3 extended”.
       A PP-Module is CC Part 3 extended if at least one SAR in that PP-Module is not based
       upon assurance components in CC Part 3;
```
Since NIAP PPs almost always include extended SFRs and SARs, this could be represented in XML as follows:
```xml
      <cclaim name="CC Conformance Claims">
        <description>This PP-Module is conformant to CC Part 2 extended and CC Part 3 extended of Common
          Criteria Version CC:2022 Release 1.</description>
      </cclaim>
```
To be pedantic, this statement should refer to the ISO standards rather than the CC Documents. So maybe something like this:
```xml
      <cclaim name="CC Conformance Claims">
        <description>This PP-Module is conformant to CC Part 2 (ISO/IEC 15408-2) extended and CC Part 3 (ISO/IEC 15408-3)
          extended of Common Criteria Version CC:2022 Release 1 (ISO/IEC 15408:2022 and ISO/IEC 18045:2022).</description>
      </cclaim>
```

### Package Claims
#### Functional Packages
```
  c) may include a conformance claim made with respect to functional packages. More than one
     functional package may be claimed by a PP-Module;

     A PP-Module does not claim conformance to a functional package that is already claimed
     by one of the PPs or PP-Modules in the PP-Module Bases. The exception to this rule is when the PP-Module augments or 
     tailors the functional package as it is instantiated in its PP-Module Base; in this
     case the PP-Module would claim the functional package as “Package Augmented” or “Package Tailored”
     (as appropriate) in its package conformance claim statement.

     If a functional package claim is made, it shall consist of one of the following claims for each
     package:
     — “Package Conformant”;
       A PP-Module is conformant to a functional package if all constituent parts of the functional package,
       including the SPD, security objectives, and SFRs, of that functional package are present
       in the corresponding parts of the PP-Module without modification;
     — “Package Augmented”;
       A PP-Module claims an augmentation of a functional package if all constituent parts of the functional
       package, including the SPD, security objectives, and SFRs, contained in the PP-Module
       are identical to those given in the functional package, but shall also contain at least one
       SFR that is either additional or hierarchically higher than an SFR in the functional
       package;
     — “Package Tailored”.
       A PP-Module claims tailoring of a functional package if all constituent parts of the functional
       package, including the SPD, Security Objectives, and SFRs, contained in the PP-Module
       are identical to those given in the functional package, but shall have additional selection
       items for an SFR with existing selections in the package, and optionally, at least one
       additional SFR and/or one SFR that is hierarchically higher than an SFR in the functional
       package;
```
Typically, the package claims are presented in NIAP PP-Modules something like this:
```xml
      <cclaim name="Package Claims">
        <description>
          <h:ul>
            <h:li>This PP-Module is Package Conformant with the Functional Package for TLS, Version 1.1.</h:li>
            <h:li>This PP-Module is Package Conformant with the Functional Package for SSH, Version 1.0.</h:li>
            <h:li>This PP-Module does not conform to any assurance packages.</h:li>          
          </h:ul>
        </description>
      </cclaim>
```
#### Assurance Packages
```
     — may include a conformance claim made with respect to assurance packages.
       More than one assurance package may be claimed by a PP-Module. Overlap between the
       claimed assurance packages is allowed; by construction the hierarchically higher SAR
       takes precedence over the other and is applied in the PP-Configuration.
       In the strict and demonstrable cases, a PP-Module may claim conformance to more than
       one assurance package, for instance an ALC-based package and an ADV-based package.
       If a package claim is made, it shall consist of one of the following claims for each package:
       — “Package Conformant”;
         A PP-Module is conformant to an assurance package if all constituent parts of the
         assurance package are present in the PP-Module without modification;
       — “Package Augmented”.
         A PP-Module claims an augmentation of an assurance package if all constituent parts
         of the assurance package contained in the PP-Module are identical to those given in
         the assurance package, but shall also contain at least one SAR that is either additional
         or hierarchically higher than those SARs contained in the functional package;
```
NIAP PPs or PP-Modules have never claimed conformance to an Assurance Package. If this were to happen, the Assurance Package would simply appear in the ```<cclaim>``` element with the Functional Packages.

### Conformance Statement
```
  The conformance statement of a PP-Module:
  e) shall provide a conformance statement which describes the manner in which STs shall
     conform to this PP-Module as part of a PP-Configuration. The conformance statement shall be
     one of:
     — “Exact conformance”;
       The PP-Module shall require exact conformance if and only if all its PP-Module Base(s)
       are of exact conformance. A ST shall conform to the PP-Module, as part of a PP-Configuration, in an exact manner. 
       Additionally:
         — the allowed-with Statement shall state which other PPs and PP-Modules (which are
           not in the set of PP-Module Bases) are allowed to be used in a PP-Configuration with
           that PP-Module;
         — each PP and PP-Module in the PP-Module Base for the PP-Module being defined, and
           all of the additional PPs and PP-Modules (that are not in the PP-Module Base) that
           are allowed to be specified with the PP-Module in a PP-Configuration, shall identify
           the PP-Module being defined in their respective allowed-with statements.
         — all of the referenced PP-Module Bases shall also require exact conformance.
     — “Strict conformance”;
       If the PP-Module states that strict conformance is required, a ST shall conform to the PPModule, as part of a PP- 
       Configuration, in a strict manner;
     — “Demonstrable conformance”.
       If the PP-Module states that demonstrable conformance is required, the ST shall conform
       to the PP-Module, as part of a PP-Configuration, in a strict or demonstrable manner. A ST
       is only allowed to conform to a PP-Module, as part of a PP-Configuration, in a
       demonstrable manner if the PP-Module explicitly allows this;

     A PP-Module can require strict or demonstrable conformance although its PP-Module
     Base(s) do not all require strict or demonstrable conformance. The combination of demonstrable and
     strict conformance will be validated in the PP-Configuration evaluation.

     The explicit declaration of strict or demonstrable conformance allows sponsors to make the
     most appropriate statement in each PP-Module, independently of its PP-Module Base(s).
```
The following is an example of a recent Conformance Statement for a PP-Module:
```
   <cclaim name="Conformance Statement">
       <description>An ST must claim exact conformance to this PP-Module.
           <h:br/><h:br/>
            The evaluation methods used for evaluating the TOE are a combination of the workunits defined 
            in <xref to="bibCEM"/> as well as the Evaluation Activities for ensuring that individual SFRs have
            sufficient supporting evidence in the Security Target and guidance documentation and have been sufficiently 
            tested by the laboratory as part of completing ATE_IND.1. Any functional packages 
            this PP-Module claims similarly contain their own Evaluation Activities that are used in this same manner.
       </description>
   </cclaim>
```

### PP Claims
```
     PP-Module Base(s) do not need to be specified in the PP-Modules’ conformance statement.
```
There is no need for a PP Claims section in a PP-Module.

### Evaluation  Methods
```
  f) may also include a reference to any evaluation methods/activities that have been derived
     from the CEM.
  
     If evaluation methods/evaluation activities that have been derived from the CEM are to be
     used to evaluate the PP-Module, then these shall be identified with the relevant security
     requirement section by including a statement in the following form:

     “This PP-Module requires the use of evaluation methods/evaluation activities defined in
       <reference(s)>.”

     In this statement, <reference> is replaced by the identification of the location of the relevant
     evaluation methods and evaluation activities. This reference may be to the document
     containing the PP-Module, or to one or more separate documents.
```
Evaluation methods is a new construct in CC:2022 that allows EAs to be collected and published as separate documents that can be included by reference into PPs and PP-Modules. It is not clear whether any of these even exist. In the unlikely event that any of these are used by a NIAP requirements document, a reference to any Evaluation Methods would have to be included in the Conformance Statement. 

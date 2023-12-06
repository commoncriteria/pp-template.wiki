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

According to CC:2022 (Part 1, Annex E), the Conformance Claims section:

> a) shall state the edition of the relevant parts of the CC to which the PP claims conformance;
> b) shall describe the conformance to CC Part 2 as either:
>      — “_CC Part 2 conformant_”;
>    A PP is CC Part 2 conformant if all SFRs in that PP are based only upon functional
>    components in CC Part 2; or
>      — “_CC Part 2 extended_”.
>    A PP is CC Part 2 extended if at least one SFR in that PP is not based upon functional
>    components in CC Part 2;
> c) shall describe the conformance to CC Part 3 as either;
>      — “_CC Part 3 conformant_”;
>    A PP is CC Part 3 conformant if all SARs in that PP are based only upon assurance
>    components in CC Part 3; or
>      — “_CC Part 3 extended_”.
>    A PP is CC Part 3 extended if at least one SAR in that PP is not based upon assurance
>    components in CC Part 3;

This can be done as follows:
```xml
      <cclaim name="CC Conformance Claims">
        <description>This PP is conformant to Parts 2 (extended) and 3 (extended) of Common
          Criteria Version 3.1, Revision 5.</description>
      </cclaim>
```


d) may also include a conformance claim with respect to other PPs:
— “PP Conformant”;
A PP is “PP Conformant" when it meets other specific PP(s).
e) may include a package conformance claim;
More than one package may be claimed in a PP.
If a package claim is made, it shall consist of one of the following statements for each package
claim:
— “Package Conformant”;
A PP is conformant to a package if:
— for functional packages, all constituent parts (SPD, security objectives, and SFRs) of
the functional package are present in the corresponding parts of the PP without
modification;
— for assurance packages, the SARs of that PP are identical to the SARs in the
assurance package;
— a PP that restricts some selections of SFRs in a package may still claim it is package
conformant.
— “Package Augmented”;
A PP claims an augmentation of a package if:
— for functional packages, all constituent parts (SPD, security objectives, and SFRs) of
that PP contain all constituent parts given in the functional package but shall have
at least one additional SFR or one SFR that is hierarchically higher than an SFR in
the functional package;
— for assurance packages, the SARs of that PP contain all SARs in the assurance
package, but have at least one additional SAR or one SAR that is hierarchically
higher than an SAR in the assurance package.
— “Package Tailored”.
Protection Profiles (PPs)
Page 68 of 167 CC:2022 November 2022
A PP claims tailoring of a package if:
— for functional packages, all constituent parts (SPD, Security Objectives, and SFRs) of
that PP contain all constituent parts given in the functional package, but shall have
additional selection items for an SFR with existing selections in the package, and
optionally, at least one additional SFR and/or one SFR that is hierarchically higher
than an SFR in the functional package;
— assurance packages and STs shall not claim (or perform) tailoring.
More than one package may be claimed in a PP.
Where PPs claim strict or demonstrable conformance to PP(s) they shall not also claim
conformance to the packages claimed in the PPs they claim conformance to, unless the PP
augments the package. The PP claims <package>-augmented only in the case where the PP
augments the packages beyond that claimed by the PP to which it claims conformance to.
NOTE 1 PPs cannot claim exact conformance to PP(s).
f) PPs shall contain a conformance claim rationale;
The conformance claim rationale describes the reasons and the logical basis for the authors
choice of conformance claims and statement.
g) PPs shall provide a conformance statement.
The conformance statement shall describe the manner in which other PPs or STs shall
conform to this PP: The conformance statement shall be one of:
— “Exact conformance”;
If the PP states that exact conformance is required, a ST shall conform to the PP in an
exact manner, i.e. a conformant ST shall contain SPD and objectives identical to the PP’s,
and the same set of PP’s SFRs with all the assignments and selections resolved;
— “Strict conformance”;
If the PP states that strict conformance is required, a PP/ST shall conform to the PP in a
strict manner, i.e. a conformant PP/ST shall contain a superset of PP’s SPD, objectives
and SFRs, where the new assumptions (if any) do not weaken the PP’s SPD, and all the
PP’s SFRs have their assignments and selections unchanged or where appropriate,
resolved;
Strict conformance allows the conformant PP/ST not to add any element to the PP’s SPD,
set of objectives and SFRs, i.e. the superset defined in the PP/ST may be identical to the
PP’s, with all the SFRs resolved;
— “Demonstrable conformance”.
If the PP states that demonstrable conformance is required, the PP/ST shall conform to
the PP in a strict or demonstrable manner, i.e. a conformant PP/ST shall contain a SPD,
set of objectives and set of SFRs that are equivalent to a superset of PP’s SPD, objectives
and SFRs, where the new assumptions (if any) do not weaken the PP’s SPD, and where
the set of the conformant PP/ST SFRs imply the PP’s SFRs.
Demonstrable conformance allows the conformant PP/ST to use different but equivalent
statements, and it allows as well to simply define a superset as in the strict conformance
case, without changing the statements given in the PP.
NOTE 2 In other words, a PP/ST is only allowed to conform to a PP in a demonstrable manner if the
PP explicitly allows this.
NOTE 3 PP-Modules and PP-Configurations cannot claim conformance to a PP. For more information,
see 11.2 and 11.3.
The conformance statement may also include a reference to any evaluation methods/
activities that have been derived from the CEM. If evaluation methods/ evaluation activities
that have been derived from the CEM are to be used to evaluate the PP then these shall be
identified with the relevant security requirement section by including a statement in the
following form:
“This PP requires the use of evaluation methods/ evaluation activities defined in <reference(s)>.”
In this statement, <reference> is replaced by the identification of the location of the relevant
evaluation methods and evaluation activities. This reference may be to the document
containing the PP or to one or more separate documents.
NOTE 4 Either a PP/ST conforms to a PP or it does not. The CC does not recognize “partial” conformance.
It is therefore the responsibility of the PP author to ensure the PP is not overly onerous, prohibiting PP/ST
authors from claiming conformance to the PP. For more information on the conformance statements and
claims for PPs, see Annex B.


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
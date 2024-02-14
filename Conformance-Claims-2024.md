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
    or
  <sec:Conformance_Claims  boilerplate="no">
```
If you are using the ```<CClaimsInfo>``` element, you should set _boilerplate_ to "no" to avoid boilerplate conflicts.

### The ```<CClaimsInfo>``` Structure
All the information needed to generate a Conformance Claims section is provided by the PP-Author in the ```<CClaimsInfo>``` section.

```xml
<CClaimsInfo 
    cc-version="cc-2022r1"                            <!-- CC Version: cc-2022r1 or cc-31r5   -->
    cc-approach="standard">                           <!-- Approach: standard or direct-rationale  -->
```
Eventually, the _cc-version_ attribute here will replace the ```uses-cc2022``` preference for indicating that the document is using CC:2022 rather than the old CC 3.1. New legal values will be added as revisions to CC:2022 are released. Maybe.

The _cc-approach_ attribute indicates whether the document is using the standard approach or the Direct Rationale approach. Direct Rationale is not yet supported by transforms, but this will be how a document is specified to use Direct Rationale.

### Conformance Claims
```xml
	<cc-st-conf>exact</cc-st-conf>                <!-- Conformance for STs: exact, strict, or demonstrable -->
```
The Conformance Claim is mainly boilerplate. The following text is generated form the single line above:
```
   An ST must claim exact conformance to this PP.

   The evaluation methods used for evaluating the TOE are a combination of the workunits defined in [CEM] 
   as well as the Evaluation Activities for ensuring that individual SFRs and SARs have a sufficient level of supporting evidence
   in the Security Target and guidance documentation and have been sufficiently tested by the laboratory as part of completing 
   ATE_IND.1. Any functional packages this PP claims similarly contain their own Evaluation Activities that are used in this same manner.
```

## CC Conformance Claims
```xml
	<cc-pt2-conf>extended</cc-pt2-conf>           <!-- Part 2 conformance: extended or conformant -->
	<cc-pt3-conf>extended</cc-pt3-conf>           <!-- Part 3 conformance: extended or conformant -->
```
These two sub-elements are used to specify the Part 2 and 3 conformance for the document. The above would result in the following text being generated:
```
   This PP is conformant to Part 2 (extended) and Part 3 (extended) of Common Criteria CC:2022, Revision 1.
```

### PP Claim
This section lists the PP that the current document is conformant to, and the PPs and PP-Modules and that the document can be in a PP-Configuration with. If there are none, the sub-element must be left empty. Otherwise, each section contains a list of document titles with an element that indicates the type of document listed.
```xml
	<cc-pp-conf/>                                 
	<cc-pp-config-with>
	        <PP-cc-ref>Protection Profile for Mobile Device Management Version 4.0</PP-cc-ref>
		<Mod-cc-ref>PP-Module for File Encryption, Version 1.0</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for File Encryption Enterprise Management, Version 1.0</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for VPN Clients, Version 2.2</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for VPN Clients, Version 2.3</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for VPN Clients, Version 2.4</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for Endpoint Detection and Response, Version 1.0</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for Host Agent, Version 1.0</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for Voice and Video over IP (VVoIP), Version 1.0</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for Email Clients, Version 1.0</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for Web Browsers, Version 1.0</Mod-cc-ref>
		<Mod-cc-ref>PP-Module for Redaction Tools, Version 1.0</Mod-cc-ref>
	</cc-pp-config-with>

```
The above would result in the following text being generated:
```
   This PP does not claim conformance to any Protection Profile.

   The following PPs and PP-Modules are allowed to be specified in a PP-Configuration with this PP.
     - Protection Profile for Mobile Device Management Version 4.0
     - PP-Module for File Encryption, Version 1.0
     - PP-Module for File Encryption Enterprise Management, Version 1.0
     - PP-Module for VPN Clients, Version 2.2
     - PP-Module for VPN Clients, Version 2.3
     - PP-Module for VPN Clients, Version 2.4
     - PP-Module for Endpoint Detection and Response, Version 1.0
     - PP-Module for Host Agent, Version 1.0
     - PP-Module for Voice and Video over IP (VVoIP), Version 1.0
     - PP-Module for Email Clients, Version 1.0
     - PP-Module for Web Browsers, Version 1.0
     - PP-Module for Redaction Tools, Version 1.0
```

### Package Claim
This section lists the Functional and Assurance Packages that the document may conform to. Use the ```<FP-cc-ref>``` to refer to Functional Packages, and the ```<AP-cc-ref>``` to refer to Assurance Packages. The _conf_ attribute is used to specify that the type of Package conformance:  "conformant," "augmented," or "tailored." 
```xml
	<cc-pkg-claim>
		<FP-cc-ref conf="conformant">Functional Package for TLS Version 1.1</FP-cc-ref>
		<FP-cc-ref conf="conformant">Functional Package for TLS Version 2.0</FP-cc-ref>
		<FP-cc-ref conf="conformant">Functional Package for SSH Version 1.0</FP-cc-ref>
	</cc-pkg-claim>
```
This section automatically generates some boilerplate text as well.
```
This [PP](https://commoncriteria.github.io/application/master/application-release.html#abbr_PP) is Functional Package for [TLS](https://commoncriteria.github.io/application/master/application-release.html#abbr_TLS) Version 1.1 Conformant.
This [PP](https://commoncriteria.github.io/application/master/application-release.html#abbr_PP) is Functional Package for [TLS](https://commoncriteria.github.io/application/master/application-release.html#abbr_TLS) Version 2.0 Conformant.
This [PP](https://commoncriteria.github.io/application/master/application-release.html#abbr_PP) is Functional Package for [SSH](https://commoncriteria.github.io/application/master/application-release.html#abbr_SSH) Version 1.0 Conformant.
This [PP](https://commoncriteria.github.io/application/master/application-release.html#abbr_PP) does not conform to any assurance packages.
   - 
Functional Package for [TLS](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_TLS) Version 2.0
Functional Package for [SSH](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_SSH) Version 1.0
This [PP](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_PP) does not conform to any assurance packages.
The functional packages to which the [PP](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_PP) conforms may include [SFRs](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_SFR) that are not mandatory to claim for the sake of conformance. An [ST](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_ST) that claims one or more of these functional packages may include any non-mandatory [SFRs](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_SFR) that are appropriate to claim based on the capabilities of the [TSF](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_TSF) and on any triggers for their inclusion based inherently on the [SFR](https://commoncriteria.github.io/application/cc-reform/application-release.html#abbr_SFR) selections made.


	<cc-claims-addnl-info>
		All security requirements in these claimed functional packages are intended to satisfy 
		the O.PROTECTED_COMMS TOE security objective of this PP.
	</cc-claims-addnl-info>
</CClaimsInfo>	

```


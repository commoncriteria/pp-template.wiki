Updated 27 Aug 2026

The Conformance Claims section of most documents should be mostly boilerplate text. There is a new XML construct that automatically generates a Conformance Claims section based on information provided by the PP Author in the ```<CClaimsInfo>``` element. This construct is mandatory for CC:2022 documents.

As of 16 December 2024, the ```<CClaimsInfo>``` tag must be used to for specifying Conformance Claims and the ```<cclaims>``` tag is no longer supported.

As of September 2026, all references to other Protection Profiles, Collaborative Protection Profiles, PP Modules, Functional Packages, Assurance Packages, and Evaluation Methods documents must be defined here. These relationships will no longer be defined in ```<include-pkg>```, ```<module>```, and ```<base-pp>``` tags. 

The ```<include-pkg>``` and ```<module>``` tags have been deprecated and will cause validation errors. The syntax of the ```<base-pp>``` tag has been modified so that it takes only a _ref_ attribute. The value of the attribute should be the _id_ of the ```<cc-doc-ref>``` tag associated with the base PP as declared in the Conformance Claims section.

The ```cc-doc-ref``` tag replaces the above tags for defining references to external documents. This tag takes three general forms: If the referenced document has a github repo, then use the ```<git>``` subtag:

```
    <FP-cc-ref conf="conformant" 
       <cc-doc-ref id="X509"> 
		<git>
		    <url>https://github.com/commoncriteria/X509</url>     <!-- path to github repo -->
		    <branch>release-1.0</branch>                          <!-- github branch -->
		</git>
		<url>https://www.niap-ccevs.org/protectionprofiles/511></url>   <!-- path to doc folder on NIAP site -->
	</cc-doc-ref>
    </FP-cc-ref>
```

If the document does not have a git repo, then use the attributes to fill out information about the document:

```
      <cc-pp-config-with>
		<PP-cc-ref>
			<cc-doc-ref id="ndcpp" 
				name="Network Device collaborative Protection Profile"      
				version="4.0"                            
				short="ND"                             
				product="network device"     
				plural="network devices"
                                doctype="cPP">     
				<url>https://www.niap-ccevs.org/protectionprofiles/524</url>
			</cc-doc-ref>
		</PP-cc-ref>
	  </cc-pp-config-with>
```

Finally, for particularly lazy PP authors, or for documents that don't really exist, simple text is allowed, but then the document can not be referenced.

```
<cc-pp-config-with>
		<PP-cc-ref>Protection Profile for Missing Things, version 3.6</PP-cc-ref>
</cc-pp-config-with>
```

Every ```<cc-doc-ref>``` tag must take one of the above forms, but it may not take both. 

The _id_ attribute declared in the ```<cc-doc-ref>``` tag must be the name of the directory in the github repo where the XML docs can be reached. For example, _operatingsystem_, _mobile-device_, _mdm_, _mdm-agent_, _vpnclient_, _X509_, and _PSD-KI_.

Valid values for the _doctype_ attribute are: _PP_, _cPP_, _FP_, _AP_, _PP-Module_, and _EM_. 

### Declaring the Conformance Claims section
The Conformance Claims section should defined using the ```<section>``` element:
```xml
  <section title="Conformance Claims" id="sec-unique-id" boilerplate="no">
    or
  <sec:Conformance_Claims  boilerplate="no">
```
The _boilerplate_ attribute should not be necessary. If present, it is ignored.

### The ```<CClaimsInfo>``` Structure
All the information needed to generate a Conformance Claims section is provided by the PP-Author in the ```<CClaimsInfo>``` section.

```xml
<CClaimsInfo 
    cc-version="cc-2022r1"                            <!-- CC Version: cc-2022r1 or cc-31r5   -->
    cc-errata="v1.1"                                  <!-- CC:2022 errata version: v1.0 or v1.1 (optional) -->
    cc-approach="standard"                            <!-- Approach: standard or direct-rationale  -->
    display="no">                                     <!-- Should this info be displayed in the Conformance Claims section? -->
```
The _cc-version_ attribute replaces the ```uses-cc2022``` preference for indicating that the document is using CC:2022 rather than the old CC 3.1. New legal values will be added as revisions to CC:2022 are released.

The _cc-errata_ attribute allows the PP Author to specify the version of the CC:2022 errata that the document conforms to. If specified, the published errata document is automatically referenced in the Conformance Claims section and is added to the Bibliography.

The _cc-approach_ attribute indicates whether the document is using the standard approach or the Direct Rationale approach. Direct Rationale is now fully supported by transforms.

The _display_ attribute can be set to "no" to indicate that the Conformance Claims section should not be auto-generated from the contents of the ```<CClaimsInfo>``` tag.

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
If the current document is a Functional Package, the Part 3 claim is not displayed, although you probably still have to specify it.

### PP Claim
This section lists the PP that the current document is conformant to, and the PPs and PP-Modules and that the document can be in a PP-Configuration with. If there are none, the sub-element must be left empty. Otherwise, each section contains a list of document titles with an element that indicates the type of document listed.
```xml
	<cc-pp-conf/>                                 
	<cc-pp-config-with>
          <PP-cc-ref>
	    <cc-doc-ref id="mobile-device">
		<git>
		  <url>https://github.com/commoncriteria/mobile-device</url>
		  <branch>release-4.0</branch>
		</git>
		<url>https://www.niap-ccevs.org/protectionprofiles/468</url>			
	    </cc-doc-ref>		
          </PP-cc-ref>
	  <Mod-cc-ref>
            <cc-doc-ref id="PSD-AO">
	      	<git>
		  <url>https://github.com/commoncriteria/PSD-AO</url>
		  <branch>main</branch>
		</git>
		<url>https://commoncriteria.github.io/PSD-AO/main/PSD-AO.html</url>			
	    </cc-doc-ref>
	  </Mod-cc-ref>
	</cc-pp-config-with>

```
The above would result in the following text being generated, where each line is a link to the NIAP website:
```
   This PP does not claim conformance to any Protection Profile.

   The following PPs and PP-Modules are allowed to be specified in a PP-Configuration with this PP.
     - Protection Profile for Mobile Device Management, version 4.0
     - PP-Module for Analog Audio Output Devices, version 2.0
```

### Package Claim
This section lists the Functional and Assurance Packages that the document may conform to. Use the ```<FP-cc-ref>``` to refer to Functional Packages, and the ```<AP-cc-ref>``` to refer to Assurance Packages. The _conf_ attribute is used to specify that the type of Package conformance:  "conformant," "augmented," or "tailored." 
```xml
	<cc-pkg-claim>
  	  <FP-cc-ref conf="conformant">
	    <cc-doc-ref id="tls">
		<git>
	  	  <url>https://github.com/commoncriteria/tls</url>
		  <branch>release-2.1</branch>
		</git>
		<url>https://www.niap-ccevs.org/protectionprofiles/519</url>			
	    </cc-doc-ref>		
          </FP-cc-ref>
	  <FP-cc-ref conf="conformant">
            <cc-doc-ref id="X509">
		<git>
		  <url>https://github.com/commoncriteria/X509</url>
		  <branch>release-1.0</branch>
		</git>
		<url>https://www.niap-ccevs.org/protectionprofiles/511</url>			
	    </cc-doc-ref>
          </FP-cc-ref>		
    </cc-pkg-claim>
```
This section automatically generates some boilerplate text as well.
```
   - This PP is Functional Package for TLS Version 2.0 conformant.
   - This PP is Functional Package for X.509 Version 1.0 conformant.
   - This PP does not conform to any assurance packages.

   The functional packages to which the PP conforms may include SFRs that are not mandatory to claim for the sake of
   conformance. An ST that claims one or more of these functional packages may include any non-mandatory SFRs that are 
   appropriate to claim based on the capabilities of the TSF and on any triggers for their inclusion based inherently on
   the SFR selections made.
```

### Evaluation Methods
This is an optional section to be used if the requirement document uses a published Evaluation Methods document for some or 
all of its evaluation activities. This tag also supports ```<cc-doc-ref>```, but as there are no EM documents in NIAP or github, you should use straight text to claim these.
```
   <cc-eval-methods>
	<EM-cc-ref>Name of document</EM-cc-ref>
                         .
                         .
   </cc-eval-methods>
```
Eventually this element will be expanded to allow the complete specification of the Evaluation Methods document rather than just the textual name. 

### Additional Information
The final optional section allows for document-specific information to be added to the end of the Conformance Claims section.
```
   <cc-claims-addnl-info>
	All security requirements in these claimed functional packages are intended to satisfy 
	the O.PROTECTED_COMMS TOE security objective of this PP.
   </cc-claims-addnl-info>
</CClaimsInfo>	

```

### The Old Way: Left here for historical reasons only
 
For the old ways, and for more detail on specific aspects of Conformance Claims, see:
* [Conformance Claims Section for PPs: ](https://github.com/commoncriteria/pp-template/wiki/Conformance-Claims-Section)
* [Conformance Claims Section for PP-Modules: ](https://github.com/commoncriteria/pp-template/wiki/Conformance-Claims-for-PP%E2%80%90Modules)
* [Conformance Claims Section for FPs: ](https://github.com/commoncriteria/pp-template/wiki/Conformance-Claims-for-Functional-Packages)

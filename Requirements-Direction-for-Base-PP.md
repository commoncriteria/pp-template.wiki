30 January 2024

PP-Modules must declare at least one Base PP for them to be in a configuration with. For some reason, this is called a "Security Functional Requirements Direction." The structure in XML is as follows:

* Base-PP Declaration and Reference (```<base-pp>```, ```<git>```, ```<url>```, and ```<branch>```)
* * SFR Direction (```<sec-func-req-dir>```)
* * Modified SFRs (```<modified-sfrs>```)
* * Additional SFRs (```<additional-sfrs>```)
* * Consistency of TOE Type (```<con-toe>```)
* * Consistency of Security Problem Definition (```<con-sec-prob>```)
* * Consistency of Objectives (```<con-obj>```)
* * Consistency of Operational Environment Objectives (```<con-op-en>```)
* * Consistency of Requirements (```<con-mod>```)

### Base PP Declaration and Reference
Base PPs are declared using the ```<base-pp>``` element. The published documents are referenced using the ```<url>``` and ```<branch>``` tags as follows:
```xml
    <base-pp id="bpp-mdf"                                                # unique ID within this document
             name="Protection Profile for Mobile Device Fundamentals"    # Full name of Base PP
             short="mdf"                                                 # short name of Base PP
             product="Mobile Device"                                     # Base PP Product
             version="3.3">                                              # Base PP version

      # Reference to Github repo of Base PP. 
      # If there is none, then this is omitted
      <git>
	<url>https://github.com/commoncriteria/mobile-device</url>       # URL of base PP github repo 
	<branch>release-3.3</branch>                                     # Github branch of release version 
      </git>

      # URL of Base PP on the NIAP website
      <url>https://www.niap-ccevs.org/Profile/Info.cfm?PPID=417&amp;id=417</url>
```

### Security Functional Requirements Direction
The contents of the ```<sec-func-req-dir>``` tag appears under the "Direction" heading for the Base PP.
```xml
  <sec-func-req-dir>
      In a PP-Configuration that includes the MDF PP, the VPN client is expected to rely on some of the
      security functions implemented by the OS as a whole and evaluated against the Base-PP.
      In this case, the following sections describe any modifications that the ST author must make to the SFRs
      defined in the Base-PP in addition to what is mandated by section 5.5.
  </sec-func-req-dir>	
```

### Modified SFRs
The Modified SFRs section contains SFRs that appear in the Base PP, but are modified when the Base PP is in a configuration with the PP-Module. Ideally, each SFR should be fully reproduced in this section. It is, however, possible to write abbreviated SFRs that discuss only the differences. 

Unlike in PPs, Sections are not automatically generated for Families for Modified SFRs. So these must be manually generated:
```xml
    <modified-sfrs>
       <section title="Identification and Authentication (FIA)" id="md-m-fia">    
          # Modified SFRs from the FIA Family
       </section>
       <section title="Security Management (FMT)" id="md-m-fmt">    
          # Modified SFRs from the FMT Family
       </section>
            .
            .
    </modified-sfrs>
```
It's particularly important to make sure the _id_ attributes for these sections and SFRs are unique in the document, since there is likely to be more than one instance of each Family in the document.

Since these SFRs already appear in the Base PP, there is no need to provide ECD information for extended components.

Currently, the Modified SFRs section does not support audit events. You can attach audit events to the SFRs, but they will not be displayed anywhere.

If there are no Modified SFRs for a Base PP, use an empty ```<modified-sfrs/>``` tag.

See also, [Components](https://github.com/commoncriteria/pp-template/wiki/Components)

### Additional SFRs
An SFR should be classified as "additional" if the requirement applies when the Base PP is in a configuration with the PP-Module, yet that exact requirement does not apply all Base PPs that the PP-Module may be in a configuration with. If the same requirement applies to all Base PPs, then it should be in the TOE Requirements section.

By default, all SFRs in the "Additional SFRs" section are considered mandatory. But if a requirement should be "optional" or something else, simply set the _status_ attribute of the ```<f-component>``` to the appropriate value. In the published document, the SFR will still appear in the Additional SFRs section, but it will have a heading indicating that it is optional, selection-based, or whatever.

For additional guidance on classifying SFRs, see
[here](https://github.com/commoncriteria/pp-template/wiki/Classifying-SFRs-as-Mandatory,-Selection%E2%80%90based,-etc.) and
[here](https://github.com/commoncriteria/pp-template/wiki/Optional,-Objective,-and-Implementation%E2%80%90Dependent-SFRs)

The Additional SFRs section is constructed the same as the Modified SFRs section, with a couple of exceptions. First, this section supports having an Audit Table, but it must be manually included in the XML. Second, Additional SFRs can be extended components, so the appropriate Family Behaviors and ECD information should be included with the Families and Components. 
```xml
    <additional-sfrs>
	<!-- Audit table for Additional SFRs -->
        <section id="sec-at-os-addnl" title="Auditable Events for GPOS Additional SFRs">
        	<audit-table id="at-os-addnl" table="tab-at-os-addnl" title="Auditable Events for GPOS Additional SFRs"/>
        </section>	

        <section title="Cryptographic Support (FCS)" id="os-a-fcs">
          <ext-comp-def title="Cryptographic Key Management" fam-id="FCS_CKM_EXT">
            <fam-behavior>Components in this family describe requirements for key management functionality such as key
		storage and destruction.</fam-behavior>
            </ext-comp-def>
          # Additional SFRs from the FCS Family
        </section>

        <section title="Security Management (FMT)" id="os-m-fmt">    
          # Additional SFRs from the FMT Family
        </section>
            .
            .
    </additional-sfrs>
```
If there are no Additional SFRs for a Base PP, use an empty ```<additional-sfrs/>``` tag.

See [Components](https://github.com/commoncriteria/pp-template/wiki/Components) and [Classes and Familiies](https://github.com/commoncriteria/pp-template/wiki/SFR-Classes-and-Families)

### Consistency of TOE Type

	  <!-- 6.2 MDF PP Base -->
	  <!-- 6.2.1 Consistency of TOE Type -->
      <con-toe>If this PP-Module is used to extend the MDF PP, the TOE type for the overall TOE is still a mobile device.
		The TOE boundary is simply extended to include VPN client functionality that is built in to the device’s
		software so that additional security functionality is claimed within the scope of the TOE.  </con-toe>

### Consistency of Security Problem Definition
	  <!-- 6.2.2 Consistency of Security Problem Description -->
      <con-sec-prob>The threats and assumptions defined by this PP-Module (see sections 3.1 and 3.2) supplement those
		defined in the MDF PP as follows: </con-sec-prob>

### Consistency of Objectives
      <con-obj>The security objectives defined by this PP-Module (see sections 4.1 and 4.2) supplement those defined
		in the MDF PP as follows:</con-obj>		

### Consistency of Operational Environment Objectives
      <con-op-en></con-op-en>

### Consistency of Requirements (```<con-mod>```)

	  <!-- 6.2.2 Consistency of Security Problem Description -->
      <con-mod ref="T.UNAUTHORIZED_ACCESS">The threat of an attacker gaining access to a network interface or data
		that is transmitted over it is consistent with the T.NETWORK and T.EAVESDROP threats in the MDF PP.</con-mod>
      <con-mod ref="T.TSF_CONFIGURATION">The threat of a misconfigured VPN client is consistent with the
		T.NETWORK and T.EAVESDROP threats in the MDF PP because failure to mitigate against misconfiguration makes these threats more significant.</con-mod>
      <con-mod ref="T.USER_DATA_REUSE">Inadvertent disclosure of user data to an unauthorized recipient is
		consistent with the T.EAVESDROP threat in the MDF PP.</con-mod>
      <con-mod ref="T.TSF_FAILURE">A failure of TSF functionality could compromise the local system, which is
		consistent with the T.FLAWAPP threat in the MDF PP.</con-mod>
      <con-mod ref="A.NO_TOE_BYPASS">The A.NO_TOE_BYPASS assumption assumes that the OE is configured in such a manner that the only network route
		to the protected network is through the TOE. This does not conflict with
		the MDF PP because the MDF PP makes no assumptions about the
		network architecture in which the TOE is deployed.</con-mod>
      <con-mod ref="A.PHYSICAL">The MDF PP includes the A.NOTIFY and A.PRECAUTION assumptions to
		mitigate the risk of physical theft of the TOE. This is consistent with the
		A.PHYSICAL assumption in this PP-Module because the MDF PP includes
		reasonable assumptions about the physical security of the TOE.</con-mod>
      <con-mod ref="A.TRUSTED_CONFIG">This assumption is consistent with the MDF PP because the MDF PP
		includes the A.CONFIG assumption which assumes that all security functions are appropriately configured.</con-mod>
		
	  <!-- 6.2.3 Consistency of Objectives -->
      <con-mod ref="O.AUTHENTICATION">This objective is consistent with the O.AUTH objective of the MDF PP, which also expects that trusted remote channels will enforce
		authentication of remote endpoints.</con-mod>
      <con-mod ref="O.CRYPTOGRAPHIC_FUNCTIONS">This objective is consistent with the O.COMMS objective of the
		MDF PP, which also expects that secure cryptographic functions are used to implement trusted communications.</con-mod>
      <con-mod ref="O.KNOWN_STATE">This objective is consistent with the O.INTEGRITY objective of the
		MDF PP, which expects a conformant TOE to implement measures to maintain its own integrity.</con-mod>
      <con-mod ref="O.NONDISCLOSURE">This objective is consistent with the O.STORAGE objective of the
		MDF PP, which ensures that sensitive data is not disclosed without authorization.</con-mod>
      <con-mod ref="OE.NO_TOE_BYPASS">This objective addresses behavior that is out of scope of the MDF PP
		and does not define an environment that an MDF TOE is incapable of existing in.</con-mod>
      <con-mod ref="OE.PHYSICAL">The operational environment of a mobile device cannot guarantee
		physical security, but the OE.PRECAUTION objective in the MDF PP
		ensures that an appropriate level of physical security is provided.</con-mod>
      <con-mod ref="OE.TRUSTED_CONFIG">The expectation of trusted configuration is consistent with
		OE.CONFIG in the MDF PP.</con-mod>
	  
	  <!-- 6.2.4 Consistency of Requirements -->
	  <!-- This PP-Module identifies several SFRs from the MDF PP that are needed to support VPN client
		functionality. This is considered to be consistent because the functionality provided by the mobile
		device is being used for its intended purpose. The PP-Module also identifies a number of modified SFRs
		from the MDF PP as well as new SFRs that are used entirely to provide VPN client functionality. The
		rationale for why this does not conflict with SFRs defined by the MDF PP are as follows: -->

      <con-mod ref="md-fcs-ckm-1">The ST author is instructed to make specific selections at minimum to
		address VPN client requirements; the SFR behavior itself is unmodified.</con-mod>
      <con-mod ref="md-fcs-ckm-2-1">The ST author is instructed to make specific selections at minimum to
		address VPN client requirements; the SFR behavior itself is unmodified.</con-mod>
      <con-mod ref="md-fcs-cop-1-1">The ST author is instructed to make specific selections at minimum to
		address VPN client requirements; the SFR behavior itself is unmodified.</con-mod>
      <con-mod ref="md-fia-x509-ext-2">This PP-Module adds IPsec as a new trusted protocol where x.509
		certificate authentication is used.</con-mod>
      <con-mod ref="md-ftp-itc-ext-1">This PP-Module adds IPsec as a new protocol that is used to implement
		trusted channels.</con-mod>

      
		
	<con-mod ref="fcs-ckm-1-vpn">This SFR defines the method of key generation for IKE peer authentication,
		which is a function that does not interfere with the functionality defined in
		the MDF PP.</con-mod>
      <con-mod ref="fcs-ipsec-ext-1">This SFR defines the VPN client’s IPsec implementation, which is added
		functionality that does not interfere with the MDF functions.</con-mod>
      <con-mod ref="fdp-rip-2">The requirement to protect against re-use of residual data is a property of
		the VPN client behavior and does not impact the MDF functionality.</con-mod>
      <con-mod ref="fmt-smf-1-vpn">The ability to configure the VPN client behavior does not affect whether the
		MDF as a whole can perform its security functions.</con-mod>
      <con-mod ref="fpt-tst-ext-1-vpn">Self-testing of the VPN client functionality does not impact the ability of the
		MDF to perform its security functions</con-mod>
		
      <con-mod ref="fau-gen-1-vpn">Audit records generated by the VPN client do not interfere with MDF
		functionality. The possibility of the underlying MDF platform generating
		audit records is consistent with the MDF PP, which already contains
		FAU_GEN.1.</con-mod>
      <con-mod ref="fau-sel-1-vpn">The ability to suppress the generation of certain VPN client audit records
		does not interfere with MDM functionality. The MDF PP already contains
		FAU_SEL.1 as an objective SFR which means that this functionality does not
		conflict with the expected behavior of a mobile device.</con-mod>
      <con-mod ref="fdp-vpn-ext-1">The ability of the VPN client to prevent split tunneling of IPsec traffic
        requires it to have hooks into lower-level mobile device behavior, but there
        are no requirements in the MDF PP that would prevent this functionality
        from being supported.</con-mod>
		
      <con-mod ref="fia-bma-ext-1">This SFR relates to biometric authentication, which does not conflict with the MDF PP because it may be a function offered by the 
        part of the TOE described by the MDF PP.</con-mod>
      <con-mod ref="fpf-mfa-ext-1">This SFR relates specifically to the handling of traffic that is used for the
        establishment of IPsec connections.</con-mod>
      
      <con-mod ref="fcs-eap-ext-1">This SFR defines an additional cryptographic protocol that is beyond the scope of those defined in the MDF PP but
	      does not prevent any MDF PP functionality
        from being implemented.</con-mod>
      
      <con-mod ref="fia-psk-ext-1">This SFR defines the use of pre-shared keys, which is behavior that only
        relates to the establishment of IPsec connections.</con-mod>
      <con-mod ref="fia-psk-ext-2">This SFR relates to use of pre-shared keys, which is behavior that only
        applies to the establishment of IPsec connections.</con-mod>
      <con-mod ref="fia-psk-ext-3">This SFR relates to use of pre-shared keys, which is behavior that only
        applies to the establishment of IPsec connections.</con-mod>
      <con-mod ref="fia-psk-ext-4">This SFR relates to use of pre-shared keys, which is behavior that only
        applies to the establishment of IPsec connections.</con-mod>
      <con-mod ref="fia-psk-ext-5">This SFR relates to use of pre-shared keys, which is behavior that only
        applies to the establishment of IPsec connections.</con-mod>


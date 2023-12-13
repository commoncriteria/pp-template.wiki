13 December 2023

Within the Security Functional Requirements section of a PP, each SFR Class 

```xml
      <sec:man_ffw title="Firewall (FFW)">
        <class-description>Firewall functionality involves selective processing of network traffic such that the traffic is routed or discarded based on some notion of whether the traffic is valid. 
          Requirements in this class define capabilities for these processing functions.
        </class-description>        
        <ext-comp-class class="Firewall (FFW)">
          <description/>
        </ext-comp-class>
        <ext-comp-def title="Traffic Filtering" fam-id="FFW_ACL_EXT">
          <fam-behavior>
            This family defines requirements for controlling traffic filtering, including the use of stateful traffic filtering on protocols and ports.</fam-behavior> 
        </ext-comp-def>
```



```xml
	<section id="fcs" title="Class: Cryptographic Support (FCS)">
		
	    <ext-comp-def title="Cryptographic Key Management" fam-id="FCS_CKM_EXT">
			<fam-behavior>This family defines requirements for management of cryptographic keys.
				FCS_CKM_EXT.4 is necessary because FCS_CKM.4 does not include a requirement for the timing of 
				key destruction.
				FCS_CKM_EXT.5 is necessary to express requirements for key derivation, which are missing from Part 2. 
				</fam-behavior>
		</ext-comp-def>
		<ext-comp-def title="Entropy for Virtual Machines" fam-id="FCS_ENT_EXT">
			<fam-behavior>This family defines requirements for availability of entropy data
				generated or collected by the TSF.</fam-behavior>
		</ext-comp-def>
	 	<ext-comp-def title="HTTPS Protocol" fam-id="FCS_HTTPS_EXT">
			<fam-behavior>This family defines requirements for protecting HTTP communications between the TOE and
				an external IT entity.
			</fam-behavior>
		</ext-comp-def>
		<ext-comp-def title="IPsec Protocol" fam-id="FCS_IPSEC_EXT">
			<fam-behavior>This family defines requirements for protecting communications using IPsec.</fam-behavior>
		</ext-comp-def>
	   	<ext-comp-def title="Cryptographic Operation (Random Bit Generation)" fam-id="FCS_RBG_EXT">
			<fam-behavior>This family defines requirements for random bit/number generation.</fam-behavior>
		</ext-comp-def>
	   	<ext-comp-def title="Cryptographic Salt Generation" fam-id="FCS_SLT_EXT">
			<fam-behavior>This family defines requirements for cryptographic salt generation.</fam-behavior>
		</ext-comp-def>
	   	<ext-comp-def title="Cryptographic Key Storage" fam-id="FCS_STG_EXT">
			<fam-behavior>This family defines requirements for ensuring the protection of keys and secrets.</fam-behavior>
		</ext-comp-def>
```
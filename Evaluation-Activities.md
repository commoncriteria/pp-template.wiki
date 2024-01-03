3 January 2024

All Components (and some Elements) have Evaluation Activities associated with them. In XML, EAs are specified within ```<aactivity>``` elements. A typical EA section is structured like this:

```xml
    <aactivity>
	<TSS>
		The evaluator shall examine the TSS to determine...<h:p/>
	</TSS>
	<Guidance>
		The evaluator shall examine the Operational Guidance determine...<h:p/>
	</Guidance>	
	<KMD>
		The evaluator shall examine the Key Management Description to determine...<h:p/>
	</KMD>
	<Tests>
		The evaluator shall perform the following tests...
	</Tests>
    </aactivity>
```

### TSS
ASE_TSS.1 Requires that the developer provide a TOE Summary Specification (TSS) that describes how the TOE meets each SFR. Other SARs require that the TSS describe how the TOE protects itself against interference, logical tampering, and bypass.

Since the SARs already require that the TSS describe how the TOE meets all the requirements, this activity should be used only to point out specific aspects of the requirement that must be documented in the the TSS.

The language of this activity should read something like: 

> The evaluator shall examine the TSS to determine...

If there are no additional TSS activities, something like the following language should be used:

> There are no TSS evaluation activities for this component/element beyond what is specified in ASE_TSS.1 and ASE_TSS.2.

### Guidance


### KMD
The TSS contains information that goes into the Assurance Activity Report (AAR) AAR and is published with the product certification. Some evaluations include a supplemental document called the Key Management Description (KMD). The KMD is proprietary, so information in the KMD is not published when the product is certified.


``````


```There are no KMD evaluation activities for this SFR.```


AGD_OPE.1 
AGD_OPE.1.1C
The operational user guidance shall describe, for each user role, the user-accessible
functions and privileges that should be controlled in a secure processing environment,
including appropriate warnings.

AGD_OPE.1.2C
The operational user guidance shall describe, for each user role, how to use the available
interfaces provided by the TOE in a secure manner.
AGD_OPE.1.3C
The operational user guidance shall describe, for each user role, the available functions
and interfaces, in particular all security parameters under the control of the user,
indicating secure values as appropriate.
AGD_OPE.1.4C
The operational user guidance shall, for each user role, clearly present each type of
security-relevant event relative to the user-accessible functions that need to be
performed, including changing the security characteristics of entities under the control of
the TSF.
AGD_OPE.1.5C
The operational user guidance shall identify all possible modes of operation of the TOE
(including operation following failure or operational error), their consequences and
implications for maintaining secure operation.
AGD_OPE.1.6C
The operational user guidance shall, for each user role, describe the security controls to
be followed in order to fulfil the security objectives for the operational environment as
described in the ST.

```There are no Guidance evaluation activities for this SFR beyond what is specified in AGD_OPE.1.```

### Tests
The goal of testing is to determine the whether the TOE behaves as described in the ST and as
specified in the evaluation evidence (described in the ADV class).

For NIAP PPs, all testing is Independent testing as required by ATE_IND.1. Developer testing is not addressed in NIAP PPs.

All testing is based on ATE_IND.1.2E, which states:

> The evaluator shall test a subset of the TSF to confirm that the TSF operates as specified.

For more on Testing, see Testing.

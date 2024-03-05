5 March 2024

Direct Rationale is an "approach" to protection profiles that eschews Security Objectives. Rather than mapping Threats to Objectives and Objectives to SFRs, in Direct Rationale PPs, Threats are mapped directly to SFRs.

So, for Direct Rationale PPs, the Security Problem Definition contains Threats, Assumptions, and Operational Security Policies as before. There is still a Security Objectives section, but it contains only Security Objectives for the Operational Environment and the Security Objectives Rationale. The Rationale documents the mappings between Assumptions or OSPs and the Security Objectives for the Operational Environment.

The Threats to SFR mapping appears in the [Security Functional Requirements Rationale](https://github.com/commoncriteria/pp-template/wiki/Security-Requirements-Rationale) section after the SFRs.

### Specifying a Document as Direct Rationale
The only way to indicate that a document is Direct Rationale is to set the _cc-approach_ attribute of the ```<CClaimsInfo>``` element.

See [Conformance Claims 2024](https://github.com/commoncriteria/pp-template/wiki/Conformance-Claims-2024).

### Mapping Threats to SFRs
This 
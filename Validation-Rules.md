10 January 2024

Validation Rules are a new construct designed to help automate the validation of a Security Target. Rules allows a PP Author to make selections dependent on each other. For example, if a protocol is selected that required AES-CBC-256, then a Rule can be written to ensure that AES-CBC-256 is selected in FCS_COP.1 if that protocol is selected elsewhere.

There are two ways that Rules can be used. They can be written into a PP and enforced as a ST is developed in an ST Authoring Tool. They can also be maintained as a separate file and applied by a validator after the ST is complete. Here we are concerned only with Rules that are written into PPs.

### In Published Documents
In a PP, Rules are attached to Elements. But since they are not a part of the Common Criteria, in published PPs, Rules appear in of Application Notes. They may also appear in an automatically generated appendix.

Rules appear in the Application Note of all SFRs that are referenced by the Rule. Generally, the PP Author attaches the Rule to an Element that includes a Selection that is refenced in the Rule. If the Rule also references a selection in another SFR, then in the published document, the Rule appears in the App Note for both SFRs.

In Application Notes, Rules appear as a list under each SFR that is referenced by the Rule. Under a heading of "Validation Guidelines." The below example shows a set of Rules in the Keyed Hash SFR that ensures that the corresponding selections are made in the Hash SFR.

![Example of a Rules in an AppNote](https://github.com/commoncriteria/pp-template/blob/master/wiki-images/Rules-in-SFR.bmp)

If the PP includes a Validation Guidelines Appendix, the Rules are automatically presented there as well:

![Example of a Rules in an Appendix](https://github.com/commoncriteria/pp-template/blob/master/wiki-images/Rules-in-Appdx.bmp)


They also appear in an Appendix if there is one with the title of e.g.
```
   <appendix id="appdx-rules" title="Validation Guidelines"/>
```

### Writing Rules
Rules should appear at the end of an ```<f-element>``` element, just after the ```<aactivity>``` element, though they can probably appear just about anywhere in a PP.

A simple rule:
```xml
	<rule id="keyedhash-alg-match-sha-256">
	  <description>If "<h:i><xref to="sel-hmac-sha-256"/></h:i>" is selected in FCS_COP.1/KeyedHash then "<h:i><xref to="sel-hash-sha-256"/></h:i>" 
				must be selected in FCS_COP.1/Hash.</description>
	  <if><ref-id>sel-hmac-sha-256</ref-id></if><then><ref-id>sel-hash-sha-256</ref-id></then>
        </rule>
```

```xml
	<rule id="rule-ipsec-included-ude">
	   <description>If the TOE implements IPSec then "<h:i><xref to="sel-ude-aes-cbc"/></h:i>," "<h:i><xref to="sel-ude-aes-gcm"/></h:i>,"
		"<h:i><xref to="sel-ude-keysize-128"/></h:i>," and "<h:i><xref to="sel-ude-keysize-256"/></h:i>" must be selected in FCS_COP.1/UDE.
	   </description>
	   <if><ref-id>sel-itc-ipsec</ref-id></if>
		<then><and><ref-id>sel-ude-aes-cbc</ref-id><ref-id>sel-ude-aes-gcm</ref-id>
	  		   <ref-id>sel-ude-keysize-128</ref-id>
			   <ref-id>sel-ude-keysize-256</ref-id></and>
		</then>							
	</rule>
```

```xml
	<rule id="rule-mf-dir-based">
  	   <description>If <h:i>"directory-based"</h:i> is selected anywhere in FIA_UAU.5.1 then 
		"<h:i>Ability to configure name/address of directory server to bind with</h:i>" must be selected in the Client or Server module 
		management function table.</description>
	   <if><or><ref-id>sel-uau-x509-dirbased</ref-id><ref-id>sel-uau-ssh-dirbased</ref-id><ref-id>sel-uau-pwd-dirbased</ref-id></or></if>
	   <then><doc ref="server-virt"><ref-id>sel-mf-dir-server</ref-id></doc></then>
        </rule>
```
```xml
	<rule id="rule-admin-action-cert-validity">
	   <description>If "<h:i><xref to="sel-x509-adminset"/></h:i>" is selected then 
		"<h:i>Ability to configure action taken if unable to determine the validity of a certificate</h:i>" in the Client or Server module 
		management function table must also be selected.</description>
	   <if><ref-id>sel-x509-adminset</ref-id></if>
	   <then><or>
		<doc ref="client-virt"><ref-id>sel-mf-cert-no-validity-action</ref-id></doc>
		<doc ref="server-virt"><ref-id>sel-mf-cert-no-validity-action</ref-id></doc></or></then>
        </rule>
```

If there 

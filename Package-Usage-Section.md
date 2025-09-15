15 September 2025

Sometimes there are restrictions imposed on selections within Functional Packages when the FPs are claimed by PPs or PP-Modules. These are generally specified using words within App Notes or introductory text within the PP or PP-Module, but this method does not support automation.

This is my proposal:

Create an optional section in the Introduction similar to the Use Cases Section that contains some introductory text (possibly boilerplate)

```
<package-usage-list>
  <package-usage ref="pkg-id">               <!-- pkg-id is from the include-pkg tag -->
    <usage id="usage-id" title="Title for Usage">    <!-- One or more usages -->
      <depends on="id-of-something"/>                <!-- optional dependencies for the usage. Package inclusion is assumed. -->
      <description>
         Words describing the usage.
      </description>
      <config>
         The configuration for the usage. This will use the same nechanism as use cases.
      </config>
    </usage>
       .
       .
  </package-usage>
</package-usage-list>
```

We can push out the description for each usage in the Package Usage Section. We could also publish the details of the configuration, either in an appendix as is the case with use cases, or in the Section. I would rather not create another appendix (and am thinking about getting rid of the Use Case appendix). I guess it depends on how complicated the usage configurations can get.

The schema:
```
<define name="package-usage-list-pat">
  <element name="package-usage-list">
    <oneOrMore>
      <element name="package-usage">
        <ref name="ref-id"/>
        <oneOrMore>
          <ref name="usage-pat"/>
        </oneOrMore>
    </oneOrMore>
  </element>
</define>

<define name="usage-pat">
  <element name="usage">
    <ref name="id-attr"/>
    <ref name="title-attr"/>
    <optional><ref name="depends-pat"/></optional>
    <ref name="description"/>
    <ref name="config"/>
  </element>
</define>
```

Let's work some examples: (the ids in the below are all made up, the real ones need to be substituted)

```
<package-usage-list>
  <package-usage ref="pkg-x509">                          <!-- pkg-id is from the include-pkg tag -->
```

FIA_XCU_EXT.1.1 – both “verify” and “assert” must be selected because the TOE is required to implement cryptographic protocols that validate peer certificates, and because it is required to support TLS mutual auth as a client it must also be able to assert its identity to a peer.

```
    <usage id="usage-x509-peercertval" title="Peer Certificate Validation Required in FIA_XCU.1.1">    <!-- One or more usages -->
      <description>
         In FIA_XCU_EXT.1.1, both “verify” and “assert” must be selected because the TOE is required to implement cryptographic
         protocols that validate peer certificates, and because it is required to support TLS mutual auth as a client it must also
         be able to assert its identity to a peer.
      </description>
      <config>
          <ref-id>sel-fia-xcu-1-verify</ref-id>   <!-- Note these are external to this document, they are ids in the FP -->
          <ref-id>sel-fia-xcu-1-assert</ref-id>   <!-- But no need to use extern-doc as this is already in the include-pkg ref'd above -->
      </config>
    </usage>
```

FIA_X509_EXT.1.3 – the “invoke platform-provided functionality” selection should not be chosen because the entire mobile device is the TOE and there is no ‘platform’ in the OE. Additionally, there are several revocation methods that are permitted by the FP that we want to prohibit the selection of, and only limit the allowable selections to OCSP and CNSA CRL.

```
    <usage id="usage-x509-revocation" title="Limitations on Revocation Methods in FIA_X509_EXT.1.3">    <!-- One or more usages -->
      <description>
         In, FIA_X509_EXT.1.3, the “invoke platform-provided functionality” selection should not be chosen because the entire mobile
         device is the TOE and there is no ‘platform’ in the OE. Additionally, there are several revocation methods that are permitted 
         by the FP that we want to prohibit the selection of, and only limit the allowable selections to OCSP and CNSA CRL.
      </description>
      <config>
          <ref-id>sel-fia-x509-ext-1-3-implfunc</ref-id> 
          <not><ref-id>sel-fia-x509-ext-1-3-platfunc</ref-id></not> 
          <not><ref-id>sel-fia-x509-ext-1-3-revocRFC</ref-id></not>
          <not><ref-id>sel-fia-x509-ext-1-3-valper</ref-id></not>
          <not><ref-id>sel-fia-x509-ext-1-3-adminnote</ref-id></not>
          <not><ref-id>sel-fia-x509-ext-1-3-dirassoc</ref-id></not>
      </config>
    </usage>
```

FIA_X509_EXT.1.4 – the “invoke platform-provided functionality” selection should not be chosen for the same reason as above, and the “not obtain revocation status information…” should also not be chosen because the TSF is expected to always support revocation checking. For the second selection, if a network connection is used, we want to prohibit the “assignment: other” selection because only CRL/OCSP should be used (not sure if “CA” should be left in if that is ever considered to have a CRL distribution point or OCSP responder as part of it), and I believe we want to prohibit the use of a local source for revocation checking (unless cached CRLs are to be permitted, but I didn’t see that explicitly called out in the previous MDF PP).

```
    <usage id="usage-x509-revocationstatus" title="Limitations on Revocation Status in FIA_X509_EXT.1.4">    <!-- One or more usages -->
      <description>
        In FIA_X509_EXT.1.4, the “invoke platform-provided functionality” selection should not be chosen for the same reason as above,
        and the “not obtain revocation status information…” should also not be chosen because the TSF is expected to always support revocation 
        checking. For the second selection, if a network connection is used, we want to prohibit the “assignment: other” selection because 
        only CRL/OCSP should be used (not sure if “CA” should be left in if that is ever considered to have a CRL distribution point or OCSP
        responder as part of it), and I believe we want to prohibit the use of a local source for revocation checking (unless cached CRLs
        are to be permitted, but I didn’t see that explicitly called out in the previous MDF PP).      
      </description>
      <config>
          <ref-id>sel-fia-x509-ext-1-4-implfunc</ref-id> 
          <not><ref-id>sel-fia-x509-ext-1-4-platfunc</ref-id></not>
          <not><ref-id>sel-fia-x509-ext-1-4-notobtain</ref-id></not>
          <not><ref-id>sel-fia-x509-ext-1-4-altsrcs</ref-id></not>
          <not><ref-id>sel-fia-x509-ext-1-4-local</ref-id></not>
      </config>
    </usage>
```

FIA_XCU_EXT.2.1 – For the first selection, the TSF presumably obtains certificates for its own use by requesting them from an external CA, as the TOE itself does not have an embedded CA that it would either request or allow itself to obtain. For the selection involving supported protocols, we expect to make TLS mandatory, and we expect to mandate completing the assignment with HTTPS (at minimum); DTLS and IPsec/IKE remain optionally selectable, and SMIME and SSH are not claimed. And then in the second selection, we would eliminate selections for administrator and user authentication but add a selection for “code signing for mobile applications” which we could fill the assignment out with (but at least in the current version of the MDF PP this is still selectable and not mandated, but we need a way to communicate to the reader that filling out the assignment with this is an option, especially because this being chosen is a trigger for a sel-based SFR, which adds a whole other complication).

```
    <usage id="usage-x509-obtain" title="Limitations on Obtaining Certificates in FIA_XCU_EXT.2.1">    <!-- One or more usages -->
      <description>
        In FIA_XCU_EXT.2.1, For the first selection, the TSF presumably obtains certificates for its own use by requesting them from an external
        CA, as the TOE itself does not have an embedded CA that it would either request or allow itself to obtain. For the selection involving
        supported protocols, we expect to make TLS mandatory, and we expect to mandate completing the assignment with HTTPS (at minimum); DTLS
        and IPsec/IKE remain optionally selectable, and SMIME and SSH are not claimed. And then in the second selection, we would eliminate
        selections for administrator and user authentication but add a selection for “code signing for mobile applications” which we could fill
        the assignment out with (but at least in the current version of the MDF PP this is still selectable and not mandated, but we need a way
        to communicate to the reader that filling out the assignment with this is an option, especially because this being chosen is a trigger for
        a sel-based SFR, which adds a whole other complication).
      </description>
      <config>
          <ref-id>sel-fia-xcu-ext-2-1-reqcerts</ref-id> 
          <ref-id>sel-fia-xcu-ext-2-1-externalCA</ref-id> 
          <not><ref-id>sel-fia-xcu-ext-2-1-embedded</ref-id></not>
          <not><ref-id>sel-fia-xcu-ext-2-1-obtembedded</ref-id></not>
          <ref-id>sel-fia-xcu-ext-2-1-forTLS</ref-id>
          <not><ref-id>sel-fia-xcu-ext-2-1-forSMIME</ref-id></not>
          <not><ref-id>sel-fia-xcu-ext-2-1-forSSII</ref-id></not>
          <ref-id>sel-fia-xcu-ext-2-1-forAsgnd</ref-id>                                    <!-- req to select below asgn -->
          <set><ref-id>asn-fia-xcu-ext-2-1-for</ref-id><value>HTTPS</value></set>     <!-- can there be other assignments ?? I think so. -->
          <not><ref-id>sel-fia-xcu-ext-2-1-admauth</ref-id></not>
          <not><ref-id>sel-fia-xcu-ext-2-1-usrauth</ref-id></not>
          <set><ref-id>asn-fia-xcu-ext-2-1-auth</ref-id><value>code signing for mobile applications</value></set>  <!-- not req to select -->
 
      </config>
    </usage>
```
 
Do we need a way to express that the assignment must be filled out as so, and it must be selected, and no other assignments are allowed?

or

Do we need a way to express that the assignment must be filled out as so, but it need not be selected, but no other assignments are allowed?

or 

all the other combinations.

What about allowing several specific assignment values? Or a range of assignment values. What about requiring a selection be available, but others are also allowed (non-exclusive).

```
  </package-usage>
</package-usage-list>
```



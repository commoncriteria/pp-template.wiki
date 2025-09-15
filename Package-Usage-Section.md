15 September 2025

Sometimes there are restrictions imposed on selections within Functional Packages when the FPs are claimed by PPs or PP-Modules. These are generally specified using words within App Notes or introductory text within the PP or PP-Module, but this method does not support automation.

This is my proposal:

Create an optional section in the Introduction similar to the Use Cases Section that contains some introductory text (possibly boilerplate)

```
<package-usage-list>
  <package-usage id="id-for-this-usage" ref="pkg-id">       <!-- pkg-id is from the include-pkg tag -->
    <depends on="id-of-something"/>                <!-- optional dependencies for the usage. Package inclusion is assumed. -->
    <usage id="usage-id" title="Title for Usage">    <!-- One or more usages -->
      <description>
         Words describing the usage.
      </description>
      <config>
         The configuration for the usage. This will use the same nechanism as use cases.
      </config>
    </usage>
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
        <ref name="id-attr"/>
        <ref name="ref-id"/>
        <optional><ref name="depends-pat"/></optional>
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
    <ref name="description"/>
    <ref name="config"/>
  </element>
</define>
```

Let's work some examples:

FIA_XCU_EXT.1.1 – both “verify” and “assert” must be selected because the TOE is required to implement cryptographic protocols that validate peer certificates, and because it is required to support TLS mutual auth as a client it must also be able to assert its identity to a peer.

```
<package-usage-list>
  <package-usage id="id-for-this-usage" ref="pkg-x509">       <!-- pkg-id is from the include-pkg tag -->
    <usage id="usage-id" title="Peer Certificate Validation Required">    <!-- One or more usages -->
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
  </package-usage>
</package-usage-list>

```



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

Let's work an example:
```


```



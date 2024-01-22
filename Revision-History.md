Updated 24 January 2024

# Revision History

The revision history for the document. It is displayed on the page(s) in between the title page and the Table of Contents.
It consists of one of more ```<entry>``` elements within a ```<Revision History>``` tag. There should be an entry for each release of the document. They will appear in the published document in the same order that they appear in the XML. An entry for the current release should be included.

```xml
<RevisionHistory>
    <entry>
      <version>1.0</version>                # version number
      <date>2013-10-21</date>               # release date of the version
      <subject>Initial Release</subject>    # description of the revision. This section can contain arbitrary text and HTML
    </entry>
    <entry>
      <version>1.1</version>
      <date>2014-01-12</date>
      <subject>Typographical changes and additional clarifications in application notes. Removed
        assignment from FCS_TLS_EXT.1 and limited testing to those ciphersuites in both
        FCS_TLS_EXT.1 and FCS_TLS_EXT.2. </subject>
    </entry>

    ...more entries...

    <entry>
      <version>3.2</version>
      <date>2021-04-15</date>
      <subject>Removed TLS SFRs and utilized TLS Functional Package<htm:br/> Removed Bluetooth SFRs
        and utilized Bluetooth Module. Bluetooth SFR moved to Implementation Dependent.
      </subject>
    </entry>
</RevisionHistory>
```
The schema allows for an optional ```<release-notes>``` section containing arbitrary text following the last ```<entry>``` tag. It appears that no one uses this element, so it might be removed from the schema. 

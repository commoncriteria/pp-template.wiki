Updated 27 May 2026

# PP Reference

The PP Reference section is the first sub-element within the ```<PP>```, ```<Package>```, or ```<Module>``` element of a NIAP XML requirements document.

The ```<PPEffDate>``` is optional and should be used only if the document is an effective PP, Module or Package. That is, it has TDs applied and there is a TD Table following the Revision History. The date should be the date of the more recent TD applied.

```xml
   <PPReference>
     <ReferenceTable>
       <PPTitle>Widgets</PPTitle>          # Title of document: "Protection Profile for ..." or "Functional Package for ..."
       <PPVersion>1.6</PPVersion>          # Document version number
       <PPAuthor>National Information Assurance Partnership</PPAuthor>
       <PPPubDate>2021-04-15</PPPubDate>   # Publication date
       <PPEffDate>2025-05-27</PPEffDate>   # Optional: Date of latest TD if an Effective PP
       <Keywords>Blah</Keywords>           # This section is not used and it is optional.
     </ReferenceTable>
   </PPReference>
```

Updated 22 January 2024

# PP Reference

The PP Reference section is the first sub-element within the ```<PP>``` element of a Protection Profile XML document or the ```<Package>``` element of a Functional Package XML document. It is used to populate the title page of the document.

```xml
   <PPReference>
     <ReferenceTable>
       <PPTitle>Widgets</PPTitle>          # Title of PP: "Protection Profile for ..." or "Functional Package for ..."
       <PPVersion>1.6</PPVersion>          # Document version number
       <PPAuthor>National Information Assurance Partnership</PPAuthor>
       <PPPubDate>2021-04-15</PPPubDate>   # Publication date
       <Keywords>Blah</Keywords>           # This section is not used and it is optional.
     </ReferenceTable>
   </PPReference>
```

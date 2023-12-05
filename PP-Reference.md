5 December 2023

# PP Reference

The PP Reference section is the first sub-element within the ```<PP>``` element of a Protection Profile XML document. It is used to populate the title page of PP document.

```xml
   <PPReference>
     <ReferenceTable>
       <PPTitle>Widgets</PPTitle>          # Title of PP: "Protection Profile for ..."
       <PPVersion>1.6</PPVersion>
       <PPAuthor>National Information Assurance Partnership</PPAuthor>
       <PPPubDate>2021-04-15</PPPubDate>
       <Keywords>Blah</Keywords>           # This section is not used. It will be made optional with the next schema update.
     </ReferenceTable>
   </PPReference>
```

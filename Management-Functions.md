5 January 2024

Management functions, like Audit Events, are associated with SFRs. But NIAP PPs do not enforce this association. In the future, management functions will be specified with their SFRs, but for the time being, management functions are defined in a Management Functions Table. This is generally placed in one of the FMT-class SFRs, such as FMT_SMF or FMT_MOF. It probably should be in FMT_SMR.

### The Management Function Table
In the XML, the SFR that includes the management function table should look something like this:

```xml
 <f-component cc-id="fmt_smf_ext.1" name="Specification of Management Functions">
   <f-element id="fmt-smf-ext-1e1">
     <title>The TSF shall be capable of performing the following management functions: <h:br/><h:br/>
        <h:b><ctr id="fmt_smf" ctr-type="Table">: Management Functions</ctr></h:b><h:br/><h:br/>   <!-- Define the table --> 
        Status Markers:<h:br/> M - Mandatory<h:br/> O - Optional/Objective<h:br/>                  <!-- Display Status Markers -->
        <management-function-set default="O">                   <!-- Define columns and headers -->
           <manager cid="I">Impl.</manager>
           <manager cid="U">User Only</manager>
           <manager cid="A">Admin</manager>
           <manager cid="AO">Admin Only</manager>
                      .
              <management-function> ... </management-function>  <!-- All the management functions -->
                      .
        </management-function-set>
      </title>
    </f-element>
  </f-component>
```
The above XML produces a table that looks like this (the first management function is included):

![Example of a Management Function Table](https://github.com/commoncriteria/pp-template/blob/master/wiki-images/MgmtFuncTable.bmp)

The ```<management-function>``` tag defines the columns and column headings. The columns can really be for anything, but generally indicate whether implementation of the management function is mandatory or optional, and what entities are permitted or required to be able to exercise the function.

The _default_ attribute indicates the value for columns that are not specified within the individual ```<management-function>``` elements.

The ```<manager>``` tag is used to define the columns and assign identifiers for each column. These are used in the ```<management-function>``` tags to set the values for each column. See below. 

### Management Functions

Each management function is represented in XML by a ```<management-function>``` tag. Each function is defined by a text description, a set of column assignments, an optional application note, and an Evaluation Activity. 

```xml
      <management-function id="mf-pwd">
         <text>                                                 <!-- Management function text -->
             configure password policy:
             <h:ol type="a">
               <h:li>minimum password length</h:li>
               <h:li>minimum password complexity</h:li>
               <h:li>maximum password lifetime</h:li>
             </h:ol>
         </text>
         <M ref="I"/> <NA ref="U"/><M ref="A"/><M ref="AO"/>    <!-- Column values -->
         <app-note>
           Function <xref to="mf-pwd"/> must be included in the selection if blah blah is supported.
	 </app-note>
         </app-note>
	 <aactivity>                                            <!-- Evaluation Activities -->
	    <TSS>The evaluator shall verify
                  the TSS defines the allowable policy options: the range of values for both
                  password length and lifetime, and a description of complexity to include character
                  set and complexity policies (e.g., configuration and enforcement of number of
                  uppercase, lowercase, and special characters per password).
            </TSS>
	    <Tests>The evaluator shall exercise the TSF configuration as the administrator and
                    perform positive and negative tests, with at least two values set for each
                    variable setting, for each of the following: <h:br/>
                    <h:ul>
                      <h:li>minimum password length</h:li>
                      <h:li>minimum password complexity</h:li>
                      <h:li>maximum password lifetime</h:li>
                    </h:ul>
	    </Tests>
	 </aactivity>
      </management-function>
```
The ```<text>``` element is straightforward. 

The column assignments are little more complicated. 
```xml
    <M ref="I"/> <NA ref="U"/><M ref="A"/><M ref="AO"/>
```
The above means that the column with _cid_="I" gets the value "M." The column with _cid_="U" gets the value "NA." And so on.

The contents of the ```<app-note>``` elements for each management function are displayed after the Management Function Table. It is important to reference the Function Number of the Management Function in the AppNote so that readers know to which Function the AppNote refers. 

For more on Evaluation Activities, see Evaluation Activities.

### The Future of Management Functions
In the future, Management Functions will be defined within their associated SFRs and the Management Function Table will be auto-generated from this information. 

In the even nearer future, Management Functions will have dependencies to enforce their inclusion in the ST based on selections or inclusion of SFRs.


5 January 2024

Management functions, like Audit Events, are associated with SFRs. But NIAP PPs do not enforce this association. In the future, management functions will be specified with their SFRs, but for the time being, management functions are defined in a Management Functions Table. This is generally placed in one of the FMT-class SFRs, such as FMT_SMF or FMT_MOF. It probably should be in FMT_SMR.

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

The ```<management-function>``` tag defines the columns and headings for  thie things. What is the cid for?

```xml
      <management-function id="mf-pwd">
         <text>
             configure password policy:
             <h:ol type="a">
               <h:li>minimum password length</h:li>
               <h:li>minimum password complexity</h:li>
               <h:li>maximum password lifetime</h:li>
             </h:ol>
         </text>
         <M ref="I"/> <NA ref="U"/><M ref="A"/><M ref="AO"/>
	 <aactivity>
	    <TSS>The evaluator shall verify
                  the TSS defines the allowable policy options: the range of values for both
                  password length and lifetime, and a description of complexity to include character
                  set and complexity policies (e.g., configuration and enforcement of number of
                  uppercase, lowercase, and special characters per password).
            </TSS>
	    <Tests>The evaluator shall exercise the TSF configuration as the administrator and
                    perform positive and negative tests, with at least two values set for each
                    variable setting, for each of the following: <htm:br/>
                    <htm:ul>
                      <htm:li>minimum password length</htm:li>
                      <htm:li>minimum password complexity</htm:li>
                      <htm:li>maximum password lifetime</htm:li>
                    </htm:ul>
	    </Tests>
	 </aactivity>
      </management-function>
```


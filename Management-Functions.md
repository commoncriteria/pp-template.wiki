5 January 2024

Management functions, like Audit Events, are associated with SFRs. But NIAP PPs do not enforce this association. In the future, management functions will be specified with their SFRs, but for the time being, management functions are defined in a Management Functions Table. This is generally placed in one of the FMT-class SFRs, such as FMT_SMF or FMT_MOF. It probably should be in FMT_SMR.

In the XML, the SFR that includes the management function table should look something like this:

```xml
 <f-component cc-id="fmt_smf_ext.1" name="Specification of Management Functions">
   <f-element id="fmt-smf-ext-1e1">
     <title>The TSF shall be capable of performing the following management functions: <h:br/><h:br/>
        <h:b><ctr id="fmt_smf" ctr-type="Table">: Management Functions</ctr></h:b><h:br/><h:br/>   <!-- Define the table --> 
        Status Markers:<h:br/> M - Mandatory<h:br/> O - Optional/Objective<h:br/>                  <!-- Column headers -->
        <management-function-set default="O">                   <!-- Values for status markers -->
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
The top of this table (including the first management function should look something like this:


![Example of a Management Function Table](https://github.com/commoncriteria/pp-template/blob/master/wiki-images/MgmtFuncTable.bmp)



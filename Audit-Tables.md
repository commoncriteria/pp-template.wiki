14 December 2023

Audit Tables can be automatically generated for audit events that are defined using the ```<audit-event>``` tag as part of a ```<f-component>``` element. This requires that the ```<audit-events-in-sfrs/>``` tag be specified in the ```<pp-preferences>``` element near the top of the XML document. Soon this will be the default. Some audit tables are automatically placed in the document and others require that an ```<audit-table>``` element be defined.

### Declaring an Audit Table

attributes
* id is mandatory
* table name of the table, there are predefined 
* title = optional and not often used.
* sel-by-sfr, true or false



### Audit Events for Mandatory SFRs

By default, audit events are assigned to the audit table that corresponds to the _status_ attribute of the SFR that it is attached to. 

```xml
 	    <section id="ss-audit-table" title="Auditable Events for Mandatory SFRs">
        	<audit-table id="at-mandatory" table="mandatory">
  	     		<h:br/><h:b><ctr ctr-type="Table" pre="Table " id="atref-mandatory">: Auditable Events for Mandatory SFRs</ctr></h:b>
	  	</audit-table>
	    </section>
```

### Audit Events for Optional, Objective, and Implementation-based SFRs

In PPs

In modules:
```xml
 	    <section id="ss-audit-table" title="Auditable Events for Mandatory SFRs">
        	<audit-table id="at-mandatory" table="mandatory">
  	     		<h:br/><h:b><ctr ctr-type="Table" pre="Table " id="atref-mandatory">: Auditable Events for Mandatory SFRs</ctr></h:b>
	  	</audit-table>
	    </section>
```

```xml
      <section id="sop-audit-table" title="Auditable Events for Strictly Optional SFRs">
        <audit-table id="at-optional" table="optional">
          <h:br/><h:b><ctr ctr-type="Table" pre="Table " id="atref-optional">: Auditable Events for Strictly Optional SFRs</ctr></h:b>
        </audit-table>
      </section>
```
```xml
	    <section id="sb-audit-table" title="Auditable Events for Selection-based SFRs">
        	<audit-table id="at-selbased" table="sel-based">
  	     		<h:br/><h:b><ctr ctr-type="Table" pre="Table " id="atref-sel-based">: Auditable Events for Selection-based SFRs</ctr></h:b>
	  	</audit-table>
	    </section>

   	    <section id="sob-audit-table" title="Auditable Events for Objective SFRs">
        	<audit-table id="at-obj" table="objective">
  	     		<h:br/><h:b><ctr ctr-type="Table" pre="Table " id="atref-objective">: Auditable Events for Objective SFRs</ctr></h:b>
	  	</audit-table>
	    </section>

	  <section id="sib-audit-table" title="Auditable Events for Implementation-Dependent SFRs">
	    <audit-table id="at-feat-based" table="feat-based">
	      <h:br/><h:b><ctr ctr-type="Table" pre="Table " id="atref-implbased">: Auditable Events for Implementation-Dependent SFRs</ctr></h:b>
	    </audit-table>
	  </section>
```
				<selectable>Additional information for the <xref to="pkg-tls"/> listed in <xref to="atref-pkgs"/></selectable>	


### Audit Events for Additional SFRs in Modules

```xml
		<!-- Audit table for Additional SFRs -->
 	    <section id="sec-at-os-addnl" title="Auditable Events for Additional SFRs">
        	<audit-table id="at-os-addnl" table="tab-at-os-addnl">
  	     		<h:br/><h:b><ctr ctr-type="Table" pre="Table " id="atref-os-addnl">: Auditable Events for Additional SFRs</ctr></h:b>
			</audit-table>
	    </section>	
```

### References to Audit Tables
```xml
		<section id="ss-audit-table" title="Auditable Events for Mandatory SFRs">
			<audit-table id="at-mandatory" table="mandatory"/>
		</section>
```
Pre-defined values for audit tables:
             <value>t-audit-mandatory</value>
             <value>t-audit-optional</value>
             <value>t-audit-objective</value>
             <value>t-audit-sel-based</value>
             <value>t-audit-impl-dep</value>

```xml
<h:li>Specifically defined auditable events in <xref g="t-audit-mandatory"/></h:li>
						<h:li><selectables linebreak="yes">
							<selectable>Specifically defined auditable event in <xref g="t-audit-optional"/> 
								for Strictly Optional requirements</selectable>
							<selectable>Specifically defined auditable event in <xref g="t-audit-objective"/> 
								for Objective requirements</selectable>
							<selectable>Specifically defined auditable event in <xref g="t-audit-sel-based"/> 
								for Selection-based requirements</selectable>
```						
				<selectable>Additional information for the <xref to="pkg-tls"/> listed in <xref to="atref-pkgs"/></selectable>

See audit events

              The "table" attribute identifies the audit table to which the current audit event belongs.
              The default value is the value of the status attribute of the enclosing f-component (mandatory,
              optional, sel-based, or objective). If specified, the value must match the name of a talbe defined in a
              audit-table tag.

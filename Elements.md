20 December 2023

Common Criteria Components contain one or more Elements. Each Component is a requirement and each Element is a part of that requirement. Component names look like FCS_COP.1, Element names look like FCS_COP.1.1.

The basic structure of an ```<f-element>``` is something like this:
```xml
        <f-element id="fau-stg-ext-1e1">
            <title>The TSF shall be able to transfer generated audit data to an external IT entity using 
		<selectables linebreak="yes">
			<selectable id="sel-fau-itc">a trusted channel as specified in FTP_ITC_EXT.1</selectable>
			<selectable>removable media requiring physical access to the platform</selectable>
		</selectables>.
           </title>
	   <ext-comp-def-title>
		    <title>The TSF shall be able to transfer generated audit data to an external IT entity using 
			    <assignable>mechanism for moving audit data</assignable>. 
		    </title>
           </ext-comp-def-title>				    
  	   <note role="application">
		Instructions for the ST Author on how to fill in the selections and assignments.
	   </note>
           <aactivity level="element">
                 <TSS>What the evaluator has to do with the TSS.</TSS>
                 <Guidance>What the evaluator has to do with the TOE Guidance document.</Guidance>
		 <KMD>What the evaluator has to do with the Key Management Document, or whatever.</KMD>
                 <Tests>The tests that the evaluator has to run to verify that the requirement is met.</Tests>
           </aactivity>
       </f-element>
```

Each of these sections is discussed in greater detail below.

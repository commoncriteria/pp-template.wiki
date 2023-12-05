5 December 2023

CC:2022 allows a new type of optional SFR based on whether the TOE implements a particular product feature. We call these Implementation-dependent SFRs. This construct is used to declare the product features on which Implementation-dependent SFRs depend.

```xml
	<section title="Product Features Mapped to Implementation-dependent Requirements" id="sec-features">
		The feature(s) enumerated below, if implemented by the TOE, require that additional SFRs be claimed in the ST.<h:br/>
		<implements>
			<feature id="feat-test1" title="Test Feature 1">
				<description>Description of test feature one.</description>
			</feature>
			<feature id="feat-test2" title="Test Feature 2">
				<description>Description of test feature two.</description>
			</feature>
		</implements>			
	</section>
```

The _id_ attribute of the ```<feature>``` element is used in a ```<depends>``` element inside an ```<f-component>``` element to indicate that the component depends on the feature. Like this:

```xml
        <f-component id="sfr-ftp-tst-8" cc-id="ftp_tst.8" name="Test Three" status="feat-based">
	    <depends on-feat="feat-test2"/> 
```

A list of the dependent SFRs will appear in the Features section of the document along with each feature.



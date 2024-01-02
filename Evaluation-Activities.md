2 January 2024

Each Component (and some Elements) have Evaluation Activities associated with them. In XML, EAs are specified within ```<aactivity>``` elements. A typical EA section is structures like this:

```xml
    <aactivity>
	<TSS>
		The evaluator shall examine the TSS to determine...<h:p/>
	</TSS>
	<Guidance>
		The evaluator shall examine the Operational Guidance determine...<h:p/>
	</Guidance>	
	<KMD>
		The evaluator shall examine the Key Management Description to determine...<h:p/>
	</KMD>
	<Tests>
		The evaluator shall perform the following tests 
	</Tests>
    </aactivity>
```

Class ATE

> The goal of this activity is to determine whether the TOE behaves as described in the ST and as
> specified in the evaluation evidence (described in the ADV class).
10 January 2024

## The Current "Structure" for ```<Tests>```
The ```<Tests>``` section describes tests that are intended to show that the TOE meets the associated SFR. This section has traditionally been structured fairly loosely in order to allow a wide variety of ways to describe testing. As a result, the quality of tests in NIAP protection profiles has been quite uneven. In the near future, we hope to have a more more structured format for the ```<Tests>``` section to try to force some rigor on test development, but for now the section looks something like this:

If there are no tests for the component, element, or management function, then you can say as much: 
```xml
	<Tests>
     	    There are no test evaluation activities for this component.
	</Tests>			
```
or you can simply use an empty element ```<Tests/>``` and the appropriate text will appear in the document. 

### Test Contents
If there are tests, the ```<Tests>``` section should include:
* The purpose of the test
* Any setup required for the test
* Each step of the testing process
* The expected results of the test
* The format for expressing the results and reporting evidence
* Validation steps (if necessary)

The ```<Tests>``` element is very flexible (probably too flexible) in allowing tests to be specified in just about any manner the PP Author would like. 

For example, it can be nothing but free text:
```xml
	<Tests>
		The evaluator must perform the following tests:
                Here are some words describing the test or tests for this SFR. I can go on and on forever about these
                tests without any structure. So blah, blah, blah.
        </Tests>
```
If there are several tests for the same SFR, the ```<testlist>``` element can be used to add some structure.    
```xml
	<testlist>
		<test>
			For each authentication mechanism selected in FIA_UAU.5.1, the evaluator shall
			enable that mechanism and verify that it can be used to authenticate the user at 
			the specified authentication factor interfaces.
		</test>
		<test>
			For each authentication mechanism rule, the evaluator shall ensure that the 
			authentication mechanism behaves accordingly.
		</test>
	</testlist>
```
The ```<testlist>``` element can be be combined with free text.
```xml
	<testlist>
                Let me explain something about these tests. There's not a lot of detail here. And nothing about test evidence. Ugh!
		<test>
			For each authentication mechanism selected in FIA_UAU.5.1, the evaluator shall
			enable that mechanism and verify that it can be used to authenticate the user at 
			the specified authentication factor interfaces.
		</test>
		<test>
			For each authentication mechanism rule, the evaluator shall ensure that the 
			authentication mechanism behaves accordingly.
		</test>
	</testlist>
```

### Conditional Tests
Many PPs contain conditional tests. Often these are simply indicated by sticking "[conditional]" in front of the description of the test. Ideally, conditional tests should depend on automatable conditions, for example, a selection, use case, platform, package inclusion, or feature. This way, the conditional tests can be discarded during ST development so no evaluator or validator ever has to look at them.

Conditional tests are currently expressed by using the ```<depends>``` tag at the beginning of the element that encloses the test. In this case, we use the ```<h:div>``` tag as a way to group the dependency together with the text of the test. The condition in the dependency references a platform that is declared elsewhere. See [Platforms Declaration](https://github.com/commoncriteria/pp-template/wiki/Platforms-Declaration). Currently, this construct is used only in the AppPP.
```xml
	<Tests>
		If a container image is claimed, the evaluator shall verify that application updates are distributed as container images.
		If the format of the platform-supported package manager is claimed,
		the evaluator shall verify that application updates are distributed in the
		format supported by the platform. This varies per platform:               
		<h:div><depends ref="android"/> 
                    The evaluator shall ensure that the application is packaged in the Android application package (APK) format. 
                </h:div>
		<h:div><depends ref="ios"/> 
                    The evaluator shall ensure that the application is packaged in the IPA format. 
                </h:div>
		<h:div><depends ref="Solaris"/> 
                       The evaluator shall ensure that the application is packaged in the PKG format. 
                </h:div>
		<h:div><depends ref="mac"/> 
                    The evaluator shall ensure that the application is packaged in the DMG format, the PKG format, or the MPKG format. 
                </h:div>
	</Tests>
```

### How Tests Should Be Structured
```xml
    <Tests>
       General description of the tests and purpose.
       <testlist>
          The evaluator shall perform the following tests:
          <test>
             Describe the purpose of this test.
             Describe test set up.
             <steplist>
               each step in the test
             </steplist>
             Describe the expected results.
             Describe the test evidence and its expected format.
             Explain anything a validator might need to know to 
                determine if the evidence shows that the test passed.
          </test>
          <test>
            . 
            .
          </test>
       </testlist>
    </Tests>
```

### Other Test-related Elements
There are a few other elements that may appear within a test. They are all optional (and seldom used). They will likely be deprecated in the near future. 

* ```<test-obj>```: Describe the objective of the test
* ```<evidence>```: Describes the expected test evidence.
* ```<applies-if>```: Another way of doing conditional requirements that no one has ever used.

## Proposed Structure for Tests
This structure is intended to impose some rigor on the development of tests by forcing adherence to a strict schema.

In this proposal, all tests must be defined within a ```<test>``` element. This may be within a test list or standalone.

```xml
   <test-strict id="tst-unique-id" test-id="FCS-CKM-EXT-4.1-#" name="Name of Test">
      <!-- Name is optional, but some Crypto SFR tests have names, e.g. "Short Messages Test: Bit-oriented Mode" -->
      <!-- test-id should be mandatory. It could, for example, refer to a test from a Evaluation Methods document. 
           Straight up sequential numbers are terrible -->
      <!-- In the future, it might be possible to reference tests from external documents rather than include them in the PP -->

      <depends on="some conditions"/>  <!-- there can be more than one of these -->
          <!-- For conditional tests (must be based on a selection, use case, platform, feature, SFR, or package (rigor!) -->
          <!-- if omitted, the test is unconditional. -->
          <!-- There should also be a way to express conditions in only words, e.g. a test depends on the failure/success of a previous test -->
          <!-- This makes more sense than using the <h:div>, though that can still be used for arbitrary text.

      <test-purpose>
          A short explanation of what the test intends to accomplish. Empty not allowed.
      </test-purpose>

      <test-setup>
          Description or steps needed to prepare the TOE for testing. Default is TOE in evaluated condition from operational guidance.
          Can be free text or a <steplist> or both. This can reference another test (<test-ref ref="id">?). But not conditional tests? 
          This could be allowed at the <Tests> level if the same setup applies to more than one test. 
      </test-setup>

      <test-steps>
          A <steplist>.
          A step list could have have an id in case another test needs to reference it rather than repeat it. Once again, not for a conditional test
          Probably want an expected result for each step, as well as for the test as a whole.
      </test-steps>

      <test-expected-results>
          The test passes if...
          The test fails if...
      </test-expected-results>

      <test-evidence>
          Expected format/form/contents for results and evidence. Maybe this should point at some other document? CEM?          
      </test-evidence>

      <test-validator-guidance>
         ????
      </test-validator-guidance>
   </test-strict>
```


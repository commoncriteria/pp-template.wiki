9 January 2024

## Current structure for Test
The ```<Tests>``` section describes tests that are intended to show that the TOE meets the associated SFR. This section has traditionally been structured fairly loosely in order to allow a wide variety of ways to describe testing. As a result, the quality of tests in NIAP protection profiles has been quite uneven. In the near future, we hope to have a more more structured format for the ```<Tests>``` section to try to force some rigor on test development, but for now the section looks something like this:



	<Tests>
     	    There are no test evaluation activities for this component.
	</Tests>			

Or

	<Tests>
		Some words. The evaluator shall perform the following tests:
                Naturally tests can be conditional. I feel like everything should be within a <test> construct.
                Everything can be here. Or you can have one or more of these:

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


					<Tests>
						If a container image is claimed, the evaluator shall verify that application updates are distributed as container images.
						If the format of the platform-supported package manager is claimed,
						the evaluator shall verify that application updates are distributed in the
						format supported by the platform. This varies per platform:               
						<h:div><depends ref="android"/> The evaluator shall ensure that the application is
							packaged in the Android application package (APK) format. </h:div>
						<h:div><depends ref="windows"/> The evaluator shall ensure that the application is
							packaged in the standard Windows Installer (.MSI) format, the Windows Application 
							Software (.EXE) format signed using the Microsoft Authenticode process, or the 
							Windows Universal Application package (.APPX) format. See 
							https://msdn.microsoft.com/en-us/library/ms537364(v=vs.85).aspx for details 
							regarding Authenticode signing.  
						</h:div>
						<h:div><depends ref="ios"/> The evaluator shall ensure that the application is
							packaged in the IPA format. </h:div>
						<h:div><depends ref="linux"/> The evaluator shall ensure that the application is
							packaged in the format of the package management infrastructure of the chosen
							distribution. For example, applications running on Red Hat and Red Hat derivatives
							shall be packaged in <h:code>RPM</h:code> format. Applications running on Debian and Debian
							derivatives shall be packaged in <h:code>DEB</h:code> format. </h:div>
						<h:div><depends ref="Solaris"/> The evaluator shall ensure that the application is
							packaged in the PKG format. </h:div>
						<h:div><depends ref="mac"/> The evaluator shall ensure that the application is packaged
							in the DMG format, the PKG format, or the MPKG format. </h:div>
					</Tests>

	<section title="Platforms with Specific EAs" id="sec-platforms">
	    <choice prefix="Platforms:" >
	    	<h:p>
			This PP includes platform-specific EAs for the below-listed operating system platforms. For "bare-metal" applications, applications that run on
			other OS platforms, and applications that run in software-based execution environments, contact the Technical Community for guidance.</h:p>  
			<selectables linebreak="yes">
				<selectable id="android"><h:b><snip>Android</snip></h:b>: <h:i>Mobile operating systems based on Google Android.</h:i></selectable>
				<selectable id="windows"><h:b><snip>Microsoft Windows</snip></h:b>: <h:i>Microsoft Windows operating systems.</h:i></selectable>
				<selectable id="ios"><h:b><snip>Apple iOS</snip></h:b>: <h:i>Apple's mobile operating system for iPhones.</h:i></selectable>
				<selectable id="linux"><h:b><snip>Linux</snip></h:b>: <h:i>Linux-based operating systems other than Android.</h:i></selectable>
				<selectable id="Solaris"><h:b><snip>Oracle Solaris</snip></h:b>: <h:i>Oracle's enterprise operating system.</h:i></selectable>
				<selectable id="mac"><h:b><snip>Apple macOS</snip></h:b>: <h:i>Apple's operating system for MACs.</h:i></selectable></selectables> 
		</choice>
	</section>

[Platforms Declaration](https://github.com/commoncriteria/pp-template/wiki/Platforms-Declaration).

Additional stuff allowed in tests that are not required, but should be:

Purpose
Steps
Expected Results
Validator Steps
Format of Results


```<test-obj>``` Describe the objective of the test
```<evidence>``` Describes what body of evidence should look like from the lab.

```<testlist>```
```<test>```
```<applies-if>```  check on this
```<steplist>``` this is a thing

Should reorganize:
```xml
  <tests>
   Something about all the tests, maybe the setup?
    <testlist>
      Some words can go here too, in case there is more than one testlist
      <test><applies-if> Some way to deal with conditional tests, or eliminate this and use the <depends> might be better
        <test-obj/>
        <steplist>
           <step>
           <expected results> (could be allowed per step, also)
        </steplist>
<Validator Steps>
<Format of Results>
        
```

```xml
   <test>
      <test-purpose>
      <test-steps>
      <test-expected-results>
      <test-results-format>
      <test-validator-steps>
   </test>
```

## Proposed Future Structure for Tests
This structure is intended to force structure rigor into the process or 

```xml
   <test id="tst-unique-id" test-id="FCS-CKM-EXT-4.1-#" name="Name of Test">  <!-- Name is optional, but some Crypto SFR tests have names -->
      <depends on="some conditions"/>  <!-- there can be more than one of these -->
          <!-- For conditional tests (must be based on a selection, use case, platform, feature, SFR, or package (rigor!) -->
          <!-- if omitted, the test is unconditional -->

      <test-purpose>
          An explanation of what the test intends to accomplish. Empty not allowed.
      </test-purpose>

      <test-setup>
          Description or steps needed to prepare the TOE for testing. Default is TOE in evaluated condition from operational guidance.
          Can be free text or a <steplist> or both.
      </test-setup>

      <test-steps>
          A <steplist>.
      </test-steps>

      <test-expected-results>
          The test passes if...
          The test fails if...
      </test-expected-results>

      <test-results-format>
          Expected format/form for results. Maybe this should point at some other document? CEM?          
      </test-results-format>

      <test-validator-steps>
         ????
      </test-validator-steps>
   </test>
```


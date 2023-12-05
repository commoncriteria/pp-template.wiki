4 December 2023

Each PP must contain an Introduction section that is fairly open form, but must be of the following form: 

* Introductory text section
* CC Terms (auto-generated)
* Technology Terms
* Other sections (optional)
* Use cases section (optional)
* Other sections (optional)

Sections that should be included in the Introduction include:
* Compliant Targets of Evaluation
* TOE Boundary
* Platforms (if EAs depend on platform, e.g. Application PP)
* Features (if there are implementation-dependent requirements)

The PP Author can include as many sections as are needed.

The Introduction section must be specified in one of two ways:

```xml
  <sec:Introduction> ... </sec:Introduction>
```
or
```xml
  <section title="Introduction" id="sec-intro">  ... </section>
```

## Sections
Generally, sections in the Introduction can cover any topic and contain arbitrary text. The Introduction must contain one section at the beginning followed by a tech-terms section. After that there can be any number of other sections, including a use-cases section. Sections are indicated as follows. 

```xml
  <section title="Section Title" id="sec-secid" boilerplate="no">
```
The _id_ attribute must be unique within the XML document. 

Some sections have predefined titles. And some predefined sections are automatically populated with boilerplate text. Use the _boilerplate_ attribute to turn off the auto generation if you prefer to write your own. The default value is "yes" if the attribute is not included. In the Introduction, the only predefined section is the Use Cases section (see below).

## Terminology Sections

The XML includes a terminology section under the ```<tech-terms>``` tag. From this one element are generated sections for both Common Criteria Terms and Technical Terms. The CC Terms section is auto-generated from predefined terms. The contents of the Technology Terms section is supplied by the PP Author.

```xml
  <tech-terms>
    <term full="Administrator">Administrators perform management activities on the VS. These management functions do not 
	include administration of software running within Guest VMs, such as the Guest OS. Administrators need not be human 
	as in the case of embedded or headless VMs. Administrators are often nothing more than software entities that 
	operate within the VM.</term>
    <term abbr="AES" full="Advanced Encryption Standard"/>
    <term full="Virtual Machine Manager" abbr="VMM">A VMM is a collection of software components responsible for enabling VMs to
        function as expected by the software executing within them. Generally, the VMM consists of a Hypervisor, Service 
	VMs, and other components of the VS, such as virtual devices, binary translation systems, and physical device
	drivers. It manages concurrent execution of all VMs and virtualizes platform resources as needed.</term>
  </tech-terms>
```

As shown above, the ```<term>``` element can take two attributes, _full_ and _abbr_. The value of _full_ is the term being defined. The value of _abbr_ is the abbreviation for the term, if any. The contents of the ```<term>``` element is the definition for the term. If there is an _abbr_ attribute, the term and abbreviation will appear in the Acronyms appendix, which is generally the second-to-last appendix in the document. If the ```<term>``` element has no contents (only _full_ and _abbr_ attributes), then the term will appear in the Acronyms appendix, but not in the terms section of the generated document. 

Where acronyms appear within the text of the generated HTML PP document, they will appear as links to the definition. 

If there are boilerplate CC Terms that you do not want to appear in your document you can suppress them using the ```<suppress>``` tag at the beginning of the terms list. For example,

```xml
  <tech-terms>
     <suppress>Distributed TOE</suppress>
     <term> ....
        .
        .
  </tech-terms>
```

## Use Cases

The purpose of the Use Cases section is to support there being different selections required for different uses of the TOE technology. For example, different selections may be required for a device being used in a CSfC configuration versus in a tactical use case.

Use cases appear both in the Use Cases section and in an Appendix. The Appendix is auto-generated.

The Use Cases section contains a series of ```<usecase>``` elements within a ```<usecases>``` element. Each ```<usecase>```
must include _title_ and _id_ attributes, and a ```<description>``` element. The _title_ is displayed with the description in
the Use Cases section and in the Appendix. The _id_ attribute is used by the automation system to indicate whether or not the 
use case is claimed in a Security Target.

The ```<config>``` element is used to indicate the selections that must be made when the use case is claimed. For example, 
a config element might contain 

```xml
  <ref-id>sel-fcs-cop-1-aes-cbc-128</ref-id>
```
where _sel-fcs-cop-1-aes-cbc-128_ is an identifier associated with a selection elsewhere in the document.

The PP Author needs to create a section for the Use Cases. A complete Use Case section could look something like this.

```xml
    <section title="Use Cases" id="sec-usecases">
         This Protection Profile supports several use cases. The cases enumerated below add requirements to
         the baseline for this PP due to additional threats or changes in assumptions about the operational environment.
      <usecases>
        <usecase title="CSfC EUD" id="uc-csfc-eud">
          <description>
             EUDs used in accordance with the CSfC Mobile Access Capability Package can include 
             smart phones, tablets, and laptops. This use case covers the basic CSfC requirements 
             for tablet and laptop EUDs (mobile devices are out of scope for this PP).<h:p/>
             Although CSfC requires that users maintain physical control of EUDs at all times,
             this use case effectively adds requirements for audit and basic tamper detection and reporting.
          </description>
          <config>
            <ref-id>sel-fpt-php-1</ref-id> 
            <ref-id>sel-fpt-php-2</ref-id> 
          </config>
        </usecase>
        <usecase title="Tactical EUD" id="uc-tactical-eud">
          <description>
            This use case adds requirements for portable end user computing devices in a tactical environment. 
          </description>
          <config>
            <ref-id>sel-fpt-php-3</ref-id> 
          </config>
        </usecase>
            .
            .
      </usecases>
    </section>
```

## Platforms

## Features





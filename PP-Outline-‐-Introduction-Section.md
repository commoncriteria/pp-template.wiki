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

## Platforms

## Features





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
Generally, sections in the Introduction can cover any topic and contain arbitrary text. Sections are indicated as follows. 

```xml
  <section title="Section Title" id="sec-secid" boilerplate="no">
```
The _id_ attribute must be unique within the XML document. 

Some sections have predefined titles. And some predefined sections are automatically populated with boilerplate text. Use the _boilerplate_ attribute to turn off the auto generation if you prefer to write your own. The default value is "yes" if the attribute is not included. In the Introduction, the only predefined section is the optional Use Cases section (see below).

## Technology Terms

## Use Cases

## Platforms

## Features





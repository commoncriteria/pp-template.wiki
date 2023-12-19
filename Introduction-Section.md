Updated 19 December 2023

CC:2022 Part 1 (Annex B) requires only that the Introduction include a [PP Reference](https://github.com/commoncriteria/pp-template/wiki/PP-Reference) and a PP Overview. In NIAP PPs, the PP Reference appears before the Introduction, so technically only the PP Overview is required.

There are some restrictions on the order of sections.

* Introductory Text Section
* PP Overview
* [Terminology Sections (CC Terms and Tech Terms)](https://github.com/commoncriteria/pp-template/wiki/Terminology-Sections)
* [Other sections (optional)](https://github.com/commoncriteria/pp-template/wiki/Other-Introductory-Sections)
* [Use Cases (optional)](https://github.com/commoncriteria/pp-template/wiki/Use-Cases-Section)
* [Other sections (optional)](https://github.com/commoncriteria/pp-template/wiki/Other-Introductory-Sections)

CC:2022 Part 1 (Annex B) requires that the Introduction include only a [PP Reference](https://github.com/commoncriteria/pp-template/wiki/PP-Reference) and a PP Overview. In NIAP PPs, the PP Reference appears before the Introduction, so technically only the PP Overview is required. 

The PP Overview may be in the Introductory Text Section or in one of the other optional sections. Generally it includes sub-sections defining Compliant Targets of Evaluation, the TOE Boundary, and expected operational environments.

Other sections that should be included in the Introduction to support Automation include:
* [Platforms Declaration (if EAs depend on platform, e.g. Application PP)](https://github.com/commoncriteria/pp-template/wiki/Platforms-Declaration)
* [Features Declaration (if there are Implementation-dependent requirements)](https://github.com/commoncriteria/pp-template/wiki/Features-Declaration)

The PP Author may include as many sections as are needed.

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

Some sections have predefined titles. And some predefined sections are automatically populated with boilerplate text. Use the _boilerplate_ attribute to turn off the auto generation if you prefer to write your own. The default value is "yes" if the attribute is not included. 




4 December 2023

## Outline of a Valid Protection Profile

Structure of the XML code for a NIAP protection Profile.

The first thing in the file is some XML magic that makes it all work.  

```xml
<?xml version="1.0" encoding="utf-8"?>
<?xml-stylesheet type="text/xsl" href="..\transforms\pp2html.xsl"?>
<?xml-model href="https://raw.githubusercontent.com/commoncriteria/transforms/master/schemas/CCProtectionProfile.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
```

The rest of the file consists of a single ```<PP>``` element that contains all the XML to generate the Protection Profile.
A cPP is the same, except it uses the ```<cPP>``` tag rather then ```<PP>```.

```xml
<PP xmlns="https://niap-ccevs.org/cc/v1"
    xmlns:h="http://www.w3.org/1999/xhtml"
    xmlns:sec="https://niap-ccevs.org/cc/v1/section"
    target-product="Widget"                            # Name of the TOE product
    target-products="Widgets"                          # Plural name of the TOE product (optional)
    boilerplate="yes"                                  # Whether to use boilerplate text by default (can be disabled in sections)
    short="Wid">                                       # A short name for the PP (e.g. App or MDF)

    ...PP Body...
	
</PP>
```
### Outline of the PP Body

* [PP Reference Section](https://github.com/commoncriteria/pp-template/wiki/PP-Reference-Section)
* [Revision History](https://github.com/commoncriteria/pp-template/wiki/Revision-History)
* [Included Packages](https://github.com/commoncriteria/pp-template/wiki/Included-Packages)
* Introduction
* Conformance Claims
* Security Problem Description
* Security Objectives
* Security Requirements
* Appendixes

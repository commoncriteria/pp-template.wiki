5 December 2023

This does not cover the structure of a PP-Module. That wiki is coming. 

## Structure of the XML code for a Valid NIAP Protection Profile (or cPP)

The first thing in the file is some XML magic that makes it all work.  

```xml
<?xml version="1.0" encoding="utf-8"?>
<?xml-stylesheet type="text/xsl" href="..\transforms\pp2html.xsl"?>
<?xml-model href="https://raw.githubusercontent.com/commoncriteria/transforms/master/schemas/CCProtectionProfile.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
```

The rest of the file consists of a single ```<PP>``` element that contains all the XML to generate the Protection Profile.
If this is a cPP, the first element inside the ```<PP>``` element must be an empty ```<cPP/>``` element.

```xml
<PP xmlns="https://niap-ccevs.org/cc/v1"
    xmlns:h="http://www.w3.org/1999/xhtml"
    xmlns:sec="https://niap-ccevs.org/cc/v1/section"
    target-product="Widget"                            # Name of the TOE product
    target-products="Widgets"                          # Plural name of the TOE product (optional)
    boilerplate="yes"                                  # Whether to use boilerplate text by default (can be disabled in sections)
    short="Wid">                                       # A short name for the PP (e.g. App or MDF)

    <cPP/>                                             # This must be here if this is a cPP. It must not be here if it is not.

    ...PP Body...
	
</PP>
```
### Outline of the PP Body

* [PP Reference](https://github.com/commoncriteria/pp-template/wiki/PP-Reference)
* [Revision History](https://github.com/commoncriteria/pp-template/wiki/Revision-History)
* [Included Packages](https://github.com/commoncriteria/pp-template/wiki/Included-Packages)
* [Modules Reference](https://github.com/commoncriteria/pp-template/wiki/Modules-Reference)
* [PP Preferences](https://github.com/commoncriteria/pp-template/wiki/PP-Preferences)
* [Introduction Section](https://github.com/commoncriteria/pp-template/wiki/Introduction-Section)
* Conformance Claims
* Security Problem Description
* Security Objectives
* Security Requirements
* Appendixes

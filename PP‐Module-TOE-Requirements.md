31 January 2024

This section contains Security Requirements that apply to all Base PPs of a PP-Module. For some reason, it is organized very differently than the same section in Protection Profiles.

It is organized into five or six sections by type of requirement:

* Mandatory SFRs: ```<man-sfrs>```
* SARs (optional): ```<mod-sars>```
* Optional SFRs: ```<opt-sfrs>```
* Selection-based SFRs: ```<sel-sfrs>```
* Objective SFRs: ```<obj-sfrs>```
* Implementation-dependent SFRs: ```<impl-dep-sfrs>```

Because the requirements are organized by "status," there is generally no need to set the _status_ attribute of the ```<f-component>``` or ```<a-component>``` tags. But a requirement can be, for example, both selection-based and optional. For guidance on where to place such requirement and how to indicate their status, see the following wiki entries:

* [Classifying SFRs as Mandatory, Selection‐based, etc.](https://github.com/commoncriteria/pp-template/wiki/Classifying-SFRs-as-Mandatory,-Selection%E2%80%90based,-etc.) 
* [Optional, Objective, and Implementation‐Dependent SFRs](https://github.com/commoncriteria/pp-template/wiki/Optional,-Objective,-and-Implementation%E2%80%90Dependent-SFRs)

### Mandatory

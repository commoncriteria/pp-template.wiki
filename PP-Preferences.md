5 December 2023

There are currently two preferences that can be specified within this optional section. Each is indicated by an empty XML element.

Although it is optional, all PPs should include this element and specify the ```<audit-events-in-sfrs/>``` preference.

```xml
  <pp-preferences>
     <audit-events-in-sfrs/>         # Indicates that audit events are defined with the SFRs in the XML. 
                                     # All new PPs should specify this preference.
                                     # This will be the default (and only way) in the future and this setting will go away.

     <display-audit-with-sfrs/>      # Indicates that the audit events will be displayed along the associated SFR in the published document.
  </pp-preferences>
```

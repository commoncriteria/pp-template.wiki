19 December 2023

Audit Events should be defined as the last elements in a ```<f-component>``` using the ```<audit-event>``` element. There can be zero or more ```<audit-event>``` elements in an ```<f-component>```.

When the ```<audit-events-in-sfrs/>``` is specified in the [PP Preferences](https://github.com/commoncriteria/pp-template/wiki/PP-Preferences), then the audit events are defined in their associated SFRs and [Audit Tables](https://github.com/commoncriteria/pp-template/wiki/Audit-Tables) are automatically generated. Defining audit events with the SFRs will become mandatory in the near future. Audit event should not be manually defined in tables.

An empty audit-event element ```<audit-event/>``` indicates that the there are no audit events for the SFR. A row is generated in the appropriate audit table stating that there are "No events specified" for the SFR. If the audit event is omitted entirely, then the SFR is not represented in the table at all. 
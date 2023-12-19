19 December 2023

Audit Events should be defined as the last elements in a ```<f-component>``` using the ```<audit-event>``` element. There can be zero or more ```<audit-event>``` elements in an ```<f-component>```.

When the ```<audit-events-in-sfrs/>``` is specified in the [PP Preferences](https://github.com/commoncriteria/pp-template/wiki/PP-Preferences), then the audit events are defined in their associated SFRs and [Audit Tables](https://github.com/commoncriteria/pp-template/wiki/Audit-Tables) are automatically generated. Defining audit events with the SFRs will become mandatory in the near future. Audit event should not be manually defined in tables.

There can be as many ```<audit-events>``` elements in an ```<f-component>``` as there are auditable events associated with the SFR. But there should at least be an empty ```<audit-event/>``` element.

A typical audit event looks like this in XML:

```xml
	<audit-event>
		<audit-event-descr>Failure to establish a HTTPS Session.</audit-event-descr>
                <audit-event-info>Reason for failure.</audit-event-info>
                <audit-event-info>Non-TOE endpoint of connection (IP address) for failures.</audit-event-info>
	</audit-event>
```

The contents of the ```<audit-event-descr>``` element appear in the "Auditable Events" column of the Audit Table. The contents of each ```<audit-event-info>``` element appears in the "Additional Audit Record Contents" column.

The _type_ attribute can be set to "optional" to indicate that the audit event should be selectable.
```xml
	<audit-event type="optional">
		<audit-event-descr>Establishment/Termination of a HTTPS session.</audit-event-descr>
                <audit-event-info>Non-TOE endpoint of connection (IP address).</audit-event-info>
	</audit-event>
```
The above would be represented in the audit table with an "Auditable Events" entry of **[selection:** _Establishment/Termination of a HTTPS session, None_**]**. The St Author gets to decide whether that audit event is required.




An empty audit-event element ```<audit-event/>``` indicates that the there are no audit events for the SFR. A row is generated in the appropriate audit table with the "Auditable Events" field containing "No events specified" with the "Additional Audit Record Contents" field set to "N/A." If the audit event is omitted entirely, then the SFR is not represented in the table at all. 
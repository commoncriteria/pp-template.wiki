## Ideas for Reform
Management functions generally have three interrelated pieces: Roles, Functions, and a Permissions Mapping.

These appear in FMT_SMR.1, FMT_SMF.1, and FMT_MOF.1, respectively.

### Roles (proposed)

The definition and the presentation of the roles are separated for maximum flexibility.

In PPs, Roles should be defined and presented in the Introduction using the ```<roles>``` tag.

```xml
   <section title="Security Roles" id="sec-roles">
	This section defines the roles of users with respect to managagement of the TOE. These roles are described here and are  
	specified in FMT_SMR.1.
	<roles>
		<role name="R.USER" display-name="User" short="User">
			<description>
				A user of the device who does not need additional credentials beyond those for using the device.
			</description>
		</role>
		<role name="R.ADMIN" display-name="Administrator" short="Admin">
			<description>
				A user of the device who has obtained additional privileges for managing the device on the device
				by presenting credentials that are accepted in accordance with FMT_BLAH.
			</description>
		</role>
		<role name="R.LADMIN" display-name="Lab Administrator" short="Lab Admin">
			<description>
				A user of the device who has obtained additional privileges for managing the device in the lab
				by presenting credentials that are accepted in accordance with FMT_BLAH.
			</description>
		</role>
	</roles>
  </section>
```
All roles should be defined in the ```<roles>``` tag, whether the roles are mandatory or optional.  I don't see why an ST author should be allowed to define additional roles, since the PP does not define requirements for any additional roles.

If that is something necessary then I don't know how to do that.

The ```<roles>``` element is displayed wherever it appears in the document, which is why it should be in the Introduction. For maximum flexibility, the ```display="no"``` attribute can be specified on the ```<roles>``` tag. But then the PP Author will need to manually generate the information elsewhere. The problem is that the Role name will xref to the invisible text. So maybe this isn't such a good idea.

In FMT_SMR.1, the PP Author should refer to the roles by their R.BLAH names in FMT_SMR.1:

```
	<f-component cc-id="fmt_smr.1" name="Security Roles">
		<f-element id="fmt-smr-1e1">
			<title>The TSF shall maintain the roles [
				<h:ul>
					<h:li>R.USER: Unprivilged user of the device.</h:li>
					<h:li>R.ADMIN: Authorized administrator of the device.</h:li>
                                        <h:li><selectables>
                                             <selectable id="sel-r-ladmin">R.LADMIN: Lab Administrator</selectable>
                                             <selectable exclusive="yes">No additional roles</selectable> 
                                        </selectables></h:li>.
				</h:ul>
			].
			</title>
			<note role="application">
				These roles are described in <xref to="sec-roles"/>.
			</note>
			<aactivity>
			  <TSS>There are no TSS evaluation activities for this component.</TSS>
			  <Guidance>There are no guidance evaluation activities for this component.</Guidance>
			  <Tests> The evaluator shall cause the TOE to be enrolled into management. The
			        evaluator shall then invoke this mechanism and verify the ability to view that the
				device has been enrolled, and view the management functions that the administrator
				is authorized to perform.</Tests>
			</aactivity>
		</f-element>
	</f-component>
 ```




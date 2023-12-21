21 December 2023

### Assignments
Assignments are specified using the ```<assignable>``` tag:
```xml
	<assignable>list of services for which the TSF is able to initiate communications</assignable>
```
They can be pretty much anywhere in an Element Title, even inside Selections.
```xml
	<selectables>
		<selectable>authentication server</selectable>
		<selectable><assignable>other capabilities</assignable></selectable>
	</selectables>
```
The App Note for the containing Element should include guidance on how to fill out all Assignments.

### Classic Selections
Selections are much more complicated than Assignments. NIAP XML supports two kinds of Selections: Classic Selections and Table-based Selections.

All Selections use the confusingly similar ```<selectables>``` and ```<selectable>``` elements. ```<selectables>``` defines the set of ```<selectable>``` values.
```xml
       <selectables>
           <selectable>The first thing</selectable>
           <selectable>The second thing</selectable>
           <selectable>The last thing</selectable>
       </selectables>
```
Which results in HTML that looks something like this: **[selection:** _The first thing, The second thing. The last thing_**]**.

The semantics of this basic Selection is that you must select at least one thing, and you may select more than one.

##### selection, choose one of
If you want to limit selection to only one item, use the _onlyone_ attribute on the ```<selectables>``` element.

```xml
       <selectables onlyone="yes">
           <selectable>The first thing</selectable>
           <selectable>The second thing</selectable>
           <selectable>The last thing</selectable>
       </selectables>
```
This results in HTML that looks something like this: **[selection, choose one of:** _The first thing, The second thing. The last thing_**]**. This also allows the ST Wizard and the Automation framework to enforce that only one selection is made.

##### Exclusive selections ("None" or "No other things")
If you want to make one selection exclusive, then use the _exclusive_ attribute on the ```<selectable>``` element. 

```xml
       <selectables>
           <selectable>The first thing</selectable>
           <selectable>The second thing</selectable>
           <selectable exclusive="yes">No other thing</selectable>
       </selectables>
```
In this case, if "No other thing" is selected, then no other things can be selected. Usually this is used in a "No other thing" or "None" situation. If there are only two selectables, and one of them is "None," it's preferable to use _exclusive_ rather than _onlyone_ because the case is so obvious that the "choose one of" text is not necessary. The _exclusive_ attribute doesn't produce any extra text, but in that situation it performs as one would expect.

##### _id_ attributes
In order for a selection to be used elsewhere in a dependency or a rule, the ```<selectable>``` must have an _id_ attribute. The _id_ must be unique within the document so it is best include the SFR as part of the name. 

```xml
       <selectables>
           <selectable id="sel-fcs-cop-1-1stthing">The first thing</selectable>
           <selectable id="sel-fcs-cop-1-2ndthing">The second thing</selectable>
           <selectable exclusive="yes">No other thing</selectable>
       </selectables>
```
Elsewhere you could declare a selection-based Component to depend on one of these selections using ```<depends on-sel="sel-fcs-cop-1-1stthing"/>```. See also, [Dependencies](https://github.com/commoncriteria/pp-template/wiki/Dependencies).

##### Formatting a Selection Construct
There are a couple ways to change the appearance of a Selection construct in HTML. 

The _linebreak_ attribute can be used to have the Selections display as a bulleted list.

```xml
       <selectables linebreak="yes">
           <selectable id="sel-fcs-cop-1-1stthing">The first thing</selectable>
           <selectable id="sel-fcs-cop-1-2ndthing">The second thing</selectable>
           <selectable exclusive="yes">No other thing</selectable>
       </selectables>
```
This is displayed something like:
```
       [selection:
             * The first thing
             * The second thing
             * No other thing
       ]
```
The appearance of individual Selections can be modified using the _style_ attribute on the ```<selectable>``` element. This attribute is supposed to be passed along to the underlying HTML ```<li>``` element. Good luck. You're on your own with that one.

##### Non-Selectable Selections
A non-selectable selection is necessary when an SFR is refined by striking through one or more items in a Selection. The items need to be displayed, but can't be selected. For this corner case, use the ```<not-selectable>``` element in place of the ```<selectable>``` element and supply your own text formatting.
```xml
       <selectables="yes">
           <selectable id="sel-fcs-cop-1-1stthing">The first thing</selectable>
           <not-selectable><h:i><h:s>The second thing</h:s></h:i></not-selectable>
           <selectable exclusive="yes">No other thing</selectable>
       </selectables>
```
The second thing should appear in italics with strikethrough, and the ST Wizard knows not to allow the selection.

### Table-based Selections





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

### Selections
Selections are much more complicated than Assignments. NIAP XML supports two kinds of Selections: Classic Selections and Table-based Selections.

#### Classic Selections
Classic Selections use the confusingly similar ```<selectables>``` and ```<selectable>``` elements. ```<selectables>``` defines the set of ```<selectable>``` values.
```xml
       <selectables>
           <selectable>The first thing</selectable>
           <selectable>The second thing</selectable>
           <selectable>The last thing</selectable>
       </seelctables>
```
Which results in html that looks something like this: **[selection:** _The first thing, The second thing. The last thing_**]**


The semantics of this basic Selection is that you must select at least one thing, and you may select more than one.

The framework generates something like [selection: The first thing, The second thing. The last thing]

If you want to limit 



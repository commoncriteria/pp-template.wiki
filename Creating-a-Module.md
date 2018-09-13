# Protection Profile Modules
In the past NIAP used _Extended Packages_ to add requirements to specific functionality that was built on top of a NIAP-recognized base product. 
Extended Packages were useful, but were not considered standard by the Common Criteria community.
For this reason, requirements specific to functionality are now defined using _PP Modules_.


# Getting Started
With regards to the PP Git Framework, a Module is not that different from a regular Protection Profile.
As such, to create a new one, simply clone the pp-template as described in the
[PP Getting Started Page](https://github.com/commoncriteria/pp-template/wiki).
The major differences are the Makefile that is used and the format of the input XML document.

# Makefile
The only significant difference between a Protection Profile Makefile and Module Makefile is the include line.
A PP Makefile includes _$(TRANS)/Helper.make_
````
TRANS?=transforms
# Include if it exists (so people could do set their own settings
-include LocalUser.make
include $(TRANS)/Helper.make
````
while a Module Makefile includes _$(TRANS)/module/Module.make_
````
TRANS?=transforms
# Include if it exists (so people could do set their own settings
-include LocalUser.make
include $(TRANS)/module/Module.make
````

As far as the Makefile and the generic PP framework, that's it.


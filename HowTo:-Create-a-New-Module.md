# Protection Profile Modules
In the past NIAP used _Extended Packages_ to add requirements to specific functionality that was built on top of a NIAP-recognized base product. 
Extended Packages were useful, but were not considered standard by the Common Criteria community.
For this reason, requirements specific to additional functionality are now defined using _PP Modules_.


# Getting Started
With regards to the PP Git Framework, a Module is not that different from a regular Protection Profile.
As such, to create a new one, simply clone the pp-template as described in the
[PP Getting Started Page](https://github.com/commoncriteria/pp-template/wiki).
The major differences are the Makefile that is used and the format of the input XML document.

## Makefile
The only significant difference between a Protection Profile Makefile and Module Makefile is the include line.
A PP Makefile includes _$(TRANS)/Helper.make_
````Make
TRANS?=transforms
# Include if it exists (so people could do set their own settings
-include LocalUser.make
include $(TRANS)/Helper.make
````
while a Module Makefile includes _$(TRANS)/module/Module.make_
````Make
TRANS?=transforms
# Include if it exists (so people could do set their own settings
-include LocalUser.make
include $(TRANS)/module/Module.make
````

As far as the Makefile and the generic layout of the PP Git framework, that's it.

## Live Build Script
Whether you are building a PP, package, or module, you must remove the lines that build the Module (Assuming you cloned the pp-template project to get started).
The lines are
:[here](https://github.com/commoncriteria/pp-template/blob/46b718cac09568c9c9d8fdad80ebf64dde9724b3/.github/workflows/build.yml#L28). 


## Input Format
The format of the Module's input file differs quite drastically from a PP's input file.
This is because the format used by a PP is descriptive---relatively free-formed text marked-up with CC-specific tags and occasionally containing CC-defined structures---while the format used by a Module is prescriptive---a tightly defined structure that guides (or depending on your perspective, limits) PP developers to filling in certain areas.
The Schema for the module is named CCModule.rng and is located in the project's _transforms_ directory within the _schemas_  subdirectory.
If you're using a RelaxNG-aware editor (such as _Oxygen_ , _emacs_, or _atom_) you'll be able to associate the schema with the input document and leverage the editor's tab-completion to figure out what comes next.
If you're not using a RelaxNG-aware editor (and this makes it more difficult) you can use the generated [SchemaDocs](https://commoncriteria.github.io/pp/transforms/CCModule.rng.html).   

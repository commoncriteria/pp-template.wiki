# Modules 
To bring NIAP more inline with the international community, _Protection Profile Extensions_ are being converted to *Protection Profile Modules*.
For the PP XML Development Framework, this is currently a work in progress, so bear with us.
The big changes right now are the extensions are separated into two separate documents: main and SD (supporting documentation). 
Basically all assurance activities are removed from the main and put in the SD.

There are a couple of changes you need to make:
## Makefile Change
To make your project a module, in your project's _Makefile_ include the Module.make file in transforms rather than Helper.make: 
```
TRANS=transforms
-include User.make
include $(TRANS)/Module.make
```
## PPModule
Your main file should conform to `transforms/schemas/CCModule.rng`.



 
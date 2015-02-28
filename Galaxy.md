Some tools have been integrated in galaxy. The complete list is defined in the variable __GALAXY_TOOLS__ in https://github.com/lindenb/jvarkit/blob/master/Makefile

At the time of writing : 

```
GALAXY_TOOLS= vcffilterjs vcftail vcfhead vcftrio vcffilterso groupbygene
```

To compile the tools for galaxy type:

```
make galaxy
```

it will create a tar file named `galaxy-bundle.tar' containing the files to be placed under the 'tools' directory of galaxy.

## See also

* [[GalaxyIntegrationNotebook]]

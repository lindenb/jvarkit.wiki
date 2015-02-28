
**warning**: vcffilterjs is not safe in a public galaxy server because use can access the filesystem through the javascript code.

---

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

you'll need to add the tools in  config/tool_conf.xml

```xml
(...)
</section>
<section id="jvk" name="JVARKIT">
<tool file="jvarkit/vcffilterjs.xml"/>
<tool file="jvarkit/vcfhead.xml"/>
<tool file="jvarkit/vcftail.xml"/>
<tool file="jvarkit/vcffilterso.xml"/>
<tool file="jvarkit/vcftrio.xml"/>
<tool file="jvarkit/vcfgroupbygene.xml"/>
</section>
</toolbox>
```


![leftmenu](http://i.imgur.com/beaUOBZ.jpg) 


## See also

* [[GalaxyIntegrationNotebook]]

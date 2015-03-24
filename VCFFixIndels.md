## Motivation

Fix variants Alleles in VCF (for @SolenaLS)
Works with multiple allele in the ALT column



## Compilation

See also [[Compilation]]

```bash
$ make vcffixindels
```
## Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (filename)</th><td>filename out. Default: stdout</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>


## Example
```bash
$ java -jar dist/vcffixindels.jar input.vcf.gz | grep FIX

2	749862	.	T	TT	94.50	.	AC1=2;AF1=1;DP=13;DP4=0,0,5,8;FQ=-73.5;INDEL;INDELFIXED=CTTTTTT|CTTTTTTT|74954856;IS=13,1.000000;MQ=50;VDB=4.019414e-04	GT:PL:DP:GQ	1/1:135,39,0:13:75


```

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcffixindels/VCFFixIndels.java


## See also

* "Unified Representation of Genetic Variants" http://bioinformatics.oxfordjournals.org/content/early/2015/02/19/bioinformatics.btv112.abstract (hey ! it was published __after__ I wrote this tool !)
* https://github.com/quinlan-lab/vcftidy/blob/master/vcftidy.py
* http://www.cureffi.org/2014/04/24/converting-genetic-variants-to-their-minimal-representation/

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##History

* 2013 : Creation

## License

The project is licensed under the MIT license.



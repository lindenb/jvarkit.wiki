##Motivation

Create a [TreeMap](http://www.cs.umd.edu/hcil/treemap-history/) from one or more VCF.
Ouput is a SVG file.

##Compilation

See also [[Compilation]].

```bash
$  ant vcftreemap
```

##Synopsis

```
$ java -jar dist/vcftreepack.jar -e 'expression' (stdin|vcf1 vcf2 vcf3) > out.svg
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-e 'path1 path2 path3 path4 ...</th><td>A list of observed components. Use option -h to get a list of the available components</td></tr>
<tr><th>-x {width}x{height}</th><td>dimension of the output rectangle. default:1000x1000</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/treepack/VcfTreePack.java

##Example

```bash
$ echo 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 22 X Y MT |\
tr " " "\n" |\
awk '{printf("ftp://ftp.ncbi.nih.gov/snp/organisms/human_9606/VCF/ByPopulation/YRI-1412-%s.vcf.gz\n",$1);}' |\
xargs java -jar dist/vcftreepack.jar -e 'sample genotype' -x 5000x5000 > output.svg
```
![sample/genotype](https://pbs.twimg.com/media/BeR15u-CAAAwE9Z.png:large)

##See also

* [[BamTreePack]]
* http://www.cs.umd.edu/hcil/treemap-history/

##History

* 2014: Creation


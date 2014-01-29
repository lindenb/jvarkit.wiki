##Motivation

Creates a genome + Map of the world.

Input is a BED file: chrom/start/end/country:


See also [[Compilation]].

```bash
$  ant worldmapgenome
```

##Synopsis

```
$ java -jar dist/worldmapgenome.jar -R (ref.fasta) (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-R (ref) fasta </th><td>reference file indexed with samtools. Required.</td></tr>
<tr><th>-w (int: size)</th><td>square size default:1000.</td></tr>
<tr><th>-o (file.jpg)</th><td>ouput file. Required.</td></tr>
<tr><th>-T</th><td>just list countries and exit..</td></tr>
<tr><th>-u (uri)</th><td>URL world SVG map. Default is: http://upload.wikimedia.org/wikipedia/commons/7/76/World_V2.0.svg.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/circular/WorldMapGenome.java

##Example

```
head map.bed

1	141535	143008	taiwan
1	564463	570304	china
1	564463	570304	china
1	564463	564813	canada
1	564510	569779	estonia
1	564510	569779	estonia
1	564510	569170	germany
1	564633	569139	italy
1	564660	565200	iran
1	564733	569130	brazil
1	564776	569431	mexico
```

##Compilation


```bash
$  cat map.bed |\
     java -jar dist/worldmapgenome.jar \
     -u World_V2.0.svg \
     -w 2000 -o ~/ouput.jpg \
     -R human_g1k_v37.fasta

```
![worldmapgenome](https://pbs.twimg.com/media/BfGE0X4CMAAfRAR.jpg)

##See also

* https://twitter.com/yokofakun/status/428269474869817344
* https://twitter.com/GenomeBrowser/status/426398651103997953

##History

* 2014: Creation


##Motivation

Plot a Hilbert Curve ( http://en.wikipedia.org/wiki/Hilbert_curve ) from a VCF file. 

##Compilation

See also [[Compilation]].

```bash
$  make vcf2hilbert
```

##Synopsis

```
$ java -jar dist/vcf2hilbert.jar [optins] (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (file.png) </th><td>output file (required)</td></tr>
<tr><th>-w (int)</th><td>image width.</td></tr>
<tr><th>-r (float)</th><td>radius width.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/VcfToHilbert.java

##Example

```bash
$  $ curl -s "http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/technical/working/20140123_NA12878_Illumina_Platinum/NA12878.wgs.illumina_platinum.20140404.snps_v2.vcf.gz" | gunzip -c |\
 java -jar dist/vcf2hilbert.jar  -r 1.1 -w 1000 -o hilbert.png

```

## Contribute

- Issue Tracker: http://github.com/lindenb/jvarkit/issues`
- Source Code: http://github.com/lindenb/jvarkit

##See also

*  http://en.wikipedia.org/wiki/Hilbert_curve

##History

* 2015 : Creation

## License

The project is licensed under the MIT license.


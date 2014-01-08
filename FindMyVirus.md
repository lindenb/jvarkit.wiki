##Motivation

For Adrien Leger.

Experiment about VIRUS and HOST cell.

Split a paired BAM by categories (virus-only, host-only, host+virus, unmapped... )

BAM statistics for VIRUS and HOST chromosomes.


##Compilation

See also [[Compilation]].

```bash
$  ant findmyvirus
```

##Usage

```
$ java -jar dist/findmyvirus.jar -o file -V virus_chr1 -V virus_chr2 (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (file)</th><td>bam out prefix</td></tr>
<tr><th>-V (name)</th><td>virus chrom name (may be called multiple times)</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/mem/FindMyVirus.java

##Example

```bash
$  java -jar dist/findmyvirus.jar -o category in.bam
```

##See also

* 

##History

* 2014: Creation

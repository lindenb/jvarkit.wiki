##Motivation
Generate some statistics from a VCF.
The output is an (x)HTML file that can be processed/formatted using a XSLT stylesheet 

##Compilation

See also [[Compilation]].

```bash
$ make vcfstats
```


##Usage

```
$ java -jar dist/vcfstats.jar (stdin|file.vcf) > result.xml 
```
```
$ java -jar dist/vcfstats.jar -o result.xml  (stdin|file1.vcf) > file2.vcf
```


##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-o (file.xml) </th><td>output filename . If set, the original VCF will be printed to stdout. Optional.</td></tr>
<tr><th>-h</th><td>get help (this screen)</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level .</td></tr>
</table>

##Source Code

main code at: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/vcfstats/VcfStats.java

##Example

```bash
$ curl -k "https://raw.github.com/arq5x/gemini/master/test/test4.vep.snpeff.vcf" |\
  java -jar dist/vcfstats.jar |\
  xmllint --format -
```
```html
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:j="https://github.com/lindenb/jvarkit/wiki/VcfStats">
  <head>
    <meta name="version" content="350287a672873076beab8c0e9b2e5b1c39581995"/>
    <meta name="input" content="stdin"/>
    <meta name="date" content="Thu Dec 12 20:53:45 CET 2013"/>
    <style>table { border-collapse:collapse;width:100%;}
table,th, td { border: 1px solid black; }
</style>
  </head>
  <body>
    <div>Chromosomes :  [<a href="#chrom_chr10">chr10</a> ] [<a href="#chrom_chr16">chr16</a> ]</div>
    <div>Samples :  [<a href="#sample_M10475">M10475</a> ] [<a href="#sample_M10478">M10478</a> ] [<a href="#sample_M10500">M105
00</a> ] [<a href="#sample_M128215">M128215</a> ]</div>
    <div j:title="General">
      <h2>General</h2>
      <div>
        <h4>Counts</h4>
        <table j:title="counts">
          <thead>
            <caption>Counts</caption>
            <tr>
              <th>Key</th>
              <th>Count</th>
            </tr>
          </thead>
          <tr>
            <th>num.dictionary.chromosomes</th>
            <td>93</td>
(...)
```

##See also

* http://vcftools.sourceforge.net/perl_module.html#vcf-stats
* http://vcftools.sourceforge.net/htslib.html#stats


##History

* 2013-12-11: Creation
* 2013-12-12: Moved from XML to (x)HTML
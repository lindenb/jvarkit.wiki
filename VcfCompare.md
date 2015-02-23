##Motivation

Compares two VCF files, output a HTML file.

##Compilation

See also [[Compilation]].

```bash
$ make vcfcompare.jar
```
##Usage

```
$ java -jar dist/vcfcompare.jar file1.vcf file2.vcf 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-M (int)</th><td>Max records in RAM. Optional</td></tr>
<tr><th>-T (dir)</th><td>add temporary directory. Optional.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvark
it/tools/vcfcmp/VCFCompare.java

##Example

```bash
$ java -jar dist/vcfcompare.jar \
    "https://raw.github.com/arq5x/gemini/master/test/test4.vep.snpeff.vcf" \
    "https://raw.github.com/arq5x/gemini/master/test/test5.vep.snpeff.vcf"
```
<div>
<dl>
<dt>Sample(s) for https://raw.github.com/arq5x/gemini/master/test/test4.vep.snpeff.vcf.</dt>
<dd>
<ol/>
</dd>
<dt>Sample(s) for https://raw.github.com/arq5x/gemini/master/test/test5.vep.snpeff.vcf.</dt>
<dd>
<ol/>
</dd>
<dt>Common Sample(s).</dt>
<dd>
<ol>
<li>M10475</li>
<li>M10478</li>
<li>M10500</li>
<li>M128215</li>
</ol>
</dd>
</dl>
</div>
<div>
<table>
<thead>
<caption>Differences</caption>
<tr>
<th>Key</th>
<th>Count</th>
</tr>
</thead>
<tbody>
<tr>
<td>variation.unique.to.second.file</td>
<td>6</td>
</tr>
<tr>
<td>variation.unique.to.first.file</td>
<td>6</td>
</tr>
<tr>
<td>variation.in.both.files</td>
<td>3</td>
</tr>
<tr>
<td>count.variations</td>
<td>15</td>
</tr>
</tbody>
</table>
</div>
<div>
<table>
<thead>
<caption>M10475</caption>
<tr>
<th>Key</th>
<th>Count</th>
</tr>
</thead>
<tbody>
<tr>
<td>same.genotype</td>
<td>3</td>
</tr>
<tr>
<td>same.genotype.HOM_REF</td>
<td>2</td>
</tr>
<tr>
<td>same.genotype.HOM_VAR</td>
<td>1</td>
</tr>
</tbody>
</table>
</div>
<div>
<table>
<thead>
<caption>M10478</caption>
<tr>
<th>Key</th>
<th>Count</th>
</tr>
</thead>
<tbody>
<tr>
<td>same.genotype</td>
<td>3</td>
</tr>
<tr>
<td>same.genotype.HOM_REF</td>
<td>1</td>
</tr>
<tr>
<td>same.genotype.HOM_VAR</td>
<td>2</td>
</tr>
</tbody>
</table>
</div>
<div>
<table>
<thead>
<caption>M10500</caption>
<tr>
<th>Key</th>
<th>Count</th>
</tr>
</thead>
<tbody>
<tr>
<td>same.genotype</td>
<td>3</td>
</tr>
<tr>
<td>same.genotype.HOM_REF</td>
<td>1</td>
</tr>
<tr>
<td>same.genotype.HOM_VAR</td>
<td>2</td>
</tr>
</tbody>
</table>
</div>
<div>
<table>
<thead>
<caption>M128215</caption>
<tr>
<th>Key</th>
<th>Count</th>
</tr>
</thead>
<tbody>
<tr>
<td>same.genotype.HET</td>
<td>1</td>
</tr>
<tr>
<td>same.genotype</td>
<td>3</td>
</tr>
<tr>
<td>same.genotype.HOM_REF</td>
<td>1</td>
</tr>
<tr>
<td>same.genotype.HOM_VAR</td>
<td>1</td>
</tr>
</tbody>
</table>
</div>

##See also

* [[Vcfcomparegt]]

##History

* 2013: Creation


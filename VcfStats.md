##Motivation
Generate some statistics from a VCF.
The output is an XML file that can be processed/formatted using a XSLT stylesheet (for example, that one : https://github.com/lindenb/jvarkit/blob/master/src/main/resources/xsl/vcfstats2html.xsl )

##Compilation

See also [[Compilation]].

```bash
$  ant vcfstats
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
```xml
<?xml version="1.0" encoding="UTF-8"?>
<vcf-statistics version="314bf88924a4003e6d6189ad3280d8b4df485aa1" input="stdin" date="Thu Dec 12 16:20:14 CET 2013">
  <section name="General">
    <statistics name="general" description="general">
      <counts name="general" description="General" keytype="string">
        <property key="num.dictionary.chromosomes">93</property>
        <property key="num.seen.chromosomes">2</property>
        <property key="bi.allelic">9</property>
        <property key="variant.transitions">8</property>
        <property key="variant.substitutions">9</property>
        <property key="num.samples">4</property>
        <property key="num.variants">9</property>
      </counts>
      <data-table name="alternate-alleles" description="Number of alternal alleles" keytype="int">
        <property key="1">9</property>
      </data-table>
      <data-table name="depth" description="Coverage/Depth" keytype="string">
        <property key="[0-5[">3</property>
        <property key="[10-15[">1</property>
        <property key="[120-125[">1</property>
        <property key="[165-170[">1</property>
        <property key="[185-190[">1</property>
        <property key="[235-240[">1</property>
        <property key="[260-265[">1</property>
      </data-table>
      <data-table name="Quality" description="Quality" keytype="string">
        <property key="[30-35[">1</property>
        <property key="[35-40[">1</property>
        <property key="[40-45[">1</property>
        <property key="[65-70[">1</property>
        <property key="[85-90[">1</property>
        <property key="[120-125[">1</property>
        <property key="[570-575[">1</property>
        <property key="[1045-1050[">1</property>
        <property key="[3400-3405[">1</property>
      </data-table>
      <!--No prediction for SnpEff available-->
      <chart name="Vep" description="predictions for Vep" keytype="SO">
        <property key="SO:0001619" label="nc_transcript_variant">10</property>
        <property key="SO:0001627" label="intron_variant">20</property>
        <property key="SO:0001587" label="stop_gained">6</property>
        <property key="SO:0001578" label="stop_lost">1</property>
        <property key="SO:0001583" label="missense_variant">8</property>
        <property key="SO:0001792" label="non_coding_exon_variant">3</property>
        <property key="SO:0001632" label="downstream_gene_variant">8</property>
        <property key="SO:0001631" label="upstream_gene_variant">13</property>
      </chart>
    </statistics>
  </section>
  <section name="Sample">
    <statistics name="M10475" description="Sample M10475" sample="M10475">
      <counts name="general" description="General" keytype="string">
        <property key="genotype.transitions">1</property>
        <property key="genotype.hom">5</property>
        <property key="genotype.hom.ref">3</property>
        <property key="genotype.het">1</property>
        <property key="bi.allelic">9</property>
        <property key="genotype.hom.var">2</property>
        <property key="genotype.substitutions">3</property>
        <property key="num.variants">9</property>
      </counts>
      <data-table name="depth" description="Coverage/Depth" keytype="string">
        <property key="[0-5[">1</property>
        <property key="[25-30[">1</property>
        <property key="[35-40[">1</property>
        <property key="[40-45[">1</property>
        <property key="[65-70[">1</property>
        <property key="[70-75[">1</property>
      </data-table>
      <data-table name="Quality" description="Quality" keytype="string">
        <property key="[5-10[">1</property>
        <property key="[55-60[">1</property>
        <property key="[60-65[">1</property>
        <property key="[85-90[">1</property>
        <property key="[95-100[">2</property>
      </data-table>
      <!--No prediction for SnpEff available-->
      <chart name="Vep" description="predictions for Vep" keytype="SO">
        <property key="SO:0001619" label="nc_transcript_variant">10</property>
        <property key="SO:0001627" label="intron_variant">20</property>
        <property key="SO:0001587" label="stop_gained">6</property>
        <property key="SO:0001578" label="stop_lost">1</property>
        <property key="SO:0001583" label="missense_variant">8</property>
        <property key="SO:0001792" label="non_coding_exon_variant">3</property>
        <property key="SO:0001632" label="downstream_gene_variant">8</property>
        <property key="SO:0001631" label="upstream_gene_variant">13</property>
      </chart>
    </statistics>
    <statistics name="M10478" description="Sample M10478" sample="M10478">
      <counts name="general" description="General" keytype="string">
        <property key="genotype.transitions">2</property>
        <property key="genotype.hom">6</property>
        <property key="genotype.hom.ref">2</property>
        <property key="genotype.het">2</property>
        <property key="bi.allelic">9</property>
        <property key="genotype.hom.var">4</property>
        <property key="genotype.substitutions">6</property>
        <property key="num.variants">9</property>
      </counts>
      <data-table name="depth" description="Coverage/Depth" keytype="string">
        <property key="[0-5[">3</property>
        <property key="[10-15[">1</property>
        <property key="[25-30[">1</property>
        <property key="[30-35[">1</property>
        <property key="[35-40[">1</property>
        <property key="[55-60[">1</property>
      </data-table>
      <data-table name="Quality" description="Quality" keytype="string">
        <property key="[0-5[">2</property>
        <property key="[5-10[">2</property>
        <property key="[45-50[">1</property>
        <property key="[75-80[">1</property>
        <property key="[95-100[">2</property>
      </data-table>
      <!--No prediction for SnpEff available-->
      <chart name="Vep" description="predictions for Vep" keytype="SO">
        <property key="SO:0001619" label="nc_transcript_variant">10</property>
        <property key="SO:0001627" label="intron_variant">20</property>
        <property key="SO:0001587" label="stop_gained">6</property>
        <property key="SO:0001578" label="stop_lost">1</property>
        <property key="SO:0001583" label="missense_variant">8</property>
        <property key="SO:0001792" label="non_coding_exon_variant">3</property>
        <property key="SO:0001632" label="downstream_gene_variant">8</property>
        <property key="SO:0001631" label="upstream_gene_variant">13</property>
      </chart>
    </statistics>
    <statistics name="M10500" description="Sample M10500" sample="M10500">
      <counts name="general" description="General" keytype="string">
        <property key="genotype.transitions">2</property>
        <property key="genotype.hom">6</property>
        <property key="genotype.hom.ref">2</property>
        <property key="genotype.het">2</property>
        <property key="bi.allelic">9</property>
        <property key="genotype.hom.var">4</property>
        <property key="genotype.substitutions">6</property>
        <property key="num.variants">9</property>
      </counts>
      <data-table name="depth" description="Coverage/Depth" keytype="string">
        <property key="[0-5[">3</property>
        <property key="[20-25[">2</property>
        <property key="[40-45[">1</property>
        <property key="[60-65[">1</property>
        <property key="[65-70[">1</property>
      </data-table>
      <data-table name="Quality" description="Quality" keytype="string">
        <property key="[0-5[">3</property>
        <property key="[55-60[">1</property>
        <property key="[65-70[">1</property>
        <property key="[95-100[">3</property>
      </data-table>
      <!--No prediction for SnpEff available-->
      <chart name="Vep" description="predictions for Vep" keytype="SO">
        <property key="SO:0001619" label="nc_transcript_variant">10</property>
        <property key="SO:0001627" label="intron_variant">20</property>
        <property key="SO:0001587" label="stop_gained">6</property>
        <property key="SO:0001578" label="stop_lost">1</property>
        <property key="SO:0001583" label="missense_variant">8</property>
        <property key="SO:0001792" label="non_coding_exon_variant">3</property>
        <property key="SO:0001632" label="downstream_gene_variant">8</property>
        <property key="SO:0001631" label="upstream_gene_variant">13</property>
      </chart>
    </statistics>
    <statistics name="M128215" description="Sample M128215" sample="M128215">
      <counts name="general" description="General" keytype="string">
        <property key="genotype.transitions">1</property>
        <property key="genotype.hom">7</property>
        <property key="genotype.hom.ref">4</property>
        <property key="genotype.het">1</property>
        <property key="bi.allelic">9</property>
        <property key="genotype.hom.var">3</property>
        <property key="genotype.substitutions">4</property>
        <property key="num.variants">9</property>
      </counts>
      <data-table name="depth" description="Coverage/Depth" keytype="string">
        <property key="[0-5[">3</property>
        <property key="[30-35[">1</property>
        <property key="[40-45[">1</property>
        <property key="[55-60[">1</property>
        <property key="[65-70[">1</property>
        <property key="[145-150[">1</property>
      </data-table>
      <data-table name="Quality" description="Quality" keytype="string">
        <property key="[0-5[">2</property>
        <property key="[5-10[">1</property>
        <property key="[75-80[">1</property>
        <property key="[95-100[">4</property>
      </data-table>
      <!--No prediction for SnpEff available-->
      <chart name="Vep" description="predictions for Vep" keytype="SO">
        <property key="SO:0001619" label="nc_transcript_variant">10</property>
        <property key="SO:0001627" label="intron_variant">20</property>
        <property key="SO:0001587" label="stop_gained">6</property>
        <property key="SO:0001578" label="stop_lost">1</property>
        <property key="SO:0001583" label="missense_variant">8</property>
        <property key="SO:0001792" label="non_coding_exon_variant">3</property>
        <property key="SO:0001632" label="downstream_gene_variant">8</property>
        <property key="SO:0001631" label="upstream_gene_variant">13</property>
      </chart>
    </statistics>
  </section>
  <section name="Chromosomes">
    <statistics name="chr10" description="Chromosome chr10" chromosome="chr10" length="135534747">
      <counts name="general" description="General" keytype="string">
        <property key="bi.allelic">8</property>
        <property key="variant.transitions">7</property>
        <property key="variant.substitutions">8</property>
        <property key="num.variants">8</property>
      </counts>
      <data-table name="alternate-alleles" description="Number of alternal alleles" keytype="int">
        <property key="1">8</property>
      </data-table>
      <data-table name="depth" description="Coverage/Depth" keytype="string">
        <property key="[0-5[">3</property>
        <property key="[10-15[">1</property>
        <property key="[120-125[">1</property>
        <property key="[165-170[">1</property>
        <property key="[185-190[">1</property>
        <property key="[235-240[">1</property>
      </data-table>
      <data-table name="Quality" description="Quality" keytype="string">
        <property key="[30-35[">1</property>
        <property key="[35-40[">1</property>
        <property key="[40-45[">1</property>
        <property key="[65-70[">1</property>
        <property key="[85-90[">1</property>
        <property key="[120-125[">1</property>
        <property key="[1045-1050[">1</property>
        <property key="[3400-3405[">1</property>
      </data-table>
      <!--No prediction for SnpEff available-->
      <chart name="Vep" description="predictions for Vep" keytype="SO">
        <property key="SO:0001619" label="nc_transcript_variant">9</property>
        <property key="SO:0001627" label="intron_variant">19</property>
        <property key="SO:0001587" label="stop_gained">6</property>
        <property key="SO:0001578" label="stop_lost">1</property>
        <property key="SO:0001583" label="missense_variant">6</property>
        <property key="SO:0001792" label="non_coding_exon_variant">2</property>
        <property key="SO:0001632" label="downstream_gene_variant">5</property>
        <property key="SO:0001631" label="upstream_gene_variant">13</property>
      </chart>
    </statistics>
    <statistics name="chr16" description="Chromosome chr16" chromosome="chr16" length="90354753">
      <counts name="general" description="General" keytype="string">
        <property key="bi.allelic">1</property>
        <property key="variant.transitions">1</property>
        <property key="variant.substitutions">1</property>
        <property key="num.variants">1</property>
      </counts>
      <data-table name="alternate-alleles" description="Number of alternal alleles" keytype="int">
        <property key="1">1</property>
      </data-table>
      <data-table name="depth" description="Coverage/Depth" keytype="string">
        <property key="[260-265[">1</property>
      </data-table>
      <data-table name="Quality" description="Quality" keytype="string">
        <property key="[570-575[">1</property>
      </data-table>
      <!--No prediction for SnpEff available-->
      <chart name="Vep" description="predictions for Vep" keytype="SO">
        <property key="SO:0001619" label="nc_transcript_variant">1</property>
        <property key="SO:0001627" label="intron_variant">1</property>
        <property key="SO:0001583" label="missense_variant">2</property>
        <property key="SO:0001792" label="non_coding_exon_variant">1</property>
        <property key="SO:0001632" label="downstream_gene_variant">3</property>
      </chart>
    </statistics>
  </section>
</vcf-statistics>
```

##See also

* http://vcftools.sourceforge.net/perl_module.html#vcf-stats
* http://vcftools.sourceforge.net/htslib.html#stats


##History

* 2013-12-12: Creation
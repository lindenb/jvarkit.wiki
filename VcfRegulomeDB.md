##Motivation

Annotate a VCF with the Regulome data (http://regulome.stanford.edu/)

##Compilation

See also [[Compilation]].

```bash
$  ant vcfregulomedb
```

##Synopsis

```
$ java -jar dist/vcfregulomedb.jar -b regulomedb.bed.gz (options) (stdin|file) 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-b (file)</th><td>(regulome bed file indexed with tabix). See below </td></tr>
<tr><th>-T (string)</th><td>tag in vcf INFO. Default:REGULOMEDB</td></tr>
<tr><th>-x (int) base pairs.</th><td>look.for data around the variation +/- 'x' default:5</td></tr>
<tr><th>-r (regex-pattern)</th><td>if defined, only accept the rank matching the regular expression. Optional.</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
<tr><th>--doap</th><td>prints a DOAP+XML description of the program and exit</td></tr>
</table>

##Building the Tabix File for regulomeDB:
```bash
(for S in 1 2 3 4 5 6 ; do curl -s "http://regulome.stanford.edu/downloads/RegulomeDB.dbSNP132.Category${S}.txt.gz"  | gunzip -c |  cut -f 1,2,5 | sed -e 's/^chrX/23/'  -e 's/^chr//'  | awk -F ' ' '{printf("%s\t%d\t%s\t%s\n",$1,int($2)-1,$2,$3);}' | uniq ; done)| LC_ALL=C sort -t ' ' -k1,1n -k2,2n -k3,3n |  sed 's/^23/X/' | bgzip -c > regulomeDB.bed.gz && tabix  -p bed -f regulomeDB.bed.gz 
```
##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/VcfRegulomeDB.java

##Example

```bash
$   curl -kLs "https://raw.githubusercontent.com/arq5x/gemini/master/test/ALL.wgs.phase1_release_v3.20101123.snps_indels_sv.sites.snippet.snpEff.vcf" |\
   java -jar dist/vcfstripannot.jar -k '*' |\
   java -jar dist/vcfregulomedb.jar -b regulomeDB.bed.gz -x 10  |\
   grep -i REGU | head

##INFO=<ID=REGULOMEDB,Number=.,Type=String,Description="Format: Position|Distance|Rank">
##VcfRegulomeDB CmdLine=-b regulomeDB.bed.gz -x 10
##VcfRegulomeDB Version=235a18b083ea15c4ad94060de512f1edc74cec42
1	10583	rs58108140	G	A	100	PASS	REGULOMEDB=10582|0|5
1	13327	rs144762171	G	C	100	PASS	REGULOMEDB=13326|0|6
1	13980	rs151276478	T	C	100	PASS	REGULOMEDB=13971|8|6,13979|0|6,13980|1|6
1	46402	.	C	CTGT	31	PASS	REGULOMEDB=46402|1|6
1	55164	rs3091274	C	A	100	PASS	REGULOMEDB=55163|0|6
1	55299	rs10399749	C	T	100	PASS	REGULOMEDB=55298|0|6
1	55313	rs182462964	A	T	100	PASS	REGULOMEDB=55321|9|6
1	55326	rs3107975	T	C	100	PASS	REGULOMEDB=55321|4|6,55325|0|6
1	55330	rs185215913	G	A	100	PASS	REGULOMEDB=55321|8|6,55325|4|6

```

Those SNP can be seen at:

* http://regulome.stanford.edu/snp/chr1/10582
* http://regulome.stanford.edu/snp/chr1/13326
* http://regulome.stanford.edu/snp/chr1/13971
* http://regulome.stanford.edu/snp/chr1/46402
* etc...


##See also

* http://regulome.stanford.edu/

##History

* 2014: Creation


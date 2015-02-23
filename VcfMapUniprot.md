##Motivation

Map uniprot features on VCF annotated with **VEP** or **SNPEff**. Amino Acid position and Ensembl ENST must be present.

##Compilation

See also [[Compilation]].

```bash
$ make vcfmapuniprot
```


##Synopsis

```
$ java -jar dist/vcfmapuniprot.jar (stdin|file.vcf) > out.vcf 
```

##Options

<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><th>-t (taxon-id)</th><td>default:9606</td></tr>
<tr><th>-w (milliSec)</th><td>wait between two uniprot queries : -1 = no-wait. default:1000</td></tr>
<tr><th>-h</th><td>get help (this screen) and exit.</td></tr>
<tr><th>-v</th><td>print version and exit.</td></tr>
<tr><th>-L (level)</th><td>log level. One of java.util.logging.Level . Optional.</td></tr>
</table>

##Source Code

Main code is: https://github.com/lindenb/jvarkit/blob/master/src/main/java/com/github/lindenb/jvarkit/tools/misc/VcfMapUniprot.java

##Example

```
$  java -jar dist/vcfmapuniprot.jar.jar < in.vep.vcf |\
grep -i uniprot |\
cut -f 1,2,8 |
fold -w 80
##INFO=<ID=UNIPROT,Number=.,Type=String,Description="Uniprot Features. Format: A
CN|START|END|DESC|TYPE|ENSGENE|POSAA">
##VcfMapUniprotCmdLine=-w -1
##VcfMapUniprotVersion=623fe218aff96b5b9c3699420129ffc67b2f3739
X	100653412	AC1=1;AF1=0.5;CAPTURE=100653348|100653565|107.42|23.0|19
1.0|218|0|100;CSQ=A|ENSG00000257529|ENST00000409338|Transcript|intron_variant|||
|||||||||,A|ENSG00000102393|ENST00000479445|Transcript|downstream_gene_variant||
||||||GLA|2946|||,A|ENSG00000241343|ENST00000465340|Transcript|downstream_gene_v
ariant||||||||RPL36A|4572|||,A|ENSG00000241343|ENST00000392994|Transcript|downst
ream_gene_variant||||||||RPL36A|2631|||,A|ENSG00000241343|ENST00000427805|Transc
ript|downstream_gene_variant|||||||NM_021029.5|RPL36A|2307|||,A|ENSG00000102393|
ENST00000468823|Transcript|downstream_gene_variant||||||||GLA|92|||,A|ENSG000002
41343|ENST00000471855|Transcript|downstream_gene_variant||||||||RPL36A|2629|||,A
|ENSG00000102393|ENST00000218516|Transcript|synonymous_variant|967|945|315|D|gaC
/gaT||NM_000169.2|GLA||||,A|ENSG00000241343|ENST00000465744|Transcript|downstrea
m_gene_variant||||||||RPL36A|2629|||,A|ENSG00000102393|ENST00000493905|Transcrip
t|non_coding_exon_variant&nc_transcript_variant|833|||||||GLA||||,A|ENSG00000241
343|ENST00000553110|Transcript|downstream_gene_variant||||||||RPL36A|2307|||,A|E
NSG00000102393|ENST00000486121|Transcript|downstream_gene_variant||||||||GLA|484
|||,A|ENSG00000241343|ENST00000489407|Transcript|downstream_gene_variant||||||||
RPL36A|2629|||,A|ENSG00000257529|ENST00000409170|Transcript|intron_variant||||||
||||||,A|ENSG00000102393|ENST00000480513|Transcript|downstream_gene_variant|||||
|||GLA|388|||,A|ENSG00000241343|ENST00000372849|Transcript|downstream_gene_varia
nt||||||||RPL36A|2638|||,A|ENSG00000102393|ENST00000466414|Transcript|non_coding
_exon_variant&nc_transcript_variant|271|||||||GLA||||;DP=175;DP4=45,37,51,39;EFF
=downstream_gene_variant(MODIFIER||||106|RPL36A|protein_coding|CODING|ENST000005
53110||1),downstream_gene_variant(MODIFIER||||142|RPL36A|protein_coding|CODING|E
NST00000427805||1),downstream_gene_variant(MODIFIER|||||GLA|processed_transcript
|CODING|ENST00000468823||1),downstream_gene_variant(MODIFIER|||||GLA|processed_t
ranscript|CODING|ENST00000479445||1),downstream_gene_variant(MODIFIER|||||GLA|pr
ocessed_transcript|CODING|ENST00000480513||1),downstream_gene_variant(MODIFIER||
|||GLA|processed_transcript|CODING|ENST00000486121||1),downstream_gene_variant(M
ODIFIER|||||RPL36A|processed_transcript|CODING|ENST00000471855||1),downstream_ge
ne_variant(MODIFIER|||||RPL36A|retained_intron|CODING|ENST00000465340||1),downst
ream_gene_variant(MODIFIER|||||RPL36A|retained_intron|CODING|ENST00000465744||1)
,downstream_gene_variant(MODIFIER|||||RPL36A|retained_intron|CODING|ENST00000489
407||1),intron_variant(MODIFIER||||88|RPL36A|protein_coding|CODING|ENST000004093
38|3|1),non_coding_exon_variant(MODIFIER|||||GLA|processed_transcript|CODING|ENS
T00000466414|1|1),non_coding_exon_variant(MODIFIER|||||GLA|processed_transcript|
CODING|ENST00000493905|7|1),synonymous_variant(LOW|SILENT|gaC/gaT|D315|429|GLA|p
rotein_coding|CODING|ENST00000218516|6|1);EVS_AAMAF=0.0;EVS_AVGSAMPLEREADDEPTH=1
59;EVS_CLINICALLINK=unknown;EVS_CONSERVATIONSCORE=1.0;EVS_CONSERVATIONSCOREGERP=
3.3;EVS_GENELIST=GLA,RPL36A-HNRNPH2;EVS_GWASPUBMEDIDS=unknown;EVS_ONEXOMECHIP=fa
lse;EVS_RSIDS=rs151208856;EVS_TOTALMAF=0.0095;EVS_UAMAF=0.0149;FQ=225;GERP_SCORE
=3.27;MQ=48;POLYX=1;PV4=0.88,0.32,1.5e-06,1;RPB=3.269642e+00;UNIPROT=P06280|379| <====
390||strand|ENST00000218516|379,P06280|378|382||disulfide_bond|ENST00000218516|3 <====
79,P06280|32|429|Alpha-galactosidase_A|chain|ENST00000218516|379;VDB=5.026106e-1 <====
3
```

##See also

* [[MapUniProtFeatures]]

##History

* 2013: Creation


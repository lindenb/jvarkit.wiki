##Motivation

Sort  a **VCF** using the order defined by the indexed **Reference genome**.
It also set the `##format=` header as the first line of the VCF.

##Compilation

see also [[Compilation]]

```bash
ant sortvcfonref
```

##Options
<table>
<tr><th>Option</th><th>Description</th></tr>
<tr><td>IN=File</td><td>VCF file (or stdin).</td></tr>
<tr><td>OUT=File</td><td>output file (or stdout).</td></tr>
<tr><td>REF=File</td><td> Reference file (Indexed with picard).  Required.</td></tr>
</table>

##Example

```bash
cat input.vcf |\
   java -jar dist/sortvcfonref.jar  REF=ref.fa |\
   bgzip -c > result.vcf.gz && \
   tabix -p vcf -f result.vcf.gz
```

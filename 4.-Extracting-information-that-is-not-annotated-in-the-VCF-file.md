## Extracting information that is not annotated in the VCF file

### AF
If the AF is not annotated in the VCF file, we suggest using the BCFtools [+fill-tags plugin](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html) where it can calculate the AF for each population. The +fill-tags plugin can compute the AF in the INFO column of the VCF file when it is provided with the list of samples and which population they belong to. The command can be piped to the [BCFtools "query" command](http://samtools.github.io/bcftools/bcftools.html#query) so that it can be extracted together into a tab-delimited file.

Here is an example of a BCFtools computing the AF of two populations, POP1 and POP2:
```
bcftools +fill-tags input.vcf.gz -- --tags AF --samples-file list_of_samples.txt | bcftools query --format '%CHROM:%POS\t%ID\t%REF\t%ALT\t%INFO/AA\t%INFO/CADD_PHRED\t%INFO/AF_POP1\t%INFO/AF_POP2\n' --print-header > output.txt

```

### AA and CADD_PHRED
This tool allows users to supplement the AA and CADD_PHRED information using the `--vep-file` flag if these fields are missing from the VCF file. AA and CADD_PHRED should be annotated using the command line [Ensembl VEP](https://asia.ensembl.org/info/docs/tools/vep/script/index.html)'s [AncestralAllele plugin](https://github.com/Ensembl/VEP_plugins/blob/release/101/AncestralAllele.pm) and [CADD plugin](https://github.com/Ensembl/VEP_plugins/blob/release/101/CADD.pm), respectively. The `--vep-file` should be a tab-delimited file.

Here's an example of a VEP command used to annotate a VCF file's AA and CADD_PHRED information: 
```
vep -i input.vcf.gz --plugin CADD,whole_genome_SNVs.tsv.gz --plugin AncestralAllele,homo_sapiens_ancestor_GRCh37_e71.fa.gz --tab --fields "Location,Uploaded_variation,AA,CADD_PHRED" -o output.txt
```
It is not required for the "Uploaded_variation" column, which indicates the SNP ID, to be included in the VEP-generated file. You can chose to include the "Uploaded_variation" if you feel that the "ID" column in the VCF file is not updated. If you chose to include the "Uploaded_variation" column, the "ID" field should be excluded from the `--input-file` file. 

We have created test files for you to try out. These test files take into account different scenarios where the AA and/or CADD_PHRED fields may be missing from the VCF file.

Supplemented using VEP | Command
-----------------------|--------
AA | `finemav -i VCF_no_AA.txt -x output -r hg19 -v VEP_AA.txt`
CADD_PHRED | `finemav -i VCF_no_CADDPHRED.txt -x output -r hg19 -v VEP_CADDPHRED.txt`
AA, CADD_PHRED | `finemav -i VCF_no_AA_CADDPHRED.txt -x output -r hg19 -v VEP_AA_CADDPHRED.txt`
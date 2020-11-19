## Running *FineMAV*

### Checklist of fields that need to be provided
For the program to work, the input file (e.g. *VCF_AllFields.txt*) should contain the following fields in a tab-delimited format with the field names as the header:

Fields | Description | Mandatory VCF column
-------|-------------|--------------------
CHROM:POS | Chromosome number:position | Yes
ID | Identifier | Yes
REF | Reference allele | Yes
ALT | Alternative allele (this version can only use biallelic SNPs) | Yes
AA | Ancestral allele | No
CADD_PHRED | PHRED-scaled Combined Annotation Dependent Depletion (CADD) score | No
AF | Allele frequency for the ALT allele (this is done for each population) | No

In an ideal situation, all these fields can be found in the VCF file in which the non-mandatory VCF columns are annotated in the INFO field. If that is the case, the information can be extracted using software like BCFtools:

```
bcftools query --format '%CHROM:%POS\t%ID\t%REF\t%ALT\t%INFO/AA\t%INFO/CADD_PHRED\t%INFO/AF\n' --print-header input.vcf.gz > output.txt
```
If these fields are not found in the VCF file, it can be [retrieved by other means](#extracting-information-that-is-not-annotated-in-the-vcf-file). 

### Usage
We have created test files for you to try out. Here's an example on how to use one of them:

```
finemav --input-file test_files/VCF_AllFields.txt --prefix testrun --reference-genome hg19
```
The input file (*VCF_AllFields.txt*) consists of all the fields mentioned above in a tab-delimited format. It comprises of 11 SNPs and three populations named POP1, POP2 and POP3.

There should be three types of output files generated:
1. Log file (*testrun_finemav.log*)
2. bigWig files that can be loaded onto a genome browser for visualisation (*testrun_POP1.bw*, *testrun_POP2.bw* and *testrun_POP3.bw*)
3. Tab-delimited table containing the *FineMAV* scores and the intermediate calculations (*testrun.txt*)

The columns in the tab-delimited output table (*testrun.txt*) is as follows:

Fields | Description 
-------|-------------
CHROM | Chromosome number
POS | Position
ID | Identifier
REF | Reference allele
ALT | Alternative allele
AA | Ancestral allele
CADD_PHRED | PHRED-scaled CADD score
AF_*** | Allele frequency for POP1, POP2 and POP3
DER | Derived allele
DAF_*** | Derived allele frequency for POP1, POP2 and POP3
SUM_OF_DER | Sum of the derived allele frequency of all populations
DAP | Derived allele purity
FineMAV_*** | *FineMAV* scores for POP1, POP2 and POP3


### List of required and optional flags
Required flags
- `-i --input-file` // this is the tab-delimited file containing the fields that can be extracted from the VCF file
- `-x --prefix` // prefix assigned to the output files
- `-r --reference-genome` // GRCh37/hg19 or GRCh38/hg38

Optional flags
- `-v --vep-file` // if AA and/or CADD_PHRED is not annotated in the VCF file, there is an option to supplment that information using Ensembl's Variant Effect Predictor (VEP). To find out how more on how to do that, go to the [AA and CADD_PHRED](#aa-and-cadd_phred) section. 
- `-p --penalty` // specify the penalty parameter if you do not want to use the [default parameters](#default-penalty-parameters)
- `-c --chunksize` // specifies the number of lines per chunk (default=200000)